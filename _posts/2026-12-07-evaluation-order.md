---
layout: post
title: "Argument Evaluation Order: The Same Parser, Two Answers"
date: 2026-12-07
domain: language
permalink: /blog/language/evaluation-order/
github: "https://github.com/Valay17/Cpp-Journal/tree/main/language/evaluation-order"
linkedin: "https://www.linkedin.com/posts/saitwadekarvalay_cpp-systems-lowlevel-share-7535796049261572096-l0EZ/"
---

The same parsing code returns an id of 69 on Clang and 16779008 on GCC, and both results are correct C++. The code reads a record from a byte buffer with `std::make_tuple(read<Ts>()...)`. The pack expands into the argument list of a function call, and the standard leaves the order in which a call's arguments are evaluated open. When each read moves a shared position in the buffer, the order decides which bytes each field gets. This post shows the two compilers diverging, what the standard guarantees and what it does not, and the two constructs that give a fixed order.

## What the Standard Leaves Open

For a function call, the rule has two parts. The expression that names the function is sequenced before every argument. The initialization of each parameter, including all of its side effects, is indeterminately sequenced with respect to that of any other parameter. Indeterminately sequenced means the evaluations do not overlap, but either one may come first.

That wording matters for what kind of bug this is. It is not undefined behavior, because two arguments that each call `read()` and move the same pointer cannot interleave and cannot race. It is unspecified behavior. The program always runs one complete evaluation order out of the possible ones, 3! = 6 of them for three fields, and the standard does not say which. It is also not implementation-defined, so a compiler has no duty to document its choice, to make the same choice at two different call sites, or to keep it between versions.

A pack expansion does not change this. `r.read<Ts>()...` expands in the order of the pack, so the argument list reads id, quantity, flag. The text order of the arguments is not the order of evaluation.

## Reading a Record

The record is a 4-byte id (`uint32_t`), a 2-byte quantity (`uint16_t`) and a 1-byte flag (`uint8_t`), 7 bytes in all. The buffer holds id 69, quantity 7 and flag 1, and `Reader` copies the next `sizeof(T)` bytes out of the buffer and moves its pointer forward:

```cpp
// Record: 4-byte id, 2-byte quantity, 1-byte flag = 7 bytes
// Bytes in the buffer: 45 00 00 00 | 07 00 | 01   (id 69, quantity 7, flag 1)

struct Reader {
    const uint8_t* p;
    template<class T> T read() {                         // copies sizeof(T) bytes, then moves p forward
        T v; std::memcpy(&v, p, sizeof v); p += sizeof v; return v;
    }
};

// Parentheses: the order of a call's arguments is unspecified
template<class... Ts>
auto read_make_tuple(Reader& r) { return std::make_tuple(r.read<Ts>()...); }
// Clang: id=69 quantity=7 flag=1
// GCC:   id=16779008 quantity=0 flag=69 (the flag took the first byte)

// Braces: initializers are evaluated in the order they are written
template<class... Ts>
auto read_braces(Reader& r) { return std::tuple<Ts...>{r.read<Ts>()...}; }
// Both compilers: id=69 quantity=7 flag=1
```

`parse.cpp` reads the record twice, once with each function, and prints the three fields. It was built with both compilers at `-O2` and at `-O0`:

```bash
g++ -std=c++26 -O2 -Wall -Wextra parse.cpp -o parse_gcc && ./parse_gcc
clang++ -std=c++26 -O2 -Wall -Wextra parse.cpp -o parse_clang && ./parse_clang
g++ -std=c++26 -O0 -Wall -Wextra parse.cpp -o parse_gcc0 && ./parse_gcc0
clang++ -std=c++26 -O0 -Wall -Wextra parse.cpp -o parse_clang0 && ./parse_clang0
```

`-O2` is the standard optimization level used across this repo, and `-O0` turns the optimizer off, so the last two commands show whether the result depends on optimization. `-Wall -Wextra` turn on the usual baseline of warnings.

```text
make_tuple   id=16779008 quantity=0 flag=69
braces       id=69 quantity=7 flag=1
make_tuple   id=69 quantity=7 flag=1
braces       id=69 quantity=7 flag=1
make_tuple   id=16779008 quantity=0 flag=69
braces       id=69 quantity=7 flag=1
make_tuple   id=69 quantity=7 flag=1
braces       id=69 quantity=7 flag=1
```

The eight lines are four runs in the order of the commands: GCC at `-O2`, Clang at `-O2`, GCC at `-O0`, Clang at `-O0`. Each run prints the `make_tuple` result and then the braces result. With `make_tuple`, GCC returns an id of 16779008, a quantity of 0 and a flag of 69, and Clang returns 69, 7 and 1. With braces, both return 69, 7 and 1. The optimization level changes nothing here.

GCC's numbers follow from reading the fields in reverse. The flag is read first and takes byte 0, which is 0x45, 69. The quantity takes bytes 1 and 2, which are `00 00`, so it is 0. The id takes the last four bytes, `00 07 00 01`, which a little-endian machine reads as 0x01000700, 16779008. The compiles printed no warnings, so nothing flags the `make_tuple` line.

## What GCC Emitted

The reversal is visible in the assembly. Compiling `parse.cpp` with `g++ -O0 -S` and reading the function for `make_tuple`, the `call` instructions go to `Reader::read<unsigned char>`, then `read<unsigned short>`, then `read<unsigned int>`. That is the pack in reverse, last field first. The function for the braced version calls `read<unsigned int>`, `read<unsigned short>` and `read<unsigned char>` in that order, which is the written order. Clang emits the written order for both.

## Writing a Record

The same rule breaks writes. `write.cpp` has a `Writer` that appends the bytes of each value it is given to a buffer. It writes the same three values two ways: with a fold over the comma operator, and with a function call whose arguments are the `put` calls.

```cpp
// Writing: a fold over the comma operator expands to put(id), put(qty), put(flag)
template<class... A>
void write_all(Writer& w, A... a) { (w.put(a), ...); }   // put() appends one value's bytes to the buffer

write_all(w, uint32_t{69}, uint16_t{7}, uint8_t{1});
```

```bash
g++ -std=c++26 -O2 -Wall -Wextra write.cpp -o write_gcc && ./write_gcc
clang++ -std=c++26 -O2 -Wall -Wextra write.cpp -o write_clang && ./write_clang
```

```text
fold        45 00 00 00 07 00 01
call        01 07 00 45 00 00 00
fold        45 00 00 00 07 00 01
call        45 00 00 00 07 00 01
```

The first two lines are GCC and the last two are Clang. The fold writes the bytes of 69, then 7, then 1 on both compilers. The call version, where the `put` calls are the arguments of a function, gives the same bytes on Clang. On GCC the bytes come out as `01 07 00 45 00 00 00`, the flag first and the id last, so the same unspecified order that breaks the reads also breaks the writes.

## Seeing the Order Directly

`order.cpp` removes the reading and writing. Each of three functions prints its name when it is evaluated, and they are placed in a call's argument list, in a braced initializer and in a chain of comma operators. The printed names are the evaluation order:

```bash
g++ -std=c++26 -O2 -Wall -Wextra order.cpp -o order_gcc && ./order_gcc
clang++ -std=c++26 -O2 -Wall -Wextra order.cpp -o order_clang && ./order_clang
```

```text
call arguments:   third second first 
braces:           first second third 
comma operators:  first second third 
call arguments:   first second third 
braces:           first second third 
comma operators:  first second third
```

The first three lines are GCC and the last three are Clang. In a call's argument list GCC evaluated the third argument first and Clang evaluated the first one first. Both are allowed, since the standard leaves the order open. In a braced initializer and in a chain of comma operators both compilers go left to right, which is what the standard requires for those two.

## Why Braces and Fold Expressions Work

Both fixes work because the standard states a sequencing rule for them in terms of "sequenced before", and the function-call rule has no such statement for the arguments among themselves.

For a braced initializer, the standard says the initializer clauses, including any that come from pack expansions, are evaluated in the order in which they appear, and that every value computation and side effect of one clause is sequenced before those of the next. The mention of pack expansions is what makes `std::tuple<Ts...>{r.read<Ts>()...}` safe.

For the comma operator, the left expression is sequenced before the right one. A fold over a comma, `(w.put(a), ...)`, expands into a chain of comma operators, so the writes happen in pack order.

The fix depends on the braces and not on the type. A parenthesized initialization, `std::tuple<Ts...>(r.read<Ts>()...)`, is evaluated in the order specified for function calls, so it is back to unspecified. Built that way, the tuple constructor call gives the broken id on GCC and the right one on Clang, the same split as `make_tuple`. `std::make_tuple` is a function and cannot be called with braces, so the braced form has to name the tuple type, as `read_braces` does.

When the types are known and there are only a few fields, the simplest fix is not to use a pack. Reading each field into its own variable with its own statement gives a fixed order, because statements are sequenced one after another.

## Other Orders the Standard Does Fix

Function arguments are the best-known case but not the only one. C++17 fixed the order for several more operators. The right operand of an assignment is evaluated before the left, so in `x[a()] = b()`, `b()` runs first. Shifts, subscripting and the pointer-to-member operators evaluate the left operand first, and `&&`, `||`, `?:` and the comma operator evaluate their left side first. Built with `-std=c++17`, both compilers printed `b a` for `x[a()] = b()`, `rhs lhs` for a call on the left of an assignment, and `a b` for a shift and for `&&`.

Most other binary operators are not on that list. In `a() + b()` the two operands are unsequenced with respect to each other, and the standard allows either order. Both compilers happened to evaluate `a()` first for that expression, which is not a guarantee. It is a result that holds until a compiler picks the other order.

## Finding It Before It Ships

The compiles above printed no warnings, with `-Wall -Wextra` on both compilers, so a warning is not where this gets caught. A test that runs on one compiler passes if that compiler happens to use the written order. Running the same tests under a second compiler is the practical way to expose it. The review rule is short: if two arguments, or two parenthesized initializers, read or write the same state, such as a position in a buffer, a counter or an iterator, the order is part of the program and has to be fixed in the code. For independent values the order does not matter.

## Quick Reference

**Coming from other languages**

Many languages define in the language itself that arguments are evaluated left to right, so the same call gives the same answer on every implementation. C++ leaves the order open for function calls and for parenthesized initialization, which lets each compiler choose what suits its calling convention. A program that depends on the order is therefore correct for one compiler and wrong for another, and the language does not report the difference.

**The 90% mental model**

The arguments of a call are evaluated one at a time, but in an order you do not control. If their evaluation changes shared state, write the code so the order is fixed: use braces, a comma operator chain, or separate statements. Braces and comma operators are guaranteed left to right. Parentheses and function calls are not.
