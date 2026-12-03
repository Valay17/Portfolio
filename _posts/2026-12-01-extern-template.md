---
layout: post
title: "extern template and the Cost of Compiling a Template in Every File"
date: 2026-12-01
domain: compiler
permalink: /blog/compiler/extern-template/
github: "https://github.com/Valay17/Cpp-Journal/tree/main/compiler/extern-template"
linkedin: "https://www.linkedin.com/posts/saitwadekarvalay_cpp-systems-lowlevel-share-7533254395661234176-vqGd/"
---

A template used with 10 types in 40 source files gets compiled 400 times, and the final binary keeps 10. The other 390 copies are built, optimized, written into object files and then thrown away by the linker. The cost never shows up in the binary, only in the build. `extern template` is the standard tool for removing that repeated work, and it comes with upkeep and a side effect on inlining. This post counts the copies in the object files, shows what the declaration changes, and covers the two ways it goes wrong without telling you.

## Why Every File Builds Its Own Copy

Each source file is compiled on its own, with no knowledge of the others. A template's body has to be visible wherever it is used, so it lives in a header, and every file that includes the header and calls `work<Order>` instantiates `work<Order>` for itself. Nothing in one compile can see that another compile already did the same.

The duplicates are legal because of how the instantiation is written into the object file. Each one goes into its own COMDAT group, a section group named after the function's mangled name, and its symbol is weak. `nm` marks it `W`, and `readelf -g` shows the group:

```text
COMDAT group section [  103] `.group' [_Z4workI5OrderEvRSt6vectorIT_SaIS2_EE] contains 2 sections:
   [Index]    Name
   [ 1076]   .text._Z4workI5OrderEvRSt6vectorIT_SaIS2_EE
   ...
```

The linker sees the same group name in many objects and keeps the first one it finds. A weak symbol is exactly that: one the linker is allowed to find several of and keep one. That is how 400 definitions turn into 10 in the binary without a single duplicate-symbol error.

The 400 counts only the `work<T>` functions themselves. `work` contains a lambda and a call to `std::sort`, so the lambda's call operator and the sort helper functions are instantiated for each type's lambda as well, each in its own group. The binary needs one of each, and each of the 40 files builds all of them.

## What extern template Does

An `extern template` declaration tells the compiler that a specialization is instantiated somewhere else, so this file should call it and not build it. One file holds the matching explicit instantiation definition, which is where it gets built:

```cpp
// work.h
template<class T>
void work(std::vector<T>& v) {
    std::sort(v.begin(), v.end(), [](const T& a, const T& b) { return a.x < b.x; });
}

// without these lines, every file that calls work() builds its own copy of each type it uses
extern template void work<Order>(std::vector<Order>&);   // built elsewhere: each file emits a call
extern template void work<Trade>(std::vector<Trade>&);   // repeated for all 10 types

// inst.cpp: the only file that builds them
#include "work.h"
template void work<Order>(std::vector<Order>&);          // one definition per type
template void work<Trade>(std::vector<Trade>&);          // missing one: link error, undefined reference

// 40 source files include work.h and call work(v)
// 40 files x 10 types = 400 copies without the extern lines, 10 with them
// a type missing from the list still compiles: that file builds its own copy again
```

The compiler treats the declaration as a promise. If a file uses a specialization that has an explicit instantiation declaration, the standard requires an explicit instantiation definition somewhere in the program. When there is none, the program is ill-formed and no diagnostic is required, so what you get in practice is whatever the linker does, and that is an undefined reference.

## Counting the Copies

The code is seven files. `types.h` declares ten small types and `work.h` holds the `work()` template, a sort with a lambda. When `USE_EXTERN` is defined, `work.h` also carries an `extern template` declaration for each of the ten types, so the same source builds both ways.

`user.cpp` stands for one of the 40 source files that include `work.h` and call `work()` on each type. Compiling it into 40 separate object files has the same effect as 40 different files with the same includes, because each compile is independent. `inst.cpp` is the one file that builds the ten instantiations, and `main.cpp` is an empty `main` so the objects link into a program. `unlisted.cpp` and `tiny.cpp` are used further down.

The plain build compiles `user.cpp` 40 times into an empty `obj` folder, counts the definitions in the objects, then links and counts what the program kept:

```bash
# -O0, plain template
rm -rf obj && mkdir obj
time (for i in $(seq 0 39); do g++ -std=c++26 -O0 -c user.cpp -o obj/u$i.o; done)
nm -C --defined-only obj/*.o | grep -c " W void work<"
g++ obj/*.o main.cpp -o prog && nm -C prog | grep -c " [Ww] void work<"
```

The `time` around the loop measures the 40 compiles one after the other, so the result does not depend on how many cores the machine has. `-c` compiles to an object file without linking. `nm` lists the symbols an object file holds, `-C` shows their C++ names readable and `--defined-only` skips the ones a file only refers to, and the `grep` counts the weak entries, marked `W`, for `void work<`. The last line links the objects into a program and counts the `work<T>` definitions the program kept. The `extern template` build defines the macro that turns on the declarations and also compiles `inst.cpp` inside the timed block:

```bash
# -O0, extern template
rm -rf obj && mkdir obj
time (for i in $(seq 0 39); do g++ -std=c++26 -O0 -DUSE_EXTERN -c user.cpp -o obj/u$i.o; done; g++ -std=c++26 -O0 -DUSE_EXTERN -c inst.cpp -o obj/inst.o)
nm -C --defined-only obj/*.o | grep -c " W void work<"
g++ obj/*.o main.cpp -o prog && nm -C prog | grep -c " [Ww] void work<"
```

Running the same two blocks with `-O2` in place of `-O0` gives the other pair. The four builds gave this:

```text
-O0 plain        objects:  400 definitions, binary: 10, compile time:  38.77 s
-O0 extern       objects:   10 definitions, binary: 10, compile time:  22.96 s
-O2 plain        objects:  400 definitions, binary: 10, compile time:  62.36 s
-O2 extern       objects:   10 definitions, binary: 10, compile time:  24.58 s
```

Without `extern template` the 40 object files hold 400 definitions of `work<T>`, 10 types in each of 40 files, and the linked binary keeps 10. With it, the object files hold 10 definitions, all in `inst.o`, and the binary still keeps 10. The binary holds the same ten either way. What changes is how much the compiler had to build to get there.

Compile time dropped from 38.77 s to 22.96 s unoptimized, 41 percent, and from 62.36 s to 24.58 s optimized, 61 percent. The saving is larger at `-O2` because each of the 400 copies was being optimized, and the sort and the lambda are the expensive part of each. What remains in the `extern template` builds is parsing the headers and compiling the rest of each file, which does not go away. The counts and the mechanism do not depend on the machine. The times and sizes do, and these came from g++ 16.1.0 with each build timed once, so read the percentages as the size of the effect and not as exact figures.

## What the Linker Pays

The compile time is not the only place the 400 copies cost something. Each of the 40 object files carries its own 10 instantiations of `work` and everything underneath them, and the linker has to read every one of those groups, compare the names and discard 390 of them. The same four builds can be measured on that side. After each of the four blocks above, with `obj` still holding that build's objects, run:

```bash
du -cb obj/*.o | tail -1
time g++ obj/*.o main.cpp -o prog
ls -l prog
```

`du -cb` adds up the size of the object files in bytes, `time` around the link measures the linker alone, and `ls -l` gives the size of the program, which should be the same in all four.

| Build | Object bytes | Link time | Program bytes |
|---|---|---|---|
| `-O0`, plain | 10,329,600 | 0.314 s | 170,768 |
| `-O0`, extern | 1,982,824 | 0.234 s | 170,800 |
| `-O2`, plain | 1,245,440 | 0.215 s | 53,024 |
| `-O2`, extern | 267,880 | 0.212 s | 101,456 |

The link time is the median of five links, which agreed within about 15 milliseconds. The object files shrink by a factor of 5.2 unoptimized and 4.6 optimized, since the 390 discarded copies are no longer written. The link itself gets a little cheaper unoptimized, from 0.314 s to 0.234 s, and is unchanged optimized, 0.215 s against 0.212 s. Either way it is a fraction of a second against tens of seconds of compiling, so the linker is not where the duplicates cost anything noticeable. The cost is in the compiler.

Unoptimized, the two programs are the same size to within 32 bytes, because nothing is inlined in either build and the callers come out the same. Optimized they are not: the program is 53,024 bytes plain and 101,456 bytes with `extern template`. The code section alone is 37,767 bytes against 73,653, a gap of 35,886 bytes.

Most of that gap is in the callers. Each of the 40 objects holds one initializer, `_GLOBAL__sub_I_user.cpp`, that builds a vector of each type and calls `work` on it. Every copy of it is kept, since each one belongs to a different object. In the plain build it is 317 bytes. With `extern template` it is 653 bytes plus 394 bytes in a separate cold section, which holds the paths for unlikely cases, 1,047 bytes in all. The compiler can no longer see through the call, so it keeps the code around each call that it could otherwise fold away. That is 730 bytes more in each of 40 objects, 29,200 bytes, or 81 percent of the gap. The other 6,686 bytes was not traced to a source.

The plain object files hold the full instantiations, 20,551 bytes of code against 1,325 for the `extern template` object, but those are weak and the linker keeps one copy of each. The callers are the part it cannot merge.

## When the Definition is Missing

Leave one type out of `inst.cpp` by compiling it with `-DOMIT_EVENT`, which drops the `Event` line, and link:

```bash
g++ -std=c++26 -O0 -DUSE_EXTERN -c user.cpp -o user.o
g++ -std=c++26 -O0 -DUSE_EXTERN -DOMIT_EVENT -c inst.cpp -o inst_missing.o
g++ user.o inst_missing.o main.cpp -o missing
```

```text
ld: user.o: in function `(anonymous namespace)::use()':
user.cpp:(.text+0x13e): undefined reference to `void work<Event>(std::vector<Event, std::allocator<Event> >&)'
collect2: error: ld returned 1 exit status
```

The linker's path is shortened here. `user.cpp` compiled without complaint, since the declaration told it the definition exists somewhere. It emitted a call to `work<Event>`, `inst_missing.o` has no definition, and the linker reports the undefined reference. This is the loud failure, and it is cheap to fix by adding the missing line.

## A Type Nobody Listed

The quiet failure is the opposite one. `unlisted.cpp` calls `work()` on a type that has no `extern template` line:

```bash
g++ -std=c++26 -O0 -DUSE_EXTERN -c unlisted.cpp -o unlisted.o
nm -C --defined-only unlisted.o | grep "work<"
```

```text
0000000000000000 W void work<Other>(std::vector<Other, std::allocator<Other> >&)
0000000000000000 W void std::__pop_heap<__gnu_cxx::__normal_iterator<Other*, std::vector<Other, std::allocator<Other> > >, work<Other>(std::vector<Other, std::allocator<Other> >&)::{lambda(Other const&, Other const&)#1}>(...)
...
```

The compile printed nothing. The first line is `work<Other>` itself, defined in this object file as a weak symbol, so this file built its own copy as it would without any `extern` lines. The lines after it, shortened here, are the `std::sort` helper functions and the lambda's call operator, each built for `Other`'s lambda. Nothing failed and nothing warned, which is how a type that was never added to the list goes unnoticed. The program is correct. Only the saving is gone for that type, and it stays gone in every file that uses it.

GCC has an option that turns this case into the loud failure. `-fno-implicit-templates` stops it from emitting code for non-inline templates that are instantiated by use, so only the explicit instantiations produce code. Compiled with it, `unlisted.cpp` holds no definition of `work<Other>`, only an undefined reference to it, and linking reports `undefined reference to void work<Other>(...)`. A type missing from the list then fails the build instead of quietly costing compile time. It is a GCC option that applies to everything compiled with it, so check that the rest of the build still links before turning it on.

## The Standard Library Does This Too

The standard library uses the same mechanism for its heaviest types. The libstdc++ header `basic_string.tcc` declares `extern template class basic_string<char>;`, and the matching explicit instantiation is compiled into `libstdc++.so`. A file that calls a member of `std::string` that is defined outside the class body emits a call into the library and builds no copy of its own:

```cpp
// str.cpp
#include <string>
auto f(const std::string& s) { return s.find('x', 1); }
```

```bash
g++ -std=c++17 -O2 -c str.cpp -o str.o
nm -C str.o | grep "basic_string<char, .*::find("
```

```text
== c++17
                 U std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::find(char, unsigned long) const
== c++20
== c++23
```

In C++17 the file holds only an undefined reference, which resolves from the library at link time. In C++20 and C++23 it holds no `find` at all. The cause is a keyword. From C++20 `find` is declared `constexpr`, which makes it an inline function, and the declaration does not cover inline functions. The compiler instantiated it, inlined it into `f`, and no out-of-line copy was left, so there is nothing to call and nothing to keep.

Two more conditions in the header decide whether the declaration is active. The first is the standard. The library's explicit instantiation only contains the members that C++20 and earlier require, and C++23 added members such as `contains` that it does not contain. So the declaration is dropped from C++23 on, and `std::string` is instantiated in each file that uses it. This is the upkeep problem inside the library itself. The list of instantiated members has to match what the class has, and when the class grows, the declaration has to give way.

The second is assertions. libstdc++ 16 turns on its assertions by default for unoptimized builds, and with assertions on it undefines the `extern template` for `std::string`, so that the checks inside the string members are compiled into your own code. The same file built at `-O0` shows it:

```bash
for std in c++17 c++20 c++23; do echo "== $std"; g++ -std=$std -O0 -c str.cpp -o str.o && nm -C str.o | grep "basic_string<char, .*::find("; done
```

```text
== c++17
0000000000000000 W std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::find(char, unsigned long) const
== c++20
0000000000000000 W std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::find(char, unsigned long) const
== c++23
0000000000000000 W std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::find(char, unsigned long) const
```

All three are weak definitions, so each file built its own `find`, including in the standards where the declaration is otherwise active. A member defined inside the class body, such as `append(const char*, size_type)`, is an inline function, and the declaration does not cover inline functions at all, which is the same rule as in the inlining section below.

A class template has a second form that covers every member at once:

```cpp
extern template class Box<Order>;      // header: no member of Box<Order> is built here
template class Box<Order>;             // one source file: builds all of them
```

The catch is that an explicit instantiation definition of a class instantiates every member, including the ones nobody calls. Implicit use only instantiates the members that are used. With a `Box` that has one member needing `operator<` and one that does not, `Box<NoLess>` compiles when only the second is called, and `template struct Box<NoLess>;` fails with `no match for 'operator<'`. A type that supports only part of a class's interface cannot go on the class-level list, and the function-level lines from earlier are the way to list only the members it supports.

## What Happens to Inlining

Without `extern template` the compiler sees the body of `work` in every file and is free to inline it into its callers. With the declaration, it is told the function is built elsewhere and emits a call. `tiny.cpp` isolates this with a tiny function template and a caller:

```cpp
// tiny.cpp
template<class T> T add(T a, T b) { return a + b; }
extern template int add<int>(int, int);                  // only with USE_EXTERN
int caller(int a, int b) { return add(a, b); }
```

```bash
g++ -std=c++26 -O2 -c tiny.cpp -o tiny.o
objdump -dr -M intel --no-show-raw-insn --demangle tiny.o | awk '/<caller\(int, int\)>:/,/^$/'
g++ -std=c++26 -O2 -DUSE_EXTERN -c tiny.cpp -o tiny.o
objdump -dr -M intel --no-show-raw-insn --demangle tiny.o | awk '/<caller\(int, int\)>:/,/^$/'
g++ -std=c++26 -O2 -DUSE_EXTERN -DDECLARED_INLINE -c tiny.cpp -o tiny.o
objdump -dr -M intel --no-show-raw-insn --demangle tiny.o | awk '/<caller\(int, int\)>:/,/^$/'
```

In `objdump`, `-d` disassembles, `-r` prints the relocations so the name of the function being called shows up, `-M intel` selects Intel syntax, `--no-show-raw-insn` hides the instruction bytes and `--demangle` makes the names readable. The `awk` keeps the one function from its label to the next blank line. `-DDECLARED_INLINE` adds the `inline` keyword to the template.

```text
0000000000000000 <caller(int, int)>:
   0:   lea    eax,[rdi+rsi*1]
   3:   ret
0000000000000000 <caller(int, int)>:
   0:   jmp    5 <caller(int, int)+0x5>
                        1: R_X86_64_PLT32       int add<int>(int, int)-0x4
0000000000000000 <caller(int, int)>:
   0:   lea    eax,[rdi+rsi*1]
   3:   ret
```

The three blocks are the plain template, the template with the `extern template` line, and the `inline` template with the `extern template` line. In the first, `caller` inlined `add` into a single `lea`. In the second, the compiler was told `add<int>` is built elsewhere, so `caller` is a `jmp` to it, a call made as a tail call, and the add is no longer inlined. In the third, the function is declared `inline`, and the compiler inlines it even though the `extern template` line is there.

That third case is in the standard. A function that is the subject of an explicit instantiation declaration is a declared specialization only if it is not an inline function. An inline function is still implicitly instantiated when it is used, so that its body can be considered for inlining, but no out-of-line copy of it is generated in that file. The `extern template` line only costs inlining for function templates that are not declared `inline`.

The cost can also be recovered at link time. With `-flto`, the compiler keeps the intermediate form of each file, and at the link step it sees the body of `add<int>` from the file that instantiated it. Built that way, with a `main` that calls `caller(argc, 2)`, the linked program computes the result with a single `lea eax,[rdi+0x2]` and has no call to `add<int>` left. Without it, the call stays a call.

## When It is Worth the Upkeep

The declaration saves compile time in proportion to files times types times the cost of one instantiation. The measured case, 40 files and 10 types with a sort and a lambda in each, saved 41 to 61 percent of the build. A handful of files and a handful of types saves a fraction of a second, and the upkeep is not worth it. It matters when a heavy template is included across many files.

The upkeep has three parts. Each type is written twice, once in the header and once in the instantiation file. A type missing from the instantiation file fails the link, and a type missing from the header fails nothing and only costs time. And the call stays a call, which is noise for a sort wrapper and worth checking for a tiny function in a hot loop.

## Quick Reference

**Coming from other languages**

Where generic code is compiled once and shared by every use, none of this multiplies. C++ compiles each source file in isolation, so a template body in a header is built once per file that uses it, and the duplicates are only merged when the linker runs. The binary size hides the cost because the merge happens before the program exists. `extern template` is the opt-in for sharing one compiled copy of chosen instantiations, and the price is that the list of types is maintained by hand.

**The 90% mental model**

Every file that uses a template builds its own weak copy of each instantiation, and the linker keeps one. The binary shows 10 while the compiler built 400. `extern template` in the header plus one explicit instantiation in a single source file turns the 400 into 10, which saved 41 percent of the build unoptimized and 61 percent optimized in the measured case. A missing definition fails the link, an unlisted type fails nothing and just builds its own copy again, and the call can no longer be inlined unless the function is `inline` or the build uses link-time optimization. Use it for heavy templates included in many files, and skip it for small ones.
