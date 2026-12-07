# The "Pro Enough" Guide to C

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! If you're a student or a new engineer, you've probably heard two stories about C. In one, it's a dusty 1970s language that only kernel wizards and grumpy embedded engineers still touch. In the other, it's a loaded weapon that hands you a pointer and dares you to shoot your own foot off. Both stories have a grain of truth, and neither one should keep you away.

Here's the real deal: C is small. The whole language fits in your head in a way that C++, Rust or JavaScript never will. What makes it feel hard is that C hides almost nothing. There's no garbage collector, no bounds checking, no exceptions and no runtime quietly cleaning up behind you. When something goes wrong, it's usually *your* bug, and the machine isn't going to explain it politely. Once you learn to see memory the way C sees it, a huge amount of computing suddenly makes sense, from how Python calls into NumPy to why a security advisory says "heap overflow."

You don't need to memorize the standard or win arguments about sequence points. You need to be **Pro Enough**: able to write a few hundred lines of clean, multi-file C, build it with a real build system, test it, run it under sanitizers until it's clean, and debug a segfault without panicking. That's the bar this guide aims for.

The layout: **Part 1** covers why C exists and how a `.c` file becomes a program. **Part 2** builds the core mental models (types, pointers, arrays, memory). **Part 3** is the everyday toolbelt (preprocessor, headers, `make`, the standard library, debuggers). **Part 4** is the hands-on part: we build a small but real key-value store across several files with a Makefile, unit tests and sanitizers. **Part 5** covers the real world: undefined behavior, POSIX system calls, C23, secure coding, calling C from other languages and embedded work. **Part 6** is the "something broke" playbook. Three appendices give you a cheat sheet, a glossary and where to go next.

*Last updated: December 2026. C itself moves slowly, but compiler defaults, C23 support levels and newer safety features like `-fbounds-safety` change from release to release, so check your compiler's documentation for anything version-specific.*

---

## Part 1: The Foundations

### 1. Why C Still Matters (And the 90-Second History Lesson)

#### Why You'll Actually Run Into It
You might never write C at your day job. You'll still be standing on it every day. C is the language of:

- **Operating system kernels.** Linux, the BSDs, and large chunks of the Windows and macOS kernels are written in C. (Rust is moving into the Linux kernel, but tens of millions of lines of C aren't going anywhere soon.)
- **Embedded systems.** Microcontrollers in cars, thermostats, drones, medical devices and keyboards overwhelmingly run C. When you have 32 KB of RAM, you want a language with no runtime.
- **Databases and infrastructure.** SQLite, PostgreSQL, Redis and the core of nginx are C. So is the Git you type every day.
- **Language runtimes.** CPython (the standard Python interpreter), Ruby's main interpreter, Lua and PHP are written in C. When your Python code is fast, it's usually because it called into C.
- **The ABI everything else talks to.** This is the big one. When Rust, Go, Swift, Python or Java needs to call code written in another language, they almost always meet in the middle using **C's calling conventions and data layout**, the C **ABI (Application Binary Interface)**. C is the "common tongue" of compiled code. Learn C and you understand the glue that holds the software world together.

#### Why It Exists (Instead of Assembly)
Before C, serious systems software was written in assembly language, which ties every line to one specific CPU. Port your OS to a new machine? Rewrite it. C was designed to be **"portable assembly"**: close enough to the hardware that you can reason about bytes, addresses and registers, but abstract enough that the same source compiles for wildly different processors.

Think of it like a manual-transmission car. An automatic (Python, Java) shifts for you and is the right choice for most trips. A manual gives you direct control of the gears: more work, more ways to stall, but you learn how the engine actually works, and sometimes it's the only way up the mountain.

#### The 90-Second Origin Story
```mermaid
flowchart LR
    A["BCPL (1967)"] --> B["B (1969)"]
    B --> C["C at Bell Labs (1972)"]
    C --> D["K&R book (1978)"]
    D --> E["ANSI C89 / ISO C90"]
    E --> F["C99"]
    F --> G["C11"]
    G --> H["C17"]
    H --> I["C23"]
```

1. **1967, BCPL:** Martin Richards designs BCPL at Cambridge, a simple language for writing compilers. It has one data type: the machine word.
2. **1969, B:** At AT&T's **Bell Labs**, **Ken Thompson** strips BCPL down into **B** while building the first versions of Unix on a tiny PDP-7 minicomputer.
3. **1972, C:** **Dennis Ritchie** adds real types (`char`, `int`, structs) to B so it can handle the byte-addressed PDP-11, and calls the result C. In 1973 most of the Unix kernel is rewritten in C, which is a big deal: an operating system written in a high-level language can be moved to new hardware.
4. **1978, K&R:** Brian Kernighan and Dennis Ritchie publish *The C Programming Language*. For a decade, "K&R C" *is* the definition of the language.
5. **1989, ANSI C (C89):** The American National Standards Institute standardizes C, adding function prototypes and `void`. ISO adopts it in 1990 (**C90**). Same language, two names.
6. **1999, C99:** `//` comments, `<stdint.h>`, `bool` via `<stdbool.h>`, declaring variables anywhere, `inline`, variable-length arrays.
7. **2011, C11:** threads, atomics, `_Generic`, `_Static_assert`, anonymous structs and unions. **C17** (2018) is a bug-fix release of C11 with no new features.
8. **2024, C23:** the biggest modernization in decades: `nullptr`, `bool`/`true`/`false` as real keywords, `typeof`, `constexpr`, `#embed`, `[[attributes]]` and checked integer arithmetic. ISO published it in 2024 as ISO/IEC 9899:2024. Section 33 tours it.

The committee's working draft for the next standard is nicknamed **C2y**. Don't wait for it; C17 and C23 are what you'll actually compile against.

> **Try It Yourself (2 mins):** Find out which C standard your compiler uses by default. Paste this into a terminal:
> ```bash
> echo '__STDC_VERSION__' | cc -E -x c - | tail -1
> ```
> `201710L` means C17, `202311L` means C23. (If you see `cc: command not found`, Section 2 fixes that.)

---

### 2. Toolchains: gcc, clang and MSVC

A **compiler** turns your C source into machine code. In practice you never run "just the compiler"; you run a **toolchain**: preprocessor, compiler, assembler, linker, the C standard library, and debuggers. There are three you'll actually meet.

| Toolchain | Where it lives | Driver command | Why people use it |
| :--- | :--- | :--- | :--- |
| **GCC** (GNU Compiler Collection) | Default on most Linux distros | `gcc` | The classic. Builds the Linux kernel. Huge platform support, excellent optimizer. |
| **Clang / LLVM** | Default on macOS, FreeBSD, Android NDK; available everywhere | `clang` | Friendlier error messages, fast, first-class sanitizers and tooling (`clang-tidy`, `clangd`). |
| **MSVC** (Microsoft Visual C++) | Windows, with Visual Studio | `cl` | The native Windows compiler. Supports C11/C17 with `/std:c11` or `/std:c17`; C23 support is partial and growing. |

GCC and Clang accept almost the same command-line flags, so everything in this guide works with either. On most systems `cc` is a generic name that points to whichever one is installed. That's what we'll type.

#### Getting a Compiler

```bash
# macOS: installs Apple's clang, make, lldb and git (the Xcode Command Line Tools)
xcode-select --install

# Ubuntu / Debian: gcc, make, libc headers
sudo apt install build-essential gdb

# Fedora
sudo dnf install gcc make gdb

# Check it worked
cc --version
```

> [!NOTE]
> **On macOS, `gcc` is secretly clang.** Apple ships a `gcc` command that just runs clang, so `gcc --version` prints "Apple clang." That's fine for everything in this guide. If you truly need GNU GCC, Homebrew installs it as `gcc-15` (or whichever version is current).

**On Windows**, you have three good paths:

1. **WSL (Windows Subsystem for Linux):** install Ubuntu from the Microsoft Store and follow the Ubuntu line above. This is the easiest way to follow this guide, since Part 5's POSIX material needs a Unix-like system. *(The Pro Enough New User's Guide to Linux covers WSL and the terminal basics.)*
2. **Visual Studio Build Tools:** gives you MSVC's `cl.exe`. Great for native Windows apps; open the "Developer Command Prompt" to use it.
3. **MSYS2:** a package manager that installs GCC or Clang for native Windows builds.

#### Which One Should You Use?
Whatever your platform defaults to. Compiling important code with **both** GCC and Clang is a great habit: they catch different warnings.

#### Editors
Any editor works. The one upgrade worth making is a **language server**: `clangd` gives VS Code, Neovim, Zed, CLion and friends real autocomplete, go-to-definition and inline errors.

> **Try It Yourself (3 mins):** Run `cc --version`, then `cc -v -x c /dev/null -c -o /dev/null 2>&1 | grep -A8 'search starts'` to print the compiler's include search list. Those folders are where `#include <stdio.h>` actually comes from.

---

### 3. Hello, World and the Four-Stage Pipeline

#### Why This Matters
"It compiled" hides four separate steps. When a build fails, the error message tells you *which* step failed, and knowing that cuts your debugging time in half. A "`'foo.h' file not found`" error is the preprocessor. "`expected ';'`" is the compiler. "`undefined reference to 'kv_get'`" (or "`Undefined symbols`" on macOS) is the linker.

#### The Program
```c
#include <stdio.h>

#define GREETING "Hello, C"

int main(void) {
    printf("%s! 2 + 2 = %d\n", GREETING, 2 + 2);
    return 0;
}
```
Save it as `hello.c`, then:
```bash
cc hello.c -o hello
./hello
```
```text
Hello, C! 2 + 2 = 4
```
`main` is where every C program starts. `int main(void)` says it takes no arguments and returns an `int`, the **exit status**: `0` means success, anything else means failure (your shell's `$?` shows it). `printf` uses **format specifiers**: `%s` for a string, `%d` for an `int`.

#### The Pipeline, One Step at a Time
```mermaid
flowchart LR
    A["hello.c"] -->|"preprocess (cc -E)"| B["hello.i"]
    B -->|"compile (cc -S)"| C["hello.s"]
    C -->|"assemble (cc -c)"| D["hello.o"]
    D -->|"link (cc)"| E["hello"]
    L["libc (printf lives here)"] --> E
```

**1. Preprocess (`-E`):** handles every line that starts with `#`. It pastes in the contents of headers, expands macros and strips comments. The output is still C, just a lot more of it:
```bash
cc -E hello.c -o hello.i
wc -l hello.i          # several hundred lines: all of stdio.h got pasted in
tail -5 hello.i
```
```text
int main(void) {
    printf("%s! 2 + 2 = %d\n", "Hello, C", 2 + 2);
    return 0;
}
```
`GREETING` is gone, replaced by its text. The compiler proper never sees your macros.

**2. Compile (`-S`):** turns C into **assembly** for your CPU:
```bash
cc -S -O1 hello.c -o hello.s
```
On an Apple Silicon Mac you'll see ARM64 instructions like `bl _printf` (branch-and-link, a function call) and `mov w9, #4`. Notice the `#4`: the compiler did `2 + 2` at compile time. On an Intel or AMD Linux box you'll see x86-64 with `call printf`. *(The Pro Enough Guide to Reverse Engineering reads assembly for a living.)*

**3. Assemble (`-c`):** turns assembly into an **object file**: machine code plus a table of names it defines and names it still needs.
```bash
cc -c hello.c -o hello.o
nm hello.o
```
```text
0000000000000000 T _main
                 U _printf
```
`T` means "defined here, in the text (code) section." `U` means **undefined**: "I call `printf` but I don't know where it is yet." (macOS puts an underscore in front of C names; Linux doesn't.)

**4. Link:** the **linker** (`ld`) combines object files and libraries, matching every `U` with a definition. `printf` comes from the C standard library (**libc**), which is linked automatically.
```bash
cc hello.o -o hello
```

> [!TIP]
> **Want to see every stage at once?** `cc -save-temps hello.c -o hello` keeps the `.i`, `.s` and `.o` files.

> **Try It Yourself (5 mins):** Break each stage on purpose and read the error. (1) Change `#include <stdio.h>` to `#include <stdioo.h>`. (2) Delete a semicolon. (3) Rename `main` to `mian` and compile. Note which tool complained each time: the preprocessor, the compiler, or the linker (it will say something like "undefined symbol: _main").

---

### 4. Warnings Are Free Code Review

#### Why This Matters
By default, C compilers are shockingly quiet. They'll happily compile code that's almost certainly wrong, because the standard says it's *legal*. Warnings are the compiler telling you "this is legal, but I don't think you meant it." They're free, instant code review. Turn them on in every project, from the first line.

#### The Flags You Want
```bash
cc -std=c17 -Wall -Wextra -Wpedantic -Werror -g hello.c -o hello
```

| Flag | What it does |
| :--- | :--- |
| `-std=c17` or `-std=c23` | Pick the language version explicitly instead of trusting the default. GCC 15 and later default to `gnu23`; Apple clang defaults to `gnu17`. |
| `-Wall` | "All" the common warnings. (Despite the name, not literally all.) |
| `-Wextra` | A second batch: unused parameters, signed/unsigned comparisons and more. |
| `-Wpedantic` | Warn about compiler-specific extensions, so your code stays portable. |
| `-Werror` | Treat warnings as errors. Nothing ships with warnings. |
| `-g` | Include debug info so debuggers and sanitizers can show file names and line numbers. |
| `-O0` / `-O2` | Optimization level. `-O0` for stepping through in a debugger; `-O2` for release. |

*(`gnu17`/`gnu23` mean "the standard plus GNU extensions." Using `-std=c17` without the `gnu` turns those extensions off, which is good practice for portable code.)*

#### A Bug the Compiler Catches for You
```c
#include <stdio.h>

int main(void) {
    int count = 3;
    unsigned int limit = 2;
    if (count = 5) {                 /* oops: assignment, not comparison */
        printf("count is %s\n", count);   /* oops: %s with an int */
    }
    for (int i = -1; i < limit; i++) {    /* oops: -1 becomes a huge unsigned */
        printf("never runs\n");
    }
    return 0;
}
```
Without flags, clang only grumbles about a couple of these. With `-Wall -Wextra` you get all three: "using the result of an assignment as a condition without parentheses," "format specifies type 'char *' but the argument has type 'int'," and "comparison of integers of different signs." Each of those is a real bug that would otherwise ship. (Section 6 explains why that loop never runs.)

#### A Few More Worth Knowing
- `-Wshadow`: a local variable hides another one with the same name.
- `-Wconversion`: implicit conversions that might lose data (`long` into `int`). Noisy on old code but great on new code.
> [!IMPORTANT]
> **Warnings are not a substitute for testing, and silence is not proof of correctness.** Many of C's worst bugs (buffer overflows, use-after-free) can't be seen at compile time. That's what sanitizers are for (Section 29). Use both.

> **Try It Yourself (3 mins):** Save the buggy program above as `warn.c`. Compile it with plain `cc warn.c`, then with `cc -Wall -Wextra warn.c`. Count the difference. Then add `-Werror` and watch the build refuse to finish.

---

## Part 2: The Core Mental Models

C has a tiny vocabulary, but each word maps directly onto what the hardware does. This part builds the mental models that the rest of the guide leans on: what a type really is, what the stack is, and (the big one) what a pointer is. Take your time here. Everything later is easier if these click.

### 5. Types and Sizes: Every Variable Is a Box of Bytes

#### Why This Matters
In Python, `x = 5` makes a number that can grow forever. In C, `int x = 5;` reserves a **fixed-size box of bytes** in memory and promises that you'll only ever treat it as an integer. The type decides two things: **how many bytes** the box takes and **how to interpret** the bits inside. Get either wrong and the program won't crash politely; it'll quietly compute garbage.

#### The Built-In Types
```c
#include <stdint.h>
#include <stdio.h>

int main(void) {
    printf("char      %zu\n", sizeof(char));
    printf("short     %zu\n", sizeof(short));
    printf("int       %zu\n", sizeof(int));
    printf("long      %zu\n", sizeof(long));
    printf("long long %zu\n", sizeof(long long));
    printf("pointer   %zu\n", sizeof(void *));
    printf("size_t    %zu\n", sizeof(size_t));
    printf("int32_t   %zu\n", sizeof(int32_t));
    printf("float     %zu\n", sizeof(float));
    printf("double    %zu\n", sizeof(double));
    return 0;
}
```
On a 64-bit Mac or Linux machine you'll see `1 2 4 8 8 8 8 4 4 8`. On 64-bit Windows, `long` is **4** bytes, not 8. That's the catch: the standard only guarantees *minimum* sizes (`int` is at least 16 bits, `long` at least 32), and real platforms differ. `sizeof` is an operator that tells you the size in bytes on *this* platform, and `%zu` is the `printf` specifier for its result type, `size_t`.

#### Use `<stdint.h>` When the Size Matters
When you care about exact sizes (file formats, network packets, hardware registers, hashing), don't guess. Use the fixed-width types:

| Type | Meaning | Range |
| :--- | :--- | :--- |
| `int8_t` / `uint8_t` | exactly 8 bits, signed / unsigned | -128..127 / 0..255 |
| `int16_t` / `uint16_t` | exactly 16 bits | -32,768..32,767 / 0..65,535 |
| `int32_t` / `uint32_t` | exactly 32 bits | about ±2.1 billion / 0..about 4.3 billion |
| `int64_t` / `uint64_t` | exactly 64 bits | about ±9.2 × 10^18 / 0..about 1.8 × 10^19 |
| `size_t` | unsigned, big enough for any object's size | use for lengths, counts, indexes |
| `ptrdiff_t` | signed result of subtracting two pointers | |
| `intptr_t` / `uintptr_t` | integer wide enough to hold a pointer | rarely needed |

A simple rule that covers 90% of code: **`int` for small everyday numbers, `size_t` for sizes and indexes, `<stdint.h>` types when the exact width is part of the contract**, `double` for floating point (use `float` only when memory or a GPU API demands it).

#### `char` Is a Tiny Integer
`char` is one byte and is used for text, but it's really just a small integer: `'A'` is the number 65 (in ASCII and UTF-8). Whether plain `char` is signed or unsigned depends on the platform (signed on x86, unsigned on most ARM Linux), so for raw bytes use `unsigned char` or `uint8_t`.

#### Printing the Right Way
| Type | `printf` specifier |
| :--- | :--- |
| `int` / `unsigned` | `%d` / `%u` |
| `long` / `long long` | `%ld` / `%lld` |
| `size_t` | `%zu` |
| `double` | `%f`, `%.2f`, `%g` |
| `char` / string | `%c` / `%s` |
| pointer | `%p` (cast to `void *`) |
| `int64_t` | `"%" PRId64` from `<inttypes.h>` |

A wrong specifier is undefined behavior, and `-Wall` catches most of them.

> **Try It Yourself (3 mins):** Compile and run the size program. Then add `printf("%d\n", 'A' + 1);` and `printf("%c\n", 'A' + 1);`. Same number, two interpretations.

---

### 6. Signed vs. Unsigned, Integer Promotion and Overflow

#### Why This Matters
This section is where C's reputation for "gotchas" comes from. Integer arithmetic in C follows rules that make sense for hardware but surprise humans. They cause real security bugs: an integer overflow in a size calculation leads to a too-small `malloc`, which leads to a heap overflow. Ten minutes here saves you days later.

#### Rule 1: Unsigned Wraps, Signed Overflow Is Undefined
**Unsigned** integers do modular arithmetic. They wrap around like a car odometer:
```c
unsigned int u = 0;
u = u - 1;        /* well-defined: u is now 4294967295 (UINT_MAX) */
```
**Signed** integers that overflow cause **undefined behavior (UB)**: the standard places no requirements on what happens. It might wrap, it might trap, or the optimizer might assume it "can't happen" and delete your safety check (Section 30 shows exactly that).
```c
int i = INT_MAX;
i = i + 1;        /* undefined behavior! */
```

#### Rule 2: Small Types Get Promoted to `int`
Before doing arithmetic, C converts anything smaller than `int` (like `char`, `short`, `uint8_t`) up to `int`. This is **integer promotion**:
```c
uint8_t a = 200, b = 100;
int sum = a + b;          /* 300: computed as int, no wraparound */
uint8_t small = a + b;    /* 44: 300 truncated back into 8 bits */
```

#### Rule 3: Mixing Signed and Unsigned Converts to Unsigned
When an operation mixes a signed and an unsigned value of the same rank, the **signed one is converted to unsigned**. Remember the loop from Section 4?
```c
unsigned int limit = 2;
for (int i = -1; i < limit; i++)   /* -1 becomes 4294967295, so i < limit is false */
```
The classic real-world version is comparing against `strlen()` or `sizeof`, which return `size_t` (unsigned):
```c
if (-1 < sizeof(int)) puts("you'd think so");
else                  puts("surprise!");     /* this one prints */
```

#### Habits That Keep You Safe
1. Use `size_t` for sizes and indexes, consistently, so you don't mix signedness.
2. Compile with `-Wall -Wextra` (`-Wsign-compare` catches the mixing).
3. Check for overflow **before** it happens, not after: `if (size != 0 && n > SIZE_MAX / size)` refuses a multiplication that would wrap. C23 adds `<stdckdint.h>` with `ckd_add`, `ckd_sub` and `ckd_mul`, which do the check for you (Section 34). And `calloc(n, size)` does the multiplication check internally.

> **Try It Yourself (4 mins):** Write a program that prints `(uint8_t)(250 + 10)`, `-1 < 1u`, and `big + 1` where `int big = INT_MAX;` (include `<limits.h>`). Compile it with `-fsanitize=undefined` and run it. UBSan flags the signed overflow at run time with the exact line number.

---

### 7. Operators and Control Flow

#### Why This Matters
C's operators and control flow are the template that C++, Java, JavaScript, C#, Go and Rust all borrowed. If you know them, you can read the basic logic of half the world's code. There are only a few C-specific traps to learn.

#### Operators You'll Use Daily
| Kind | Operators | Notes |
| :--- | :--- | :--- |
| Arithmetic | `+ - * / %` | Integer `/` truncates toward zero: `7 / 2` is `3`, `-7 / 2` is `-3` |
| Comparison | `== != < > <= >=` | Result is an `int`: `1` or `0` |
| Logical | `&& \|\| !` | Short-circuit: `p && p->x` never touches `p->x` if `p` is NULL |
| Bitwise | `& \| ^ ~ << >>` | Section 14 |
| Assignment | `= += -= *= /= %= &= \|= ^= <<= >>=` | |
| Increment | `++ --` | `i++` uses then adds; `++i` adds then uses |
| Ternary | `cond ? a : b` | An expression, not a statement |
| Member | `.` and `->` | `s.x` for a struct, `p->x` for a pointer to one |
| Address/deref | `&x` and `*p` | Section 9 |

**Truthiness:** C has no separate "boolean world." Zero (and a null pointer) is false; anything else is true. That's why `if (count = 5)` compiles: it assigns 5 and then tests 5, which is true.

**Precedence traps:** `if (flags & MASK == 0)` parses as `flags & (MASK == 0)`. When you mix bitwise operators with comparisons, **add parentheses**.

#### Control Flow
```c
#include <stdio.h>

int main(void) {
    for (int i = 1; i <= 15; i++) {
        if (i % 15 == 0)      puts("FizzBuzz");
        else if (i % 3 == 0)  puts("Fizz");
        else if (i % 5 == 0)  puts("Buzz");
        else                  printf("%d\n", i);
    }

    int n = 3;
    while (n > 0) {
        printf("countdown %d\n", n--);
    }

    char grade = 'B';
    switch (grade) {
    case 'A':
        puts("excellent");
        break;
    case 'B':
    case 'C':
        puts("solid");
        break;          /* forget this and execution "falls through" to the next case */
    default:
        puts("see me");
    }
    return 0;
}
```

- `do { ... } while (cond);` runs the body at least once.
- `break` leaves the nearest loop or `switch`; `continue` skips to the next iteration.
- `switch` **falls through** without `break`. Sometimes on purpose (`'B'` and `'C'` above); usually a bug. Compile with `-Wimplicit-fallthrough` and mark intentional ones with C23's `[[fallthrough]];`.

#### What About `goto`?
`goto` jumps to a label in the same function. Its reputation is terrible, but there's one idiom you'll see all over the Linux kernel and other serious C: **cleanup on error**.
```c
int process(const char *path) {
    int rc = -1;
    FILE *f = fopen(path, "r");
    if (!f) goto out;
    char *buf = malloc(4096);
    if (!buf) goto close_file;

    /* ... work ... */
    rc = 0;

    free(buf);
close_file:
    fclose(f);
out:
    return rc;
}
```
One exit path, every resource released in reverse order. That's the only `goto` most people ever need.

> **Try It Yourself (3 mins):** Delete the first `break;` in the `switch` above and change `grade` to `'A'`. Predict the output, then run it. Now compile with `-Wimplicit-fallthrough` and read the warning.

---

### 8. Functions and the Stack

#### Why This Matters
Every function call in C creates a **stack frame**: a little scratch area holding that call's local variables, arguments and the address to return to. Understanding the stack explains why returning a pointer to a local variable is a bug, why deep recursion crashes, and what a "stack trace" is showing you.

#### Defining and Declaring Functions
```c
#include <stdio.h>

/* A declaration (prototype): name, return type, parameter types. */
static double area(double w, double h);

int main(void) {
    printf("%.1f\n", area(3.0, 4.5));
    return 0;
}

/* The definition: the actual body. */
static double area(double w, double h) {
    return w * h;
}
```
The compiler reads top to bottom, so it needs a **declaration** before the first call. In multi-file programs those declarations live in header files (Section 17). `static` on a function means "private to this file" (also Section 17).

**C passes everything by value.** The function gets a *copy* of each argument. Changing `w` inside `area` doesn't affect the caller. If you want a function to change the caller's variable, pass a pointer to it (next section).

#### The Stack, Pictured
The stack is a region of memory that grows and shrinks like a stack of plates: each call pushes a frame on top, each return pops it off.
```mermaid
flowchart TD
    subgraph S["The stack while area() is running"]
        F3["area() frame: w=3.0, h=4.5, return address"]
        F2["main() frame: locals, return address"]
        F1["C runtime startup frame"]
    end
    F3 --- F2 --- F1
```
When `area` returns, its frame is gone. The memory isn't erased; it's just "free to reuse," and the next call will overwrite it. That's why this is a classic bug:
```c
int *broken(void) {
    int local = 42;
    return &local;     /* pointer to a frame that's about to vanish */
}
```
The compiler warns ("address of stack memory associated with local variable returned"), and using that pointer is undefined behavior. If you need data to outlive the function, return it by value, have the caller pass in a buffer, or allocate it on the heap (Section 12).

#### Stack Facts Worth Knowing
- **It's small.** Typically 8 MB for the main thread on Linux and macOS, and often much smaller for other threads and on embedded systems. A local `char buf[16 * 1024 * 1024];` will crash.
- **Infinite recursion = stack overflow.** Each call adds a frame until the stack runs out and the OS kills the process with a segfault.
- **Locals are uninitialized.** `int x;` inside a function holds whatever bytes were there before. Always initialize. (`-Wall` warns about many cases; `-ftrivial-auto-var-init=zero` in recent GCC and Clang zeroes them as a safety net.)
- **A stack trace (backtrace)** is just a printout of the frames, top to bottom. Debuggers (Section 22) and sanitizers show you one when something goes wrong.

> **Try It Yourself (3 mins):** Write `int f(int n) { return f(n + 1); }` and call it from `main`. Compile with `-O0` and run: segfault from stack overflow. Now compile with `-O2`: the optimizer may turn the recursion into a loop and the program just hangs forever. Same source, different behavior: your first taste of why optimization levels matter (Ctrl+C to stop it).

---

### 9. Pointers, Explained with Pictures

#### Why This Matters
Pointers are the heart of C and the thing people fear most. The good news: the idea is simple. **Memory is a giant array of bytes, each with a numbered address. A pointer is a variable that holds one of those addresses.** That's it. Everything else is notation.

Think of memory as a long street of mailboxes, each with a house number. A normal variable is a mailbox with a value inside. A pointer is a mailbox with a *house number* written on a slip of paper inside, telling you where to go look.

#### The Two Operators
- `&x` (**address-of**): "What is the house number of `x`?"
- `*p` (**dereference**): "Go to the address stored in `p` and use what's there."

```c
#include <stdio.h>

int main(void) {
    int x = 42;
    int *p = &x;      /* p holds x's address. Read "int *p" as "p points to an int" */
    int **pp = &p;    /* a pointer to a pointer */

    printf("x   = %d\n", x);
    printf("&x  = %p\n", (void *)&x);
    printf("p   = %p\n", (void *)p);      /* same address as &x */
    printf("*p  = %d\n", *p);             /* 42 */
    printf("**pp= %d\n", **pp);           /* 42, two hops */

    *p = 99;                              /* write through the pointer */
    printf("x is now %d\n", x);           /* 99 */
    return 0;
}
```
Here's the picture (addresses are made up but realistic):
```mermaid
flowchart LR
    PP["pp at 0x7ff0 holds 0x7ff8"] --> P["p at 0x7ff8 holds 0x7ffc"]
    P --> X["x at 0x7ffc holds 42"]
```
Follow an arrow once for each `*`. `**pp` follows two arrows and lands on `x`.

#### Why Pointers Exist: Letting a Function Change Your Variable
```c
#include <stdio.h>

static void swap(int *a, int *b) {
    int tmp = *a;
    *a = *b;
    *b = tmp;
}

int main(void) {
    int left = 1, right = 2;
    swap(&left, &right);
    printf("%d %d\n", left, right);   /* 2 1 */
    return 0;
}
```
C passes by value, so `swap` gets copies of two *addresses*, and those addresses still point at the caller's real variables. This is also how C functions "return" multiple results: `scanf("%d", &n)` needs `&n` so it can write into `n`.

#### Pointer Arithmetic
Adding 1 to a pointer moves it forward by **one element**, not one byte. If `p` is an `int *` at address `0x1000` and `int` is 4 bytes, then `p + 1` is `0x1004`. That's what makes pointers and arrays work together (next section):
```c
int nums[3] = {10, 20, 30};
int *p = nums;          /* points at nums[0] */
printf("%d\n", *(p + 2));   /* 30, same as nums[2] */
```
Pointer arithmetic is only valid **within one array** (or one past its end). Wandering outside is undefined behavior, even if you never dereference.

#### NULL: The Pointer to Nowhere
`NULL` (or C23's `nullptr`) is a special value meaning "points at nothing." Functions return it to signal failure (`malloc`, `fopen`, `strchr`), and you **must check** for it:
```c
FILE *f = fopen("missing.txt", "r");
if (f == NULL) {
    perror("fopen");     /* prints: fopen: No such file or directory */
    return 1;
}
```
Dereferencing NULL is undefined behavior. On desktop systems it reliably crashes with a **segmentation fault** (because address 0 is deliberately unmapped), which is honestly the best case.

#### Pointers to Pointers
`int **` shows up in three places: arrays of strings (`char **argv`), functions that need to change *which* thing a caller's pointer points to, and the "pointer to the link" trick for linked lists (you'll see it in our hash table's delete function, Section 25).
#### `void *`: The Generic Pointer
A `void *` is an address with no type attached. You can't dereference it directly; you convert it to a real pointer type first. `malloc` returns `void *` and `qsort` passes `void *` to your comparison function, which is how C does "generic" code (Section 21). In C (unlike C++), a `void *` converts to any object pointer automatically, so you don't need to cast `malloc`'s result.

> [!TIP]
> **Read declarations right to left.** `const char *p` is "p is a pointer to a char that's const." `char *const p` is "p is a const pointer to a char." `int **pp` is "pp is a pointer to a pointer to an int." When it gets truly hairy, `cdecl.org` translates C declarations into English.

> **Try It Yourself (5 mins):** Run the first program twice. Do the addresses change between runs? (They usually do, thanks to **ASLR**, address space layout randomization, a security feature.) Then add `int y = 7; p = &y;` and print `*pp`. Did `**pp` change? Draw the arrows.

---

### 10. Arrays and How They Decay

#### Why This Matters
An array in C is the simplest data structure there is: N elements of one type, packed back to back. But arrays have one weird rule, **decay**, that explains why functions can't tell how big an array is, and why buffer overflows are so common.

#### Declaring and Using Arrays
```c
int scores[5] = {90, 85, 77};        /* the remaining two become 0 */
double grid[3][4] = {0};             /* 3 rows of 4, all zero */
char name[] = "Ada";                 /* size 4: 'A','d','a','\0' */

size_t n = sizeof scores / sizeof scores[0];   /* 5: the classic "count of elements" idiom */
```
Indexes run from `0` to `n - 1`. **There is no bounds checking.** `scores[5] = 1;` writes past the end into whatever happens to live next in memory. The compiler won't stop you (though warnings and sanitizers often will).

#### Decay: Arrays Turn into Pointers
In almost every expression, an array's name **decays** into a pointer to its first element. That's why `int *p = scores;` works, and why `scores[i]` is literally defined as `*(scores + i)`.

The consequence that bites everyone: **when you pass an array to a function, the function receives only a pointer.** The size is lost.
```c
#include <stdio.h>

static void show_size(int arr[]) {          /* this "int arr[]" is really "int *arr" */
    printf("inside:  %zu\n", sizeof arr);   /* 8: the size of a pointer! */
}

int main(void) {
    int scores[5] = {90, 85, 77, 60, 99};
    printf("outside: %zu\n", sizeof scores); /* 20: five 4-byte ints */
    show_size(scores);
    return 0;
}
```
Clang even warns: "sizeof on array function parameter will return size of 'int \*' instead of 'int[]'." The fix is the most important convention in C APIs: **always pass the length alongside the pointer.**
```c
static long sum(const int *arr, size_t n) {
    long total = 0;
    for (size_t i = 0; i < n; i++) total += arr[i];
    return total;
}
```
Look at the standard library and you'll see this pattern everywhere: `memcpy(dst, src, n)`, `fgets(buf, size, f)`, `snprintf(buf, size, ...)`, `qsort(base, n, size, cmp)`.

#### Arrays Are Not Pointers (Exactly)
They *decay* into pointers, but they aren't the same thing:

- `sizeof` an array gives the whole array; `sizeof` a pointer gives 8 (on 64-bit).
- You can't assign to an array (`a = b;` doesn't compile); copy with `memcpy` or a loop.

> **Try It Yourself (3 mins):** Compile the `show_size` program with `-Wall` and read the warning. Then write `scores[5] = 1;` in `main`, compile with `-fsanitize=address -g`, and run it. AddressSanitizer reports a **stack-buffer-overflow** with the exact line.

---

### 11. Strings Are Just `char` Arrays

#### Why This Matters
C has no string type. A "string" is a **convention**: an array of `char` that ends with a zero byte, `'\0'`, called the **null terminator**. Every string function in the standard library walks forward until it hits that zero. Forget it, or write past the end of the array, and you get the single most famous class of security bugs in history: the **buffer overflow**.

#### What a String Looks Like in Memory
```c
char greeting[] = "Hi!";
```
| Index | 0 | 1 | 2 | 3 |
| :--- | :--- | :--- | :--- | :--- |
| Byte | `'H'` (72) | `'i'` (105) | `'!'` (33) | `'\0'` (0) |

Four bytes for three visible characters. `strlen(greeting)` is `3` (it doesn't count the terminator); `sizeof greeting` is `4`.

Two kinds of string you'll see:
```c
char buf[] = "editable";        /* an array on the stack: you own these bytes, you can modify them */
const char *lit = "read-only";  /* a pointer to a string literal: modifying it is undefined behavior */
```

#### The Everyday Toolkit (`<string.h>`)
| Function | What it does | Watch out |
| :--- | :--- | :--- |
| `strlen(s)` | Length, not counting `'\0'` | Walks the whole string every call |
| `strcmp(a, b)` | `0` if equal, negative/positive for ordering | `a == b` compares *addresses*, not text |
| `strchr(s, c)` / `strstr(s, sub)` | Find a character / substring | Return `NULL` if not found |
| `memcpy(dst, src, n)` | Copy `n` bytes | Regions must not overlap (use `memmove` if they might) |
| `memset(p, 0, n)` | Fill `n` bytes | |
| `snprintf(buf, size, fmt, ...)` | Formatted write, **never overflows** `buf` | Returns the length it *wanted*; check for truncation |

#### The Dangerous Ones
- **`gets(buf)`** reads a line with **no idea how big `buf` is**. There is no safe way to use it. It was so bad that C11 *removed it from the language*. Use `fgets(buf, sizeof buf, stdin)`.
- **`strcpy(dst, src)`** and **`strcat(dst, src)`** copy until they hit `'\0'` in `src`, no matter how small `dst` is. Fine when you've *proven* it fits; a vulnerability when the input comes from a user.
- **`sprintf(buf, ...)`** has the same problem. Use `snprintf`.
- **`strncpy(dst, src, n)`** *sounds* like the safe `strcpy`, but it isn't: if `src` is `n` bytes or longer, **it doesn't write a terminator**, and if `src` is shorter it pads the rest with zeros (slow for big buffers). It was designed for fixed-width record fields in early Unix, not for safe copying.

#### The Safe Pattern
`snprintf` is the most portable "copy or build a string safely" tool:
```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char dst[8];
    const char *src = "a string that is far too long";

    int needed = snprintf(dst, sizeof dst, "%s", src);
    if (needed < 0 || (size_t)needed >= sizeof dst) {
        fprintf(stderr, "truncated: needed %d bytes, had %zu\n", needed + 1, sizeof dst);
    }
    printf("[%s]\n", dst);   /* [a strin]: 7 chars plus '\0', always terminated */
    return 0;
}
```
On macOS, the BSDs, and glibc 2.38 or newer, `strlcpy(dst, src, sizeof dst)` does the same thing with less typing and is now part of POSIX. If you must use `strncpy`, always terminate by hand: `dst[sizeof dst - 1] = '\0';`.

#### Reading a Line Safely
```c
char line[256];
if (fgets(line, sizeof line, stdin)) {
    line[strcspn(line, "\n")] = '\0';   /* chop the trailing newline, if any */
}
```
For lines of any length, POSIX `getline()` allocates a buffer that grows as needed (you `free` it afterward).

> **Try It Yourself (4 mins):** Change the `snprintf` example's buffer to `char dst[64]` and confirm the "truncated" message disappears. Then replace `snprintf` with `strcpy(dst, src)` (keep `dst[8]`), compile with `-fsanitize=address -g`, and run. Read the report: that's a stack buffer overflow, caught.

---

### 12. Dynamic Memory: `malloc`, `free` and Who Owns What

#### Why This Matters
Locals live on the stack and die when the function returns. Globals live forever but have a fixed size. When you need memory whose size you only know at run time (a file's contents, a list that grows), or that must outlive the function that created it, you allocate it on the **heap**. In C, *you* manage it: ask for it, track it, give it back exactly once. Most C bugs that make the news are heap bugs.

#### Where Things Live
```mermaid
flowchart TD
    A["Stack: locals and call frames (grows and shrinks automatically)"]
    B["... free space ..."]
    C["Heap: malloc / calloc / realloc (you manage it)"]
    D["Data and BSS: globals and static variables"]
    E["Text: your compiled code and string literals (read-only)"]
    A --- B --- C --- D --- E
```

#### The Four Functions (`<stdlib.h>`)
| Function | What it does |
| :--- | :--- |
| `malloc(size)` | Allocate `size` bytes. Contents are **garbage**. Returns `NULL` on failure. |
| `calloc(n, size)` | Allocate `n * size` bytes, **zeroed**, with built-in overflow checking. |
| `realloc(p, new_size)` | Grow or shrink a block. May move it, returning a new address. |
| `free(p)` | Give it back. `free(NULL)` is a safe no-op. |

#### A Growable Array, Done Right
```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    size_t len = 0, cap = 4;
    int *items = malloc(cap * sizeof *items);   /* "sizeof *items" stays right if the type changes */
    if (!items) return 1;

    for (int i = 0; i < 100; i++) {
        if (len == cap) {
            size_t new_cap = cap * 2;
            int *bigger = realloc(items, new_cap * sizeof *items);
            if (!bigger) {          /* on failure, the old block is still valid */
                free(items);
                return 1;
            }
            items = bigger;
            cap = new_cap;
        }
        items[len++] = i * i;
    }
    printf("len=%zu cap=%zu last=%d\n", len, cap, items[len - 1]);
    free(items);
    items = NULL;                   /* defensive: a later accidental use crashes cleanly */
    return 0;
}
```
Notice `bigger`: never write `items = realloc(items, ...)`. If `realloc` fails it returns `NULL`, you overwrite your only pointer to the old block, and you've leaked it.

#### Ownership: The Convention That Keeps You Sane
C has no garbage collector and no borrow checker, so teams rely on **ownership conventions**, written down in comments and function names:

- **Whoever allocates, frees** (or explicitly hands the job to someone else).
- **Constructors and destructors come in pairs:** `kv_new()` / `kv_free()`, `fopen()` / `fclose()`. If you see a `_new` or `_create`, look for its partner.
- **Document returned pointers.** Does the caller own it ("caller must free") or is it **borrowed** ("valid until the next call; don't free")? Our key-value store's `kv_get` returns a borrowed pointer (Section 24).
- **`const` on a pointer parameter** says "I'll look but not keep or modify."

#### The Big Three Heap Bugs
| Bug | What happens | Typical cause |
| :--- | :--- | :--- |
| **Memory leak** | Memory is never freed; long-running programs grow until they're killed | An early `return` that skips `free` |
| **Double free** | `free` called twice on one block; corrupts the allocator, often exploitable | Two owners each think they're responsible |
| **Use-after-free** | Reading or writing a block after freeing it; the memory may now belong to something else | Keeping a pointer around after `free` |

All three are invisible to the compiler and can look fine in testing. AddressSanitizer catches use-after-free and double free instantly; leak checkers (LeakSanitizer, `valgrind`, macOS `leaks`) catch leaks. Section 29 runs them on a real project.

> **Try It Yourself (4 mins):** In the growable-array program, add `free(items);` a second time just before `return 0`, then delete the `items = NULL;` line first. Build with `-fsanitize=address -g` and run: "attempting double-free." Put `items = NULL;` back and run again: `free(NULL)` is harmless. That one line of defense is why the habit exists.

---

### 13. Structs, Unions, Enums and `typedef`

#### Why This Matters
Real programs model things: a user, a packet, a hash table entry. **Structs** let you bundle related fields into one type. **Enums** name a set of choices. **Unions** let one chunk of memory be several things (but only one at a time). **`typedef`** gives types friendlier names. Together they're how C does "objects" without classes.

#### Structs
```c
#include <stdio.h>
#include <string.h>

struct point {
    double x;
    double y;
};

typedef struct {
    char name[32];
    int age;
    struct point home;
} person;

static void birthday(person *p) {   /* pass a pointer: no copy, and changes stick */
    p->age++;                       /* p->age is shorthand for (*p).age */
}

int main(void) {
    person alex = { .name = "Alex", .age = 29, .home = { .x = 1.5, .y = -2.0 } };
    birthday(&alex);
    printf("%s is %d, lives at (%.1f, %.1f)\n", alex.name, alex.age, alex.home.x, alex.home.y);

    person copy = alex;              /* structs copy by value, all fields at once */
    strcpy(copy.name, "Sam");        /* fits: we know both strings are short */
    printf("%s / %s\n", alex.name, copy.name);
    printf("sizeof(person) = %zu\n", sizeof(person));
    return 0;
}
```

- **Designated initializers** (`.name = ...`) are clear and order-independent; unnamed fields become zero.
- Use `.` on a struct value and `->` on a pointer to a struct.
- Big structs are usually passed by pointer (`const person *` if the function only reads).

#### Padding: Why `sizeof` Is Bigger Than You Expect
CPUs like data **aligned**: a 4-byte `int` at an address divisible by 4, an 8-byte `double` at a multiple of 8. The compiler inserts invisible **padding** bytes to make that happen:
```c
struct padded { char c; int i; char d; };   /* usually 12 bytes, not 6 */
struct packed { int i; char c; char d; };   /* usually 8 bytes: order fields big to small */
```
Padding matters when you write structs to files or the network (different compilers may lay them out differently). For file formats, write fields one at a time with fixed-width types instead of dumping whole structs.

#### Enums
```c
enum log_level { LOG_DEBUG, LOG_INFO, LOG_WARN, LOG_ERROR };   /* 0, 1, 2, 3 */

const char *level_name(enum log_level lvl) {
    switch (lvl) {
    case LOG_DEBUG: return "debug";
    case LOG_INFO:  return "info";
    case LOG_WARN:  return "warn";
    case LOG_ERROR: return "error";
    }
    return "?";
}
```
Enum values are plain integers. The win is readability and the `-Wswitch` warning, which tells you when a `switch` forgets a case. C23 also lets you pick the underlying type: `enum color : uint8_t { RED, GREEN, BLUE };`.

#### Unions and Tagged Unions
A **union** gives all its members the *same* memory, so it's as big as its largest member. You use it when a value can be one of several types. Pair it with an enum "tag" that records which member is live, and you have a **tagged union**, C's version of a Rust `enum` or a TypeScript discriminated union:
```c
typedef enum { VAL_INT, VAL_FLOAT, VAL_TEXT } val_kind;

typedef struct {
    val_kind kind;            /* the tag: which member below is valid */
    union {
        long   i;
        double f;
        char  *s;
    } as;
} value;

```
JSON parsers and interpreters (CPython, Lua) are built on exactly this pattern.

#### `typedef`: Nicknames for Types
`typedef struct { ... } person;` lets you write `person` instead of `struct person`. Styles differ: the Linux kernel avoids typedefs for structs so you can always see that something is a struct, while many libraries typedef everything. Pick one style per project. One very useful trick is the **opaque type**: put `typedef struct kv kv;` in a header without the fields, and callers can hold a `kv *` but can't poke inside. That's encapsulation in C, and our key-value store uses it.

> **Try It Yourself (3 mins):** Print `sizeof(struct padded)` and `sizeof(struct packed)` on your machine. Then add `#include <stddef.h>` and print `offsetof(struct padded, i)` to see where the padding went.

---

### 14. Bits: Bitwise Operators and Bit Fields

#### Why This Matters
Flags, permissions, hardware registers, network headers, hash functions, compression: all of them work on individual bits. C gives you direct, fast access to bits, which is one reason it rules embedded systems and protocol code.

#### The Operators
| Operator | Name | Example (8-bit) | Result |
| :--- | :--- | :--- | :--- |
| `a & b` | AND | `0b1100 & 0b1010` | `0b1000` |
| `a \| b` | OR | `0b1100 \| 0b1010` | `0b1110` |
| `a ^ b` | XOR | `0b1100 ^ 0b1010` | `0b0110` |
| `~a` | NOT (flip all) | `(uint8_t)~0b00001111` | `0b11110000` |
| `a << n` | shift left | `1 << 3` | `0b1000` (8) |
| `a >> n` | shift right | `0b1000 >> 2` | `0b0010` |

*(`0b` binary literals are standard in C23 and a long-standing GCC/Clang extension before that.)*

#### The Four Moves You'll Use Forever
```c
#include <stdint.h>
#include <stdio.h>

#define FLAG_READ   (1u << 0)
#define FLAG_WRITE  (1u << 1)
#define FLAG_EXEC   (1u << 2)

int main(void) {
    uint32_t perms = 0;
    perms |= FLAG_READ | FLAG_WRITE;     /* set bits */
    perms &= ~FLAG_WRITE;                /* clear a bit */
    perms ^= FLAG_EXEC;                  /* toggle a bit */
    if (perms & FLAG_READ) puts("readable");          /* test a bit */
    if (!(perms & FLAG_WRITE)) puts("not writable");
    printf("perms = 0x%x\n", perms);     /* 0x5 */
    return 0;
}
```
This is exactly how Unix file permissions work (`0755` is three groups of read/write/execute bits) and how `open()` flags combine (`O_WRONLY | O_CREAT | O_TRUNC`, Section 31).

#### Rules That Avoid Nasty Surprises
- **Do bit work on unsigned types.** Shifting a negative signed number, or shifting a 1 into the sign bit (`1 << 31` on a 32-bit `int`), is undefined or implementation-defined. Write `1u << 31`.
- **Never shift by the type's width or more.** `x << 32` on a 32-bit value is undefined behavior; it does *not* reliably give 0.
- **Watch integer promotion with `~`.** Even on a `uint8_t`, `~a` promotes `a` to `int` first and flips all 32 bits (`~0b00001111` is `0xFFFFFFF0`, so `~a == 0b11110000` is false). Cast or mask back to the width you want: `(uint8_t)~a`.
- **Parenthesize.** `x & 1 == 0` means `x & (1 == 0)`.

#### Bit Fields
A struct can declare fields that are just a few bits wide:
```c
struct rgb565 {
    unsigned blue  : 5;
    unsigned green : 6;
    unsigned red   : 5;
};
```
Bit fields are convenient for packing flags, but **their exact layout (bit order, padding) is implementation-defined**. Never use them to match a file format, a network packet or a hardware register across compilers; use explicit masks and shifts for that:
```c
uint16_t pixel = 0xF81F;                 /* magenta in RGB565 */
unsigned red   = (pixel >> 11) & 0x1F;   /* top 5 bits */
unsigned green = (pixel >> 5)  & 0x3F;   /* middle 6 bits */
unsigned blue  =  pixel        & 0x1F;   /* bottom 5 bits */
```

> **Try It Yourself (3 mins):** Write a function `int popcount(uint32_t x)` that counts the 1 bits using `x & 1` and `x >>= 1` in a loop. Compare with the built-in `__builtin_popcount(x)` (GCC/Clang) on a few values.

---

### 15. `const` and `volatile`

#### Why This Matters
These two keywords are **promises** about a variable. `const` promises *you* won't change it, which lets the compiler catch mistakes and makes APIs self-documenting. `volatile` warns the *compiler* that something outside your code might change it, which is essential for hardware and signal handlers, and almost never what you want anywhere else.

#### `const`: "I Won't Modify This"
```c
size_t count_spaces(const char *s) {     /* promise: I only read the string */
    size_t n = 0;
    for (; *s; s++) if (*s == ' ') n++;
    return n;
}
```

- `const char *s` is a pointer to read-only chars. The *pointer* can move (`s++`), the *chars* can't change.
- `char *const s` is a fixed pointer to modifiable chars.
- `const char *const s` is both.

Put `const` on every pointer parameter you only read. It documents intent, the compiler enforces it, and callers can safely pass string literals. A function that takes `char *` is quietly announcing "I might write to this."

`const` variables are **not** compile-time constants in C (unlike C++). `const int N = 10; int arr[N];` makes a variable-length array, not a fixed one. For true constants use an `enum`, a `#define`, or C23's `constexpr int N = 10;`.

#### `volatile`: "Someone Else Might Change This"
Normally the optimizer assumes memory only changes when your code changes it. So in this loop:
```c
int ready = 0;
while (!ready) { }   /* the optimizer may read 'ready' once and loop forever */
```
If `ready` is set by hardware, an interrupt, or a signal handler, the compiler doesn't know that. `volatile` forces a real memory read or write every single time:
```c
volatile uint32_t *const STATUS_REG = (volatile uint32_t *)0x40021000;  /* made-up address */
while ((*STATUS_REG & 0x1) == 0) { }   /* wait for the hardware's ready bit */
```
Legitimate uses: **memory-mapped hardware registers** (Section 36), variables shared with **signal handlers** (use `volatile sig_atomic_t`, Section 31), and `setjmp`/`longjmp` edge cases.

> [!CAUTION]
> **`volatile` is not for threads.** It doesn't make operations atomic and doesn't order memory between CPU cores. For data shared between threads, use `<stdatomic.h>` (`atomic_int`) or a mutex. This is one of the most common misconceptions in C, and older tutorials get it wrong.

> **Try It Yourself (2 mins):** Write `void shout(char *s)` and call it with `shout("hello")`. Now change the parameter to `const char *s` and add a line `s[0] = 'H';` inside. Read the compiler error. The `const` caught a write to a string literal before it ever ran.

---

## Part 3: The Everyday Toolbelt

You can now read and write single-file C. Real projects are bigger: many files, headers, a build system, the standard library, and a debugger for when things go sideways. This part is the toolbelt you'll reach for every day, and Part 4 puts all of it to work.

### 16. The Preprocessor: Macros, Include Guards and `#if`

#### Why This Matters
Every line starting with `#` is handled by the **preprocessor**, a text-substitution pass that runs before the compiler sees anything (Section 3). It's how C does imports, constants, compile-time configuration and platform differences. It's also a blunt instrument: it knows nothing about types or scope, so it's easy to misuse.

#### `#include`
```c
#include <stdio.h>     /* angle brackets: search the system include paths */
#include "kv.h"        /* quotes: search next to this file first, then -I paths */
```
`#include` literally pastes the file's text in place. `-Ipath` on the command line adds a folder to the search list.

#### Object-Like and Function-Like Macros
```c
#define BUF_SIZE 4096
#define ARRAY_LEN(a) (sizeof(a) / sizeof((a)[0]))
#define MAX(a, b) ((a) > (b) ? (a) : (b))
```
Three rules for writing macros that don't bite:

1. **Parenthesize every parameter and the whole body.** Without them, `#define SQUARE(x) x * x` makes `SQUARE(1 + 2)` expand to `1 + 2 * 1 + 2`, which is 5.
2. **Beware double evaluation.** `MAX(i++, j)` increments `i` twice if it's larger. When you can, use a `static inline` function instead: same speed, real type checking, no surprises.
3. **Wrap multi-statement macros in `do { ... } while (0)`** so they behave like one statement after an `if`:
```c
#define LOG_ERR(msg) do { fprintf(stderr, "%s:%d: %s\n", __FILE__, __LINE__, msg); } while (0)
```
`__FILE__`, `__LINE__` and `__func__` are built-in names that give you the current location: perfect for logging and test macros.

Inside a macro, `#x` turns an argument into a string literal (**stringizing**); Section 28 uses it to print failing test expressions.

#### Include Guards
If two headers both include `kv.h`, its contents get pasted twice and you get "redefinition" errors. Every header gets a guard:
```c
#ifndef KV_H
#define KV_H

/* ... declarations ... */

#endif
```
The first include defines `KV_H`; every later include skips straight to `#endif`. Many projects use `#pragma once` instead. It isn't in the standard, but every major compiler supports it. Either is fine; pick one.

#### Conditional Compilation
```c
#ifdef _WIN32
    #include <windows.h>
    #define PATH_SEP '\\'
#else
    #include <unistd.h>
    #define PATH_SEP '/'
#endif

#ifndef NDEBUG
    #define DEBUG_PRINT(...) fprintf(stderr, __VA_ARGS__)
#else
    #define DEBUG_PRINT(...) ((void)0)
#endif
```
You can define macros from the command line with `-D`: `cc -DNDEBUG -O2 ...` turns off `assert()` (from `<assert.h>`) and the debug prints above in release builds.

> [!TIP]
> **When a macro misbehaves, look at what it expanded to.** `cc -E file.c | less` shows the code the compiler actually saw. It's the fastest way to debug a macro.

> **Try It Yourself (3 mins):** Define the broken `#define SQUARE(x) x * x`, print `SQUARE(1 + 2)`, and see 5. Run `cc -E` on the file and find the expanded line. Fix the macro with parentheses, then rewrite it as `static inline int square(int x)`.

---

### 17. Multi-File Programs, Headers and Linkage (`static` / `extern`)

#### Why This Matters
Nobody writes a 20,000-line `main.c`. Splitting code into files gives you faster rebuilds (only changed files recompile), clear boundaries between parts of a program, and reusable libraries. C's model is simple once you see it: **headers declare, `.c` files define, the linker connects.**

#### The Model
- A **header** (`.h`) holds **declarations**: function prototypes, type definitions, macros, `extern` variables. It's a promise: "these things exist somewhere."
- A **source file** (`.c`) holds **definitions**: the actual function bodies and variable storage. Each `.c` (plus everything it includes) is a **translation unit**, compiled on its own into a `.o` file.
- The **linker** matches every "I need `kv_get`" in one `.o` with the "here's `kv_get`" in another.

```mermaid
flowchart LR
    H["kv.h (declarations)"] -.->|"#include"| A["kv.c"]
    H -.->|"#include"| B["main.c"]
    A -->|"cc -c"| AO["kv.o defines kv_get"]
    B -->|"cc -c"| BO["main.o needs kv_get"]
    AO --> L["linker"]
    BO --> L
    L --> X["kvs (executable)"]
```

#### Linkage: Who Can See What
| You write | At file scope it means | Visible to |
| :--- | :--- | :--- |
| `int counter = 0;` | Definition with **external linkage** | Every file in the program |
| `extern int counter;` | Declaration only: "it's defined elsewhere" | (lets this file use it) |
| `static int counter = 0;` | Definition with **internal linkage** | This `.c` file only |
| `static void helper(void)` | Private function | This `.c` file only |

**Make everything `static` unless another file needs it.** It's C's version of "private": it prevents name collisions between files and lets the compiler optimize more aggressively (and warn when a helper is unused).

#### What Goes in a Header (and What Doesn't)
**Yes:** prototypes, `typedef`s, struct definitions callers need, `#define` constants, `static inline` helpers, `extern` declarations.
**No:** function bodies (unless `static inline`) or variable definitions. Put `int counter = 0;` in a header that two files include and you get a "duplicate symbol" link error, because both files now define it.

#### A Tiny Two-File Example
```c
/* greet.h */
#ifndef GREET_H
#define GREET_H
void greet(const char *name);
#endif
```
```c
/* greet.c */
#include <stdio.h>
#include "greet.h"

static int times_called = 0;          /* private to greet.c */

void greet(const char *name) {
    printf("Hello, %s! (call #%d)\n", name, ++times_called);
}
```
```c
/* main.c */
#include "greet.h"

int main(void) {
    greet("Alex");
    greet("Sam");
    return 0;
}
```
```bash
cc -c greet.c          # -> greet.o
cc -c main.c           # -> main.o
cc greet.o main.o -o greet_demo
./greet_demo
```
Edit only `main.c`? Recompile just `main.o` and relink. Across hundreds of files, that's the difference between seconds and minutes, and it's exactly what `make` automates.

> **Try It Yourself (4 mins):** Build the three files above. Then try `cc main.c -o oops` (forgetting `greet.c`) and read the linker error. Now add `int times_called;` to `main.c` and remove `static` in `greet.c`: what does the linker say?

---

### 18. Build Systems: `make`, CMake and a Little Meson

#### Why This Matters
Typing `cc -c` for every file gets old after two files. A **build system** knows which files depend on which, rebuilds only what changed, and gives everyone on the team the same flags. You'll meet three in the wild.

| Tool | Where you see it | Why |
| :--- | :--- | :--- |
| **`make`** | Everywhere: kernels, small projects, glue scripts | Installed on every Unix, tiny, direct |
| **CMake** | Most cross-platform C and C++ projects, IDEs | Generates build files for make, Ninja, Visual Studio and Xcode |
| **Meson** | GNOME, systemd, Mesa and many newer projects | Clean syntax, fast (uses Ninja), sane defaults |

#### `make` in Five Minutes
A `Makefile` is a list of **rules**: a **target**, its **prerequisites**, and the **recipe** (shell commands) that builds the target from them.
```make
CC     = cc
CFLAGS = -std=c17 -Wall -Wextra -g

greet_demo: main.o greet.o
	$(CC) $(CFLAGS) main.o greet.o -o greet_demo

main.o: main.c greet.h
	$(CC) $(CFLAGS) -c main.c

greet.o: greet.c greet.h
	$(CC) $(CFLAGS) -c greet.c

.PHONY: clean
clean:
	rm -f *.o greet_demo
```
`make` compares file timestamps: if a prerequisite is newer than the target, it re-runs the recipe. Edit `greet.h` and both `.o` files rebuild; edit `main.c` and only `main.o` does.

> [!WARNING]
> **Recipe lines must start with a real Tab character, not spaces.** The error "missing separator" almost always means your editor turned a Tab into spaces. Configure your editor to keep tabs in Makefiles.

Handy built-ins: `$@` is the target, `$<` is the first prerequisite, `$^` is all of them, and a **pattern rule** like `%.o: %.c` handles every `.c` file at once. Part 4's Makefile uses all of these plus automatic header dependency tracking. Run `make -j8` to build eight files in parallel.

#### CMake
CMake doesn't build anything itself. It *generates* a build (Makefiles, Ninja files, a Visual Studio solution) from a `CMakeLists.txt`:
```cmake
cmake_minimum_required(VERSION 3.20)
project(kvs C)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)   # for clangd and clang-tidy

add_library(kvcore src/kv.c src/store.c)
target_include_directories(kvcore PUBLIC src)
target_compile_options(kvcore PRIVATE
    $<$<C_COMPILER_ID:MSVC>:/W4>
    $<$<NOT:$<C_COMPILER_ID:MSVC>>:-Wall -Wextra -Wpedantic>
)

add_executable(kvs src/main.c)
target_link_libraries(kvs PRIVATE kvcore)

enable_testing()
add_executable(test_kv tests/test_kv.c)
target_link_libraries(test_kv PRIVATE kvcore)
add_test(NAME kv COMMAND test_kv)
```
```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug   # configure (once)
cmake --build build                            # build
ctest --test-dir build                         # run the tests
```
The **out-of-source build** (`-B build`) keeps generated files out of your source tree. Modern CMake is "target-based": attach include paths and flags to targets with `target_*` commands, not global variables.

#### Meson (A Taste)
```meson
project('kvs', 'c', default_options: ['c_std=c17', 'warning_level=3'])
core = static_library('kvcore', 'src/kv.c', 'src/store.c')
executable('kvs', 'src/main.c', link_with: core)
test('kv', executable('test_kv', 'tests/test_kv.c', link_with: core, include_directories: 'src'))
```
```bash
meson setup build && meson compile -C build && meson test -C build
```
Meson even has a one-word sanitizer switch: `meson setup build -Db_sanitize=address,undefined`.

**Which one?** For a small project or learning: `make`. For anything that must build on Windows too, or that people will open in an IDE: CMake (it's the de facto standard). If you're joining a project, use whatever it already uses. Install CMake and Meson with your package manager (`brew install cmake meson`, `sudo apt install cmake meson`).

> **Try It Yourself (4 mins):** Save the Makefile above next to the `greet` files from Section 17 (with real tabs!). Run `make`, then `make` again ("is up to date"). `touch greet.h` and run `make` once more to watch both objects rebuild.

---

### 19. A Tour of the Standard Library

#### Why This Matters
C's standard library is small, which is both a strength (it's everywhere, even on tiny chips) and a weakness (no hash tables, no JSON, no networking). Knowing what's in it saves you from reinventing `qsort`; knowing what *isn't* tells you when to reach for POSIX or a third-party library.

| Header | What you get | Highlights |
| :--- | :--- | :--- |
| `<stdio.h>` | Input/output | `printf`, `fprintf`, `snprintf`, `fopen`, `fgets`, `fread`, `fwrite`, `perror` |
| `<stdlib.h>` | General utilities | `malloc`/`free`, `strtol`, `strtod`, `qsort`, `bsearch`, `exit`, `getenv`, `abs` |
| `<string.h>` | Strings and memory | `strlen`, `strcmp`, `strchr`, `strstr`, `memcpy`, `memmove`, `memset`, `strerror` |
| `<ctype.h>` | Character tests | `isdigit`, `isalpha`, `isspace`, `tolower` (pass an `unsigned char` value!) |
| `<math.h>` | Math | `sqrt`, `pow`, `sin`, `floor`, `fabs`, `isnan` (link with `-lm` on Linux) |
| `<time.h>` | Time | `time`, `clock`, `strftime`, `timespec_get`, `localtime`, `gmtime` |
| `<errno.h>` | Error codes | `errno`, `ENOENT`, `EACCES`, `ENOMEM` |
| `<stdint.h>` / `<inttypes.h>` | Fixed-width integers | `uint32_t`, `PRIu64` |
| `<stdbool.h>` | `bool` before C23 | In C23, `bool` is a keyword |
| `<assert.h>` | Debug checks | `assert(x)`; `static_assert` for compile-time checks |

#### Parsing Numbers Properly: `strtol`, Not `atoi`
`atoi("abc")` returns 0, the same as `atoi("0")`, and overflow is undefined. `strtol` tells you what went wrong:
```c
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>

/* Parse a whole string as a base-10 long. Returns 0 on success. */
int parse_long(const char *s, long *out) {
    char *end;
    errno = 0;
    long v = strtol(s, &end, 10);
    if (end == s || *end != '\0') return -1;   /* no digits, or junk after them */
    if (errno == ERANGE) return -1;            /* too big or too small */
    *out = v;
    return 0;
}

int main(int argc, char *argv[]) {
    long n;
    for (int i = 1; i < argc; i++) {
        if (parse_long(argv[i], &n) == 0) printf("%s -> %ld\n", argv[i], n);
        else                              printf("%s -> invalid\n", argv[i]);
    }
    return 0;
}
```

#### `errno`: How the Library Reports Errors
Many library and system functions signal failure with a return value (`NULL`, `-1`, `EOF`) and put the *reason* in the global `errno`. Read it right away, before another call overwrites it:
```c
FILE *f = fopen("/root/secret", "r");
if (!f) {
    fprintf(stderr, "open failed: %s\n", strerror(errno));  /* "Permission denied" */
    /* or simply: perror("/root/secret"); */
}
```
`errno` is only meaningful **after a call reported failure**. A successful call may leave junk in it.

#### Time
`time(NULL)` gives seconds since 1970, `strftime` formats a date (`"%Y-%m-%d %H:%M:%S"`), and `clock()` measures CPU time. For wall-clock timing on POSIX systems use `clock_gettime(CLOCK_MONOTONIC, &ts)`.

> **Try It Yourself (3 mins):** Build the `strtol` program as `num` and run `./num 42 -7 12abc "" 99999999999999999999`. Then swap in `atoi` and compare the answers for the bad inputs.

---

### 20. File I/O

#### Why This Matters
Config files, logs, data files, our key-value store: nearly every program reads or writes files. C gives you two layers: the portable, buffered **`FILE *` streams** from `<stdio.h>`, and the lower-level POSIX **file descriptors** (Section 31). Start with streams.

#### Opening, Reading, Writing, Closing
| Mode | Meaning |
| :--- | :--- |
| `"r"` | Read; file must exist |
| `"w"` | Write; creates or **truncates** (erases!) |
| `"a"` | Append; creates if missing |
| `"r+"` / `"w+"` | Read and write |
| add `"b"` | Binary (matters on Windows; harmless elsewhere) |

```c
#include <stdio.h>

int main(void) {
    FILE *out = fopen("notes.txt", "w");
    if (!out) { perror("notes.txt"); return 1; }
    for (int i = 1; i <= 3; i++) fprintf(out, "line %d\n", i);
    if (fclose(out) != 0) { perror("close"); return 1; }   /* buffered data hits disk here */

    FILE *in = fopen("notes.txt", "r");
    if (!in) { perror("notes.txt"); return 1; }
    char line[128];
    int n = 0;
    while (fgets(line, sizeof line, in)) {
        printf("%d: %s", ++n, line);
    }
    if (ferror(in)) perror("read");
    fclose(in);
    return 0;
}
```
Three habits in that code: **check `fopen`**, **loop on the read function's return value** (not `while (!feof(f))`, a classic bug that processes the last line twice), and **check `fclose` on files you wrote**, because a full disk might only show up when the buffer is flushed.

#### Binary Data
Use `fread`/`fwrite`, which return the number of *items* transferred. Binary files raise **endianness**: x86 and ARM are little-endian, network protocols are big-endian. For portable files, write bytes in a defined order with shifts (Section 14).

#### Buffering and the Three Standard Streams
`stdin`, `stdout` and `stderr` are open before `main` runs. `stdout` is usually **line-buffered** in a terminal but **fully buffered** when piped to a file, which is why `printf` debugging output sometimes "disappears" when a program crashes: it was still in the buffer. `stderr` is unbuffered. So: print diagnostics to `stderr`, or call `fflush(stdout)`.

#### Write Safely: Temp File, Then Rename
If your program crashes halfway through writing a file, you've destroyed the old version and written half a new one. The fix: write to `file.tmp`, close it, then `rename("file.tmp", "file")`. On POSIX systems `rename` within one file system is **atomic**: readers see either the old file or the new one, never a mix. Our key-value store does exactly this.

> **Try It Yourself (3 mins):** Run the program above, then run it again with its output piped: `./a.out | cat`. Same output. Now add `int *p = NULL; *p = 1;` after the loop (a deliberate crash), and compare `./a.out` with `./a.out | cat`. Where did the output go in the piped run?

---

### 21. Function Pointers and Callbacks

#### Why This Matters
A **function pointer** holds the address of a function, so you can pass behavior around like data. It's how C does callbacks, plugins, event handlers, "virtual methods" and generic algorithms. The standard library's `qsort` is the classic example: it can sort *anything* because you hand it the comparison.

#### The Syntax (Use a `typedef`)
```c
int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

typedef int (*binop)(int, int);      /* binop = "pointer to function taking two ints, returning int" */

int apply(binop f, int x, int y) { return f(x, y); }

/* apply(add, 3, 4) == 7, apply(mul, 3, 4) == 12 */
```
A function's name decays into a pointer to it, just like an array's name, so `apply(add, 3, 4)` needs no `&`.

#### `qsort`: Sort Anything
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct { const char *name; int score; } player;

static int by_score_desc(const void *a, const void *b) {
    const player *pa = a, *pb = b;
    return (pb->score > pa->score) - (pb->score < pa->score);   /* no overflow, unlike pb - pa */
}

static int by_name(const void *a, const void *b) {
    const player *pa = a, *pb = b;
    return strcmp(pa->name, pb->name);
}

int main(void) {
    player team[] = { {"Sam", 72}, {"Alex", 95}, {"Jordan", 88}, {"Riley", 95} };
    size_t n = sizeof team / sizeof team[0];

    qsort(team, n, sizeof team[0], by_score_desc);
    for (size_t i = 0; i < n; i++) printf("%-7s %d\n", team[i].name, team[i].score);

    qsort(team, n, sizeof team[0], by_name);
    printf("first by name: %s\n", team[0].name);
    return 0;
}
```
The comparison function gets two `const void *` pointers to elements and returns negative, zero or positive. The `(a > b) - (a < b)` trick avoids the overflow you'd risk with `return a - b;` on large values.

#### Callbacks with a Context Pointer
When a library calls you back, you usually need some state of your own. The C convention is an extra **`void *ctx`** ("context" or "user data") argument that the library passes through untouched:
```c
typedef void (*visit_fn)(const char *key, const char *value, void *ctx);
void kv_foreach(const kv *t, visit_fn fn, void *ctx);
```
That's straight out of our key-value store (Section 24), where the same `kv_foreach` prints pairs in one place and writes them to a file in another, just by passing different callbacks and contexts.

> **Try It Yourself (3 mins):** Add a third comparator `by_score_asc` to the `qsort` program, then build a `binop ops[] = { add, mul };` table and call `ops[i](6, 7)` in a loop.

---

### 22. Debugging with `lldb` and `gdb`

#### Why This Matters
`printf` debugging works, and everyone does it. But when a program segfaults, a **debugger** takes you straight to the crashing line, shows every variable in every frame, and lets you step through code one line at a time. Ten minutes learning one saves hours of guessing.

**`gdb`** (the GNU Debugger) is the standard on Linux. **`lldb`** (from LLVM) is the default on macOS and ships with the Xcode Command Line Tools. Their commands are close cousins.

#### Build for Debugging
```bash
cc -g -O0 -Wall -Wextra crash.c -o crash
```
`-g` adds debug info (file and line numbers, variable names); `-O0` stops the optimizer from reordering code and "optimizing out" variables you want to inspect.

#### A Crash to Investigate
```c
#include <stdio.h>
#include <string.h>

static size_t count_words(const char *s) {
    size_t n = 0;
    int in_word = 0;
    for (; *s; s++) {
        if (*s == ' ') in_word = 0;
        else if (!in_word) { in_word = 1; n++; }
    }
    return n;
}

int main(int argc, char *argv[]) {
    const char *text = argc > 1 ? argv[1] : NULL;   /* bug: NULL when no argument */
    printf("%zu words\n", count_words(text));
    return 0;
}
```

#### The Session
```bash
lldb ./crash          # or: gdb ./crash
```
```text
(lldb) run
Process 4242 stopped
* thread #1, stop reason = EXC_BAD_ACCESS (code=1, address=0x0)
    frame #0: crash`count_words(s=0x0000000000000000) at crash.c:7:12
(lldb) bt
* frame #0: crash`count_words(s=0x0000000000000000) at crash.c:7:12
  frame #1: crash`main(argc=1, argv=...) at crash.c:16:27
(lldb) frame select 1
(lldb) frame variable text
(const char *) text = 0x0000000000000000
```
*(Output trimmed; exact wording and addresses vary by version.)* Address `0x0` plus `s=0x0...` in the top frame: a NULL pointer, passed from `main` line 16. Mystery solved in four commands.

#### The Commands That Matter
| Job | `lldb` | `gdb` |
| :--- | :--- | :--- |
| Start with arguments | `lldb -- ./prog a b` then `run` | `gdb --args ./prog a b` then `run` |
| Breakpoint on a function / line | `b count_words` / `b crash.c:7` | `break count_words` / `break crash.c:7` |
| Backtrace (call stack) | `bt` | `bt` |
| Move to another frame | `frame select 1` (or `up`) | `frame 1` (or `up`) |
| Show locals | `frame variable` (`v`) | `info locals` |
| Print an expression | `p *s`, `p arr[3]` | `p *s`, `p arr[3]` |
| Step over / into / out | `n` / `s` / `finish` | `next` / `step` / `finish` |
| Continue | `c` | `continue` |
| Watch a variable change | `watchpoint set variable x` | `watch x` |
| Quit | `q` | `q` |

#### Core Dumps: Debugging After the Fact
When a program crashes, Linux can save a **core dump** (a snapshot of its memory) that you load into the debugger later: run `ulimit -c unlimited` in the shell first, then `gdb ./prog core` (on systemd distros, `coredumpctl gdb` finds the latest one).

> **Try It Yourself (5 mins):** Build `crash.c` with `-g -O0` and reproduce the session. Then `run "hello pro enough world"` inside the debugger (it reuses the binary with new arguments), set `b count_words`, and step through with `n` while watching `n` and `in_word` with `v`.

---

## Part 4: Hands-On: Build a Real Program (Sections 23–29)

Time to put it all together. Over the next seven sections we'll build **`kvs`**, a tiny persistent key-value store: a command-line tool that saves `key → value` pairs to a file. It's small (about 300 lines), but it's *real*: multiple files, an opaque type with an ownership contract, a hash table that grows, crash-safe saves, a Makefile with dependency tracking, unit tests, and a sanitizer-clean bill of health. Each section names the tools from Parts 1–3 it uses. To follow along, `mkdir -p kvs/src kvs/tests` and drop in each file.

### 23. The Plan: A Tiny Key-Value Store

**The goal:**
```bash
./build/kvs db.tsv set editor vim
./build/kvs db.tsv set lang C
./build/kvs db.tsv get lang        # prints: C
./build/kvs db.tsv list            # prints every key=value
./build/kvs db.tsv del editor
```
The store is a plain text file, one `key<TAB>value` per line, so you can inspect it with `cat`. On each run the program loads the file into an in-memory **hash table**, does one operation, and (for `set`/`del`) saves it back.

**The layout:**
```text
kvs/
├── Makefile
├── src/
│   ├── kv.h       # public API of the hash table (opaque type)
│   ├── kv.c       # the hash table itself
│   ├── store.h    # load/save API
│   ├── store.c    # file I/O, crash-safe save
│   └── main.c     # command-line interface
└── tests/
    └── test_kv.c  # unit tests
```

```mermaid
flowchart TD
    M["main.c (CLI: parse args)"] --> S["store.c (load and save)"]
    M --> K["kv.c (hash table)"]
    S --> K
    T["tests/test_kv.c"] --> K
    S --> F[("db.tsv on disk")]
```
Each module talks to the others only through a header, so `kv.c` (which knows nothing about files) is testable on its own.

**Why a hash table?** It's the data structure behind Python's `dict`, JavaScript objects and every cache you've used, and C's standard library doesn't have one, so writing one is a rite of passage. The idea: run the key through a **hash function** to get a number, use that number (mod the table size) to pick a **bucket**, and keep a short linked list in each bucket for keys that collide. Lookups are fast on average because each chain stays short.

```mermaid
flowchart LR
    K1["key: lang"] -->|"hash mod 16 = 3"| B3["bucket 3"]
    K2["key: editor"] -->|"hash mod 16 = 9"| B9["bucket 9"]
    K3["key: shell"] -->|"hash mod 16 = 3"| B3
    B3 --> E1["shell = zsh"] --> E2["lang = C"]
    B9 --> E3["editor = vim"]
```
*(Bucket numbers are illustrative. New entries go at the front of the chain.)*

---

### 24. The Header: Designing the API and the Ownership Contract

**Uses:** headers and include guards (Sections 16–17), opaque types (Section 13), function pointers (Section 21), `const` (Section 15).

Start with the header, because the header *is* the design. Everything a caller can do, and every promise about memory, lives here.

```c
/* src/kv.h */
#ifndef KV_H
#define KV_H

#include <stddef.h>

typedef struct kv kv;   /* opaque: callers never see the fields */

kv         *kv_new(void);
void        kv_free(kv *t);
int         kv_set(kv *t, const char *key, const char *value); /* 0 ok, -1 no memory */
const char *kv_get(const kv *t, const char *key);              /* NULL if missing; borrowed */
int         kv_del(kv *t, const char *key);                    /* 1 removed, 0 not found */
size_t      kv_count(const kv *t);

typedef void (*kv_visit_fn)(const char *key, const char *value, void *ctx);
void        kv_foreach(const kv *t, kv_visit_fn fn, void *ctx);

#endif
```

Read it as a contract:

- **`typedef struct kv kv;`** declares the type without its fields: an **opaque type**. Callers can hold a `kv *` and pass it around, but can't reach inside. We can change the implementation later without breaking anyone.
- **`kv_new` / `kv_free`** are the constructor/destructor pair. Whoever calls `kv_new` owns the table and must call `kv_free`.
- **`kv_set` copies** both strings. The caller keeps ownership of what it passed in (so passing a stack buffer or `argv[3]` is fine).
- **`kv_get` returns a borrowed pointer** (`const char *`, "borrowed" in the comment): it belongs to the table, it's valid until that key is changed or deleted or the table is freed, and the caller must not `free` it.
- **Errors are return values.** `0`/`-1`, `1`/`0`, `NULL`: documented, boring and checkable. C has no exceptions, so boring is good.
- **`kv_foreach` takes a callback plus a `void *ctx`**, the C callback convention from Section 21.

> [!TIP]
> **Write the ownership rules in the header comments.** "Borrowed," "caller frees," "copies the input": three words each, and they prevent most leaks and double frees before a line of implementation exists.

---

### 25. Implementing the Hash Table

**Uses:** structs (Section 13), pointers and pointers-to-pointers (Section 9), `malloc`/`calloc`/`free` and ownership (Section 12), `<stdint.h>` and unsigned arithmetic (Sections 5–6), `static` helpers (Section 17).

#### The Data and the Hash
```c
/* src/kv.c (part 1) */
#include "kv.h"

#include <stdint.h>
#include <stdlib.h>
#include <string.h>

typedef struct entry {
    char *key;
    char *value;
    struct entry *next;          /* chain for keys that land in the same bucket */
} entry;

struct kv {
    entry **buckets;
    size_t nbuckets;
    size_t count;
};

/* FNV-1a: tiny, decent spread, good enough for a hash table */
static uint64_t hash(const char *s) {
    uint64_t h = 14695981039346656037u;
    for (; *s; s++) {
        h ^= (unsigned char)*s;
        h *= 1099511628211u;
    }
    return h;
}

static char *dup_str(const char *s) {
    size_t n = strlen(s) + 1;
    char *p = malloc(n);
    if (p) memcpy(p, s, n);
    return p;
}
```
The real `struct kv` lives here, invisible to callers. **FNV-1a** is a classic, tiny hash function: XOR in each byte, multiply by a prime. Using `uint64_t` makes the overflow on multiply *well-defined* wraparound (unsigned, Section 6), which is exactly what a hash wants. The `(unsigned char)` cast keeps bytes above 127 from turning negative on platforms where `char` is signed. `dup_str` is our own copy of POSIX `strdup` (which only became standard C in C23).

#### Create and Destroy
```c
kv *kv_new(void) {
    kv *t = malloc(sizeof *t);
    if (!t) return NULL;
    t->nbuckets = 16;
    t->count = 0;
    t->buckets = calloc(t->nbuckets, sizeof *t->buckets);
    if (!t->buckets) { free(t); return NULL; }
    return t;
}

void kv_free(kv *t) {
    if (!t) return;
    for (size_t i = 0; i < t->nbuckets; i++) {
        entry *e = t->buckets[i];
        while (e) {
            entry *next = e->next;   /* grab it BEFORE freeing e */
            free(e->key);
            free(e->value);
            free(e);
            e = next;
        }
    }
    free(t->buckets);
    free(t);
}
```
`calloc` gives us zeroed buckets, so every chain starts as `NULL`. Notice the cleanup on failure in `kv_new`: if the second allocation fails, free the first. In `kv_free`, grab `e->next` **before** freeing `e`; reading it afterward would be a use-after-free.

#### Growing, Setting, Updating
```c
static int grow(kv *t) {
    size_t n = t->nbuckets * 2;
    entry **nb = calloc(n, sizeof *nb);
    if (!nb) return -1;
    for (size_t i = 0; i < t->nbuckets; i++) {
        entry *e = t->buckets[i];
        while (e) {
            entry *next = e->next;
            size_t j = hash(e->key) % n;
            e->next = nb[j];
            nb[j] = e;
            e = next;
        }
    }
    free(t->buckets);
    t->buckets = nb;
    t->nbuckets = n;
    return 0;
}

int kv_set(kv *t, const char *key, const char *value) {
    size_t i = hash(key) % t->nbuckets;
    for (entry *e = t->buckets[i]; e; e = e->next) {
        if (strcmp(e->key, key) == 0) {          /* update in place */
            char *v = dup_str(value);
            if (!v) return -1;
            free(e->value);
            e->value = v;
            return 0;
        }
    }
    if (t->count + 1 > t->nbuckets * 3 / 4) {    /* keep chains short */
        if (grow(t) != 0) return -1;
        i = hash(key) % t->nbuckets;
    }
    entry *e = malloc(sizeof *e);
    if (!e) return -1;
    e->key = dup_str(key);
    e->value = dup_str(value);
    if (!e->key || !e->value) {
        free(e->key); free(e->value); free(e);
        return -1;
    }
    e->next = t->buckets[i];
    t->buckets[i] = e;
    t->count++;
    return 0;
}
```

- **Updating** an existing key allocates the new value *before* freeing the old one, so a failed allocation leaves the table unchanged.
- **Growing:** when the table is more than 3/4 full (the **load factor**), `grow` doubles the bucket array and re-links every entry into its new bucket. No entry is copied; only the `next` pointers move.
- **Inserting** puts the new entry at the front of its chain: constant time.

#### Get, Delete, Count and Visit
```c
const char *kv_get(const kv *t, const char *key) {
    size_t i = hash(key) % t->nbuckets;
    for (const entry *e = t->buckets[i]; e; e = e->next)
        if (strcmp(e->key, key) == 0) return e->value;
    return NULL;
}

int kv_del(kv *t, const char *key) {
    size_t i = hash(key) % t->nbuckets;
    entry **link = &t->buckets[i];               /* pointer to the pointer we may rewrite */
    while (*link) {
        entry *e = *link;
        if (strcmp(e->key, key) == 0) {
            *link = e->next;
            free(e->key); free(e->value); free(e);
            t->count--;
            return 1;
        }
        link = &e->next;
    }
    return 0;
}

size_t kv_count(const kv *t) { return t->count; }

void kv_foreach(const kv *t, kv_visit_fn fn, void *ctx) {
    for (size_t i = 0; i < t->nbuckets; i++)
        for (const entry *e = t->buckets[i]; e; e = e->next)
            fn(e->key, e->value, ctx);
}
```
`kv_del` uses the pointer-to-pointer trick from Section 9. `link` points at *whichever pointer currently points at the entry*: first the bucket head, later some entry's `next` field. Unlinking is one line, `*link = e->next;`, with no special case for "deleting the first entry."

> **Try It Yourself (3 mins):** Before reading on, predict what happens if you swap the order in `kv_free` to `free(e); e = e->next;`. Section 29 will catch exactly this bug with a sanitizer.

---

### 26. Saving to Disk and the Command Line

**Uses:** file I/O (Section 20), `errno` (Section 19), `snprintf` (Section 11), callbacks with context (Section 21), `argc`/`argv`.

#### `store.h` and `store.c`
```c
/* src/store.h */
#ifndef STORE_H
#define STORE_H

#include "kv.h"

/* File format: one "key<TAB>value" pair per line. */
int store_load(kv *t, const char *path);  /* 0 ok (missing file = empty), -1 error */
int store_save(const kv *t, const char *path);

#endif
```
```c
/* src/store.c */
#include "store.h"

#include <errno.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int store_load(kv *t, const char *path) {
    FILE *f = fopen(path, "r");
    if (!f) return errno == ENOENT ? 0 : -1;   /* no file yet is fine */

    char line[4096];
    int rc = 0;
    while (fgets(line, sizeof line, f)) {
        line[strcspn(line, "\r\n")] = '\0';    /* chop the newline */
        char *tab = strchr(line, '\t');
        if (!tab) continue;                    /* skip malformed lines */
        *tab = '\0';
        if (kv_set(t, line, tab + 1) != 0) { rc = -1; break; }
    }
    if (ferror(f)) rc = -1;
    fclose(f);
    return rc;
}

static void write_pair(const char *key, const char *value, void *ctx) {
    FILE *f = ctx;
    if (!ferror(f)) fprintf(f, "%s\t%s\n", key, value);
}

int store_save(const kv *t, const char *path) {
    char tmp[1024];
    int n = snprintf(tmp, sizeof tmp, "%s.tmp", path);
    if (n < 0 || (size_t)n >= sizeof tmp) { errno = ENAMETOOLONG; return -1; }

    FILE *f = fopen(tmp, "w");
    if (!f) return -1;
    kv_foreach(t, write_pair, f);
    int write_err = ferror(f);                 /* catch mid-write errors too */
    if (fclose(f) != 0 || write_err) {
        int saved = errno;
        remove(tmp);
        errno = saved ? saved : EIO;
        return -1;
    }
    if (rename(tmp, path) != 0) {              /* atomic swap on POSIX */
        int saved = errno;
        remove(tmp);
        errno = saved;
        return -1;
    }
    return 0;
}
```
Highlights:

- **A missing file isn't an error.** `fopen` fails with `errno == ENOENT` the first time you run the tool, and that just means "empty store."
- **`strcspn(line, "\r\n")`** finds the newline (or the end) and chops it, handling Windows line endings too.
- **`snprintf` builds the temp path** and checks for truncation, rather than trusting `strcpy` + `strcat` with a user-supplied path.
- **Crash-safe save:** write everything to `db.tsv.tmp`, check **both** `ferror(f)` (for errors during earlier buffer flushes) and `fclose(f)` (for the final flush), then `rename` over the real file—cleaning up the temp file if anything fails. A process crash mid-save leaves the old file intact. *(To survive a sudden power cut too, production stores also call `fflush` and POSIX `fsync(fileno(f))` before closing and renaming.)*
- **`write_pair` is a callback.** `store_save` passes the `FILE *` through `kv_foreach`'s `ctx` pointer.

*(A deliberate limitation: lines longer than 4,095 bytes get split. A production version would use POSIX `getline`. Good exercise!)*

#### `main.c`
```c
/* src/main.c */
#include <stdio.h>
#include <string.h>

#include "kv.h"
#include "store.h"

static void usage(const char *prog) {
    fprintf(stderr,
            "usage: %s FILE get KEY\n"
            "       %s FILE set KEY VALUE\n"
            "       %s FILE del KEY\n"
            "       %s FILE list\n", prog, prog, prog, prog);
}

static void print_pair(const char *key, const char *value, void *ctx) {
    (void)ctx;
    printf("%s=%s\n", key, value);
}

int main(int argc, char *argv[]) {
    if (argc < 3) { usage(argv[0]); return 2; }
    const char *path = argv[1], *cmd = argv[2];

    kv *t = kv_new();
    if (!t) { fprintf(stderr, "out of memory\n"); return 1; }
    if (store_load(t, path) != 0) { perror(path); kv_free(t); return 1; }

    int rc = 0;
    if (strcmp(cmd, "get") == 0 && argc == 4) {
        const char *v = kv_get(t, argv[3]);
        if (v) puts(v); else rc = 1;
    } else if (strcmp(cmd, "set") == 0 && argc == 5) {
        if (strpbrk(argv[3], "\t\r\n") || strpbrk(argv[4], "\r\n")) {
            fprintf(stderr, "keys can't contain tabs or line breaks; values can't contain line breaks\n");
            rc = 2;
        } else if (kv_set(t, argv[3], argv[4]) != 0 || store_save(t, path) != 0) {
            perror("save"); rc = 1;
        }
    } else if (strcmp(cmd, "del") == 0 && argc == 4) {
        if (!kv_del(t, argv[3])) rc = 1;
        else if (store_save(t, path) != 0) { perror("save"); rc = 1; }
    } else if (strcmp(cmd, "list") == 0 && argc == 3) {
        kv_foreach(t, print_pair, NULL);
    } else {
        usage(argv[0]); rc = 2;
    }
    kv_free(t);
    return rc;
}
```
`argv[0]` is the program's name, `argv[1]` the file, `argv[2]` the command. Exit codes follow Unix tradition: `0` success, `1` "not found or failed," `2` "you used it wrong," so scripts can test them (`if ./kvs db.tsv get lang; then ...`). Every path, success or failure, reaches `kv_free(t)`. Keys are rejected if they contain tabs or line breaks (`\r`/`\n`), and values if they contain line breaks—otherwise a newline in a key could inject a fake record, and a `\r` would truncate the line on reload: **validate input at the boundary**.

---

### 27. The Makefile

**Uses:** `make` (Section 18), warnings (Section 4), the preprocessor's `-I` and `-M` flags (Section 16).

```make
# kvs: a tiny key-value store
CC      ?= cc
CFLAGS  ?= -std=c17 -Wall -Wextra -Wpedantic -Werror -g -O2
CPPFLAGS = -Isrc -MMD -MP
BUILD   ?= build

LIB_SRCS = src/kv.c src/store.c
LIB_OBJS = $(LIB_SRCS:src/%.c=$(BUILD)/%.o)

.PHONY: all test asan clean

all: $(BUILD)/kvs

$(BUILD)/kvs: $(LIB_OBJS) $(BUILD)/main.o
	$(CC) $(CFLAGS) $^ -o $@ $(LDFLAGS)

$(BUILD)/test_kv: $(LIB_OBJS) $(BUILD)/test_kv.o
	$(CC) $(CFLAGS) $^ -o $@ $(LDFLAGS)

$(BUILD)/%.o: src/%.c | $(BUILD)
	$(CC) $(CPPFLAGS) $(CFLAGS) -c $< -o $@

$(BUILD)/%.o: tests/%.c | $(BUILD)
	$(CC) $(CPPFLAGS) $(CFLAGS) -c $< -o $@

$(BUILD):
	mkdir -p $@

test: $(BUILD)/test_kv
	./$(BUILD)/test_kv

asan:
	$(MAKE) test all BUILD=build-asan \
	  CFLAGS="-std=c17 -Wall -Wextra -g -O1 -fno-omit-frame-pointer -fsanitize=address,undefined" \
	  LDFLAGS="-fsanitize=address,undefined"

clean:
	rm -rf build build-asan

-include $(wildcard $(BUILD)/*.d)
```

What's going on:

- **Out-of-tree builds:** objects go into `build/` (or `build-asan/`), never next to sources. `| $(BUILD)` is an **order-only prerequisite**: "make sure the folder exists, but don't rebuild everything when its timestamp changes."
- **Pattern rules:** `$(BUILD)/%.o: src/%.c` compiles any source file. `$<` is the source, `$@` the object, `$^` all prerequisites.
- **Automatic header dependencies:** `-MMD -MP` makes the compiler write a `.d` file listing every header each `.c` included, and `-include` pulls those in. Edit `kv.h` and exactly the right objects rebuild, with no hand-maintained lists.
- **`-Werror` in the normal build** keeps the codebase warning-free.
- **`make asan`** re-runs the whole build into a separate folder with AddressSanitizer and UndefinedBehaviorSanitizer turned on (Section 29).
- `CFLAGS ?=` means "use this unless the user set it," so `make CFLAGS="-O0 -g"` works.

```bash
make            # build ./build/kvs
make test       # build and run the unit tests
make asan       # tests + binary under sanitizers
make -j8        # same, in parallel
make clean
```

> **Try It Yourself (3 mins):** Run `make`, then `make` again (nothing to do). Now `touch src/store.h` and `make`: only `store.o` and `main.o` rebuild, because the `.d` files know who includes `store.h`. Delete a Tab in a recipe line to meet the famous "missing separator" error, then put it back.

---

### 28. Unit Testing in Plain C

**Uses:** macros, `#cond` and `__LINE__` (Section 16), `snprintf` (Section 11).

You don't need a framework to start testing C. A dozen lines of macro gets you surprisingly far:
```c
/* tests/test_kv.c */
#include <stdio.h>
#include <string.h>

#include "kv.h"

static int failures = 0;
#define CHECK(cond) do { \
    if (!(cond)) { fprintf(stderr, "%s:%d: CHECK failed: %s\n", __FILE__, __LINE__, #cond); failures++; } \
} while (0)

static void test_set_get(void) {
    kv *t = kv_new();
    CHECK(kv_set(t, "lang", "C") == 0);
    CHECK(strcmp(kv_get(t, "lang"), "C") == 0);
    CHECK(kv_get(t, "missing") == NULL);
    kv_free(t);
}

static void test_overwrite(void) {
    kv *t = kv_new();
    kv_set(t, "k", "one");
    kv_set(t, "k", "two");
    CHECK(strcmp(kv_get(t, "k"), "two") == 0);
    CHECK(kv_count(t) == 1);
    kv_free(t);
}

static void test_delete(void) {
    kv *t = kv_new();
    kv_set(t, "a", "1");
    CHECK(kv_del(t, "a") == 1);
    CHECK(kv_del(t, "a") == 0);
    CHECK(kv_get(t, "a") == NULL);
    kv_free(t);
}

static void test_many_keys_grow(void) {
    kv *t = kv_new();
    char key[32], val[32];
    for (int i = 0; i < 10000; i++) {
        snprintf(key, sizeof key, "key%d", i);
        snprintf(val, sizeof val, "%d", i * i);
        CHECK(kv_set(t, key, val) == 0);
    }
    CHECK(kv_count(t) == 10000);
    CHECK(strcmp(kv_get(t, "key9999"), "99980001") == 0);
    kv_free(t);
}

int main(void) {
    test_set_get();
    test_overwrite();
    test_delete();
    test_many_keys_grow();
    if (failures) { fprintf(stderr, "%d check(s) failed\n", failures); return 1; }
    puts("all tests passed");
    return 0;
}
```
```text
$ make test
./build/test_kv
all tests passed
```

- **`CHECK`** prints the file, line, and the failing expression's source text (`#cond` stringizes it), then keeps going so you see every failure in one run.
- **`do { ... } while (0)`** makes the macro safe inside `if`/`else` (Section 16).
- **Each test builds and frees its own table**, so tests don't depend on each other, and the sanitizer run checks every test for leaks too.
- **`test_many_keys_grow`** inserts 10,000 keys, which forces the table to grow many times. Boundary-pushing tests like this find the interesting bugs.
- The exit code (`0` or `1`) is what `make`, CMake's `ctest` and CI systems look at.

#### When You Outgrow This
**Unity** (tiny, embedded-friendly, pairs with CMock), **CMocka** (mocking), **Criterion** (auto-registration, parallel runs) and single-header options like **utest.h** are the popular choices. The pattern stays the same: small, independent tests of one module through its public header.

> **Try It Yourself (4 mins):** Add `test_foreach_counts`: insert three keys, call `kv_foreach` with a callback that increments a `size_t` through `ctx`, and `CHECK` the count is 3. Then break `kv_del` on purpose (remove `t->count--;`) and watch which test catches it.

---

### 29. Sanitizer-Clean: ASan, UBSan, Leak Checks and Static Analysis

**Uses:** everything. This is the "prove it" step.

The tests pass. That only proves the code works *on the paths we tested, this time*. C bugs like reading one byte past a buffer or touching freed memory often produce correct-looking output. **Sanitizers** make those bugs crash loudly, at the exact line, every time.

#### The Sanitizers
| Flag | Catches | Cost |
| :--- | :--- | :--- |
| `-fsanitize=address` (**ASan**) | Out-of-bounds reads/writes (heap, stack, globals), use-after-free, double free; leaks on Linux via LeakSanitizer | About 2x slower, more memory |
| `-fsanitize=undefined` (**UBSan**) | Signed overflow, bad shifts, misaligned pointers, NULL dereference, invalid enum/bool values | Small |
| `-fsanitize=thread` (**TSan**) | Data races between threads | Large; can't combine with ASan |

Always add `-g` (line numbers) and `-fno-omit-frame-pointer` (better stack traces).

#### Run It
```bash
make asan
./build-asan/kvs /tmp/db.tsv set lang C
./build-asan/kvs /tmp/db.tsv list
```
Clean output, no reports. Now let's prove the sanitizer is actually watching. Make the Section 25 mistake on purpose in `kv_free`:
```c
free(e);
e = e->next;     /* reading e after freeing it */
```
```text
$ make asan
==40213==ERROR: AddressSanitizer: heap-use-after-free on address 0x6030000000f0 ...
READ of size 8 at 0x6030000000f0 thread T0
    #0 in kv_free kv.c:54
    #1 in test_set_get test_kv.c:16
    ...
freed by thread T0 here:
    #0 in free
    #1 in kv_free kv.c:53
```
The report gives you three stack traces: **where the bad access happened, where the memory was freed, and where it was allocated**. That's usually all you need. Undo the change.

Here's what an overflow looks like, from a one-line `strcpy` of 10 bytes into an 8-byte `malloc`:
```text
==99380==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000958
WRITE of size 10 at 0x602000000958 thread T0
    #0 in strcpy
    #1 in main oops.c:6
0x602000000958 is located 0 bytes after 8-byte region [0x602000000950,0x602000000958)
```
And UBSan on a signed overflow:
```text
ub.c:6:9: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
```

#### Leak Checking
- **Linux:** ASan includes **LeakSanitizer**, which reports leaks automatically at exit. Or use **Valgrind**, which needs no recompile (but runs 10–50x slower):
```bash
valgrind --leak-check=full --error-exitcode=1 ./build/kvs /tmp/db.tsv list
```
Look for `All heap blocks were freed -- no leaks are possible`.

- **macOS:** LeakSanitizer isn't supported on Apple Silicon, and Valgrind doesn't run on modern macOS. Use Apple's `leaks` tool instead:
```bash
leaks --atExit -- ./build/kvs /tmp/db.tsv list
```
```text
Process 99330: 0 leaks for 0 total leaked bytes.
```

#### Static Analysis: Bugs Without Running Anything
Sanitizers only see the paths you execute. **Static analyzers** read the code and reason about *all* paths:
```bash
# Clang's built-in analyzer (ships with clang)
clang --analyze -Isrc src/*.c

# clang-tidy: hundreds of checks, including CERT C rules (Linux: apt install clang-tidy; macOS: brew install llvm)
clang-tidy src/*.c -checks='clang-analyzer-*,bugprone-*,cert-*' -- -Isrc -std=c17

# cppcheck: a separate engine that finds different bugs (apt/brew install cppcheck)
cppcheck --enable=warning,style,performance --std=c11 -Isrc src/
```
GCC has its own analyzer too: `gcc -fanalyzer`.

#### Make It a Habit
The loop: build with warnings, `make test`, `make asan`, a leak check, a static analyzer, then commit. In a team, all of this runs in CI on every push *(the Pro Enough Guide to DevSecOps covers wiring it up)*. "Sanitizer-clean" is a reasonable bar for any C you ship.

> **Try It Yourself (5 mins):** Plant three bugs, one at a time, and run `make asan` after each: (1) in `dup_str`, allocate `strlen(s)` instead of `strlen(s) + 1`; (2) delete `free(e->value);` in `kv_del`; (3) in `main.c`, replace the `get` branch's body with `puts(kv_get(t, argv[3]));` and run `./build-asan/kvs /tmp/db.tsv get nope`. Which tool catches which? (Hint for 2: the leak shows up with LeakSanitizer on Linux or `leaks` on macOS, not with plain ASan on a Mac. For 3: ASan reports a SEGV on address 0x0, a NULL dereference, with the line number.)

---

## Part 5: C in the Real World

You've built, tested and sanitized a real program. This part covers what working C engineers deal with beyond that: the dark corners of undefined behavior, talking to the operating system directly, the modern C23 language, writing code that survives hostile input, and C's job as the glue between languages and the hardware.

### 30. Undefined Behavior, With Real Examples

#### Why This Matters
The C standard sorts behavior into three buckets: **implementation-defined** (the compiler picks and documents it, like the size of `long`), **unspecified** (one of several outcomes, like argument evaluation order), and **undefined** (no requirements at all). The scary part of UB isn't "it might crash." It's that **optimizers assume UB never happens** and reason backward from that assumption. Code with UB can behave differently at `-O0` and `-O2`, on different compilers, or after an unrelated change.

#### Example 1: The Overflow Check That Vanishes
```c
#include <limits.h>
#include <stdio.h>

int will_overflow(int x) {
    return x + 1 < x;      /* "if adding 1 made it smaller, it overflowed" */
}

int main(void) {
    printf("%d\n", will_overflow(INT_MAX));
    return 0;
}
```
At `-O0` this often prints `1`. At `-O2`, GCC and Clang typically print `0`: signed overflow "can't happen," so `x + 1 < x` is always false, so the function becomes `return 0;`. Your safety check got optimized away. The correct version checks *before* doing the math: `return x == INT_MAX;` (or C23's `ckd_add`).

#### Example 2: Dereference First, Check Later
```c
int first_or_zero(int *p) {
    int v = *p;            /* if p were NULL, this is UB... */
    if (!p) return 0;      /* ...so the compiler may delete this check */
    return v;
}
```
A pattern like this was behind a well-known Linux kernel vulnerability in 2009, and the kernel now builds with `-fno-delete-null-pointer-checks` as a result.

#### The UB Hall of Fame
| Undefined behavior | Example |
| :--- | :--- |
| Signed integer overflow | `INT_MAX + 1` |
| Out-of-bounds access | `arr[10]` on a 10-element array |
| Dereferencing NULL or a dangling pointer | use-after-free, returned address of a local |
| Reading an uninitialized local | `int x; printf("%d", x);` |
| Shifting by too much or negative | `1u << 32` on 32-bit, `x << -1` |
| Modifying a string literal | `char *s = "hi"; s[0] = 'H';` |
| Unsequenced modifications | `i = i++ + 1;` |
| Breaking strict aliasing | reading a `float` through an `int *` (use `memcpy` instead) |
| Data races | two threads writing one variable without synchronization |
| Wrong `printf` format | `printf("%s", 42)` |

#### How to Defend Yourself
- **Warnings** (`-Wall -Wextra`) catch the static cases.
- **UBSan** (`-fsanitize=undefined`) catches many dynamic ones at run time. Run your tests under it.
- **Test at more than one optimization level** and with both GCC and Clang.
- For code you can't fix right away, flags like `-fwrapv` (make signed overflow wrap) and `-fno-strict-aliasing` turn some UB into defined behavior, at a small speed cost. Many big projects use them deliberately.

> **Try It Yourself (3 mins):** Compile Example 1 with `-O0` and `-O2` and compare. Then compile with `-O2 -fsanitize=undefined` and read the report. Finally, add `-fwrapv` at `-O2`: the check works again because overflow is now defined.

---

### 31. POSIX System Programming: Files, Processes, Pipes and Signals

#### Why This Matters
The C standard library is portable but limited. **POSIX** (the Portable Operating System Interface) is the standard API of Unix-like systems: Linux, macOS, the BSDs. It's how programs open files at a low level, start other programs, talk through pipes and handle signals. Your shell, `make`, web servers and databases are built from these calls. *(On Windows, use WSL to follow along. The Pro Enough Guide to Linux covers the shell side of processes and signals.)*

#### File Descriptors: `open`, `read`, `write`, `close`
Under every `FILE *` is a **file descriptor**, a small integer the kernel hands you. `0`, `1` and `2` are stdin, stdout and stderr.
```c
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>

static int write_all(int fd, const char *buf, size_t len) {
    while (len > 0) {
        ssize_t w = write(fd, buf, len);
        if (w < 0) {
            if (errno == EINTR) continue;
            return -1;
        }
        buf += w;
        len -= (size_t)w;
    }
    return 0;
}

int main(int argc, char *argv[]) {
    if (argc != 2) { fprintf(stderr, "usage: %s FILE\n", argv[0]); return 2; }
    int fd = open(argv[1], O_RDONLY);
    if (fd < 0) { perror(argv[1]); return 1; }

    char buf[4096];
    ssize_t n;
    int rc = 0;
    while ((n = read(fd, buf, sizeof buf)) > 0) {
        if (write_all(STDOUT_FILENO, buf, (size_t)n) < 0) { perror("write"); rc = 1; break; }
    }
    if (n < 0) { perror("read"); rc = 1; }
    close(fd);
    return rc;
}
```
That's a working `cat`. These are **system calls**: each one asks the kernel to do something. Both `read` and `write` may transfer fewer bytes than you asked for (especially on pipes and sockets—that's normal, not an error, which is why `write_all` loops until every byte is sent). `read` returns `0` at end of file, and `-1` with `errno` set on error. To create a file: `open(path, O_WRONLY | O_CREAT | O_TRUNC, 0644)`, with the bit flags from Section 14 and the permission bits from Unix.

#### Processes: `fork` and `exec`
Unix starts programs in two steps. **`fork()`** clones the current process; both copies continue from the same line, and the return value tells you which one you are. **`exec`** replaces the current program with a new one. The parent then **`waitpid`**s for the child to finish. Add a **pipe** (a one-way channel with a read end and a write end) and you can capture the child's output:

```mermaid
sequenceDiagram
    participant P as Parent
    participant K as Kernel
    participant C as Child
    P->>K: pipe(fds)
    P->>K: fork()
    K-->>C: copy of parent (fork returns 0)
    C->>K: dup2(write end, stdout)
    C->>K: execvp("ls")
    C-->>P: ls output through the pipe
    P->>K: waitpid(child)
    K-->>P: exit status
```
```c
#include <stdio.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int fds[2];
    if (pipe(fds) < 0) { perror("pipe"); return 1; }

    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return 1; }

    if (pid == 0) {                          /* child */
        close(fds[0]);                       /* child doesn't read */
        dup2(fds[1], STDOUT_FILENO);         /* stdout now goes into the pipe */
        close(fds[1]);
        execlp("ls", "ls", "-1", "/", (char *)NULL);
        perror("execlp");                    /* only reached if exec failed */
        _exit(127);
    }

    close(fds[1]);                           /* parent doesn't write */
    char buf[256];
    ssize_t n;
    int lines = 0;
    while ((n = read(fds[0], buf, sizeof buf)) > 0)
        for (ssize_t i = 0; i < n; i++) if (buf[i] == '\n') lines++;
    close(fds[0]);

    int status;
    waitpid(pid, &status, 0);
    if (WIFEXITED(status))
        printf("ls exited with %d and printed %d lines\n", WEXITSTATUS(status), lines);
    return 0;
}
```
That's what your shell does for `ls -1 / | wc -l`. Close the pipe ends you don't use, or the reader never sees end-of-file. And `_exit` (not `exit`) in a failed child avoids flushing the parent's copied stdio buffers twice.

#### Signals
A **signal** is an asynchronous notification: `SIGINT` when you press Ctrl+C, `SIGTERM` when asked to stop, `SIGSEGV` on a bad memory access. You can catch most of them, but a signal handler may run *between any two instructions*, so it should only set a flag:
```c
#define _POSIX_C_SOURCE 200809L   /* expose POSIX APIs when compiling with -std=c17 on Linux */
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

static volatile sig_atomic_t stop = 0;

static void on_sigint(int sig) { (void)sig; stop = 1; }

int main(void) {
    struct sigaction sa = {0};
    sa.sa_handler = on_sigint;
    sigemptyset(&sa.sa_mask);
    if (sigaction(SIGINT, &sa, NULL) < 0) { perror("sigaction"); return 1; }

    int ticks = 0;
    while (!stop) { sleep(1); printf("tick %d\n", ++ticks); }
    printf("caught Ctrl+C, cleaning up after %d ticks\n", ticks);
    return 0;
}
```
`volatile sig_atomic_t` is the one type the standard guarantees is safe to write from a handler (Section 15). Calling `printf` or `malloc` *inside* a handler is unsafe; only **async-signal-safe** functions (like `write`) are allowed. Prefer `sigaction` over the older `signal()`, whose behavior varies between systems. And notice `#define _POSIX_C_SOURCE 200809L` at the very top: on Linux (glibc), strict `-std=c17` hides POSIX extensions inside standard C headers (`sigaction` in `<signal.h>`, `getline` in `<stdio.h>`, `clock_gettime` in `<time.h>`) unless you opt in with a feature test macro before the first `#include`.

> **Try It Yourself (4 mins):** Build the `cat` clone and run it on itself (`./mycat mycat.c`). Change `"ls", "-1", "/"` in the fork example to run `"date"`. Build the signal program, run it, and press Ctrl+C after a few ticks. Then try `kill -TERM <pid>` from another terminal: it dies immediately because we didn't catch `SIGTERM`.

---

### 32. Sockets: A First Network Program

#### Why This Matters
Every web server, database and chat app talks over **sockets**, the POSIX API for network connections. Python's `socket` module, Node's `net` and Go's `net` package are all thin layers over the same C calls. Seeing them once makes the networking world much less magical. *(The Pro Enough Guide to IP Networking covers TCP, ports and addresses in depth.)*

#### The Server Recipe
`socket` (make one) → `bind` (claim an address and port) → `listen` → `accept` (wait for a client, get a new socket for it) → `read`/`write` → `close`.

Here's a tiny TCP echo server that handles one client at a time:
```c
#define _POSIX_C_SOURCE 200809L
#include <arpa/inet.h>
#include <errno.h>
#include <netinet/in.h>
#include <signal.h>
#include <stdio.h>
#include <sys/socket.h>
#include <unistd.h>

static int write_all(int fd, const char *buf, size_t len) {
    while (len > 0) {
        ssize_t w = write(fd, buf, len);
        if (w < 0) {
            if (errno == EINTR) continue;
            return -1;
        }
        buf += w;
        len -= (size_t)w;
    }
    return 0;
}

int main(void) {
    signal(SIGPIPE, SIG_IGN);   /* don't die if a client disconnects mid-write */

    int srv = socket(AF_INET, SOCK_STREAM, 0);
    if (srv < 0) { perror("socket"); return 1; }

    int yes = 1;
    setsockopt(srv, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes);  /* allow quick restarts */

    struct sockaddr_in addr = {0};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(5555);                     /* host-to-network byte order */
    inet_pton(AF_INET, "127.0.0.1", &addr.sin_addr); /* loopback only: safe for testing */

    if (bind(srv, (struct sockaddr *)&addr, sizeof addr) < 0) { perror("bind"); return 1; }
    if (listen(srv, 8) < 0) { perror("listen"); return 1; }
    puts("echo server on 127.0.0.1:5555");

    for (;;) {
        int client = accept(srv, NULL, NULL);
        if (client < 0) { perror("accept"); continue; }
        char buf[1024];
        ssize_t n;
        while ((n = read(client, buf, sizeof buf)) > 0) {
            if (write_all(client, buf, (size_t)n) < 0) break;  /* client gone or error */
        }
        close(client);
    }
}
```
Test it from another terminal with `nc 127.0.0.1 5555`, type a line, and watch it come back.

Things to notice:

- **Ignoring `SIGPIPE`** is mandatory in POSIX network servers: without it, writing to a socket after a client abruptly disconnects kills the entire server process. With `SIG_IGN`, `write` returns `-1` (`EPIPE`) so the server just closes that client and keeps running.
- **`write_all` handles partial writes** on TCP sockets, which can legally send fewer bytes than you asked for when kernel buffers fill up.
- **`htons`/`htonl`** convert numbers to network byte order (big-endian, Section 20), and **`inet_pton`** parses an IP address string straight into network byte order.
- **Binding to `127.0.0.1`** (loopback) means only this machine can connect. `INADDR_ANY` would expose it to your network; don't do that with toy code.
- For clients, and for code that supports both IPv4 and IPv6, use **`getaddrinfo()`** to turn a hostname like `example.com` into addresses instead of filling in structs by hand.
- Real servers handle many clients with threads or event loops built on `poll`, `epoll` (Linux) or `kqueue` (macOS/BSD).

> **Try It Yourself (5 mins):** Run the echo server, connect with `nc`, and type a few lines. Open a *second* `nc` while the first is connected: it waits, because the server is busy with client one. That's the problem event loops solve. Stop the server with Ctrl+C.

---

### 33. C23 Highlights

#### Why This Matters
C23 is the biggest modernization of C in a generation, and much of it simply makes C less awkward and a little safer. GCC 15 and later use C23 (as `gnu23`) by default; recent Clang supports most of it with `-std=c23`. You'll start seeing these features in new code.

```c
#include <stdckdint.h>
#include <stdio.h>

constexpr int MAX_USERS = 10;                    /* a true compile-time constant */

[[nodiscard]] static int twice(int x) { return 2 * x; }

const unsigned char logo[] = {
#embed "logo.bin"                                /* bake a file's bytes into the program */
};

int main(void) {
    int *p = nullptr;                            /* a real null pointer constant */
    bool ready = true;                           /* bool, true, false are keywords now */
    typeof(MAX_USERS) limit = twice(MAX_USERS);  /* typeof is standard */
    auto count = 0b1010'1010;                    /* binary literal, digit separator, type inference */

    int sum;
    if (ckd_add(&sum, 2147483647, 1))            /* checked arithmetic: true on overflow */
        puts("overflow caught");

    printf("%d %d %d %zu %d\n", ready, limit, p == nullptr, sizeof logo, count);
    return 0;
}
```
```bash
printf 'hi\n' > logo.bin
cc -std=c23 -Wall -Wextra c23demo.c -o c23demo && ./c23demo
```

| Feature | What it gives you |
| :--- | :--- |
| `nullptr` | A null pointer constant with its own type, so it can't be confused with the integer `0` |
| `bool`, `true`, `false` | Built-in keywords; no more `#include <stdbool.h>` |
| `typeof` / `typeof_unqual` | The type of an expression, standardized from a long-time GCC extension |
| `constexpr` | Named constants that really are compile-time constants (objects only, not functions) |
| `#embed` | Include a binary file's bytes directly: icons, shaders, certificates, test data |
| `[[nodiscard]]`, `[[maybe_unused]]`, `[[deprecated]]`, `[[fallthrough]]` | Standard attributes in place of compiler-specific `__attribute__` |
| `<stdckdint.h>` | `ckd_add`, `ckd_sub`, `ckd_mul`: overflow-checked integer math |
| `auto` | Type inference for variables (like C++'s `auto`, but simpler) |
| `0b1010` and `1'000'000` | Binary literals and digit separators |
| Enums with fixed underlying types | `enum flags : uint8_t { ... };` |
| `strdup`, `strndup`, `memccpy` | Long-standing POSIX functions now in standard C |
| Removed: K&R function definitions | `int f(a, b) int a; int b; { ... }` is gone, and `f()` now means "no arguments" |

Library support lags the compiler in places (the new `<stdbit.h>` wasn't in the macOS SDK on this guide's test machine). For older toolchains, stick with `-std=c17`.

> **Try It Yourself (3 mins):** Build the demo above with `-std=c23`, then with `-std=c17` and read which lines fail. Change `ckd_add`'s second argument to `1` and confirm "overflow caught" disappears.

---

### 34. Writing Secure C

#### Why This Matters
Memory-safety bugs (overflows, use-after-free) have been the root cause of a large share of serious security vulnerabilities for decades, which is why governments and big vendors now push for memory-safe languages in new code. C isn't going away, so the job is to write C that fails safely. Most of it is discipline you already have from this guide.

#### The Rules That Matter Most
1. **Treat every external input as hostile:** files, network data, `argv`, environment variables. Validate length, range and format at the boundary (like `kvs` rejecting tabs).
2. **Always know the size of every buffer**, and pass it with the pointer. Use `snprintf`, `fgets`, `memcpy` with a checked length. Never `gets`, and `strcpy`/`sprintf` only when you've proven it fits.
3. **Check integer math before it feeds a size:**
```c
#include <stdckdint.h>
#include <stdlib.h>

void *alloc_records(size_t count, size_t rec_size) {
    size_t total;
    if (ckd_mul(&total, count, rec_size)) return NULL;   /* would overflow: refuse */
    return malloc(total);
}
```

4. **Check every return value** from `malloc`, `fopen`, `read`, `write`, `snprintf`.
5. **Initialize everything**, and `free` exactly once with clear ownership.
6. **Never pass user data as a format string.** `printf(user_input)` lets an attacker read (and with `%n`, write) memory. Always `printf("%s", user_input)`.

#### Hardening Flags
These make bugs harder to exploit. They don't fix bugs:
```bash
# Linux (add -pie only at link time; -U avoids redefinition warnings on distros that predefine it)
cc -O2 -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=3 -fstack-protector-strong -fPIE -pie \
   -Wformat=2 -Werror=format-security ...

# macOS (PIE is already on by default, and clang warns on -pie; Apple SDK supports up to level 2)
cc -O2 -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=2 -fstack-protector-strong \
   -Wformat=2 -Werror=format-security ...
```

- **`_FORTIFY_SOURCE`** swaps in checked versions of `memcpy`, `strcpy` and friends when buffer sizes can be determined (needs `-O1` or higher; `-U_FORTIFY_SOURCE` first avoids redefinition warnings on Linux distros that already set it by default, and level 3 requires glibc 2.34+).
- **`-fstack-protector-strong`** puts a "canary" value before the return address and aborts if it gets overwritten.
- **PIE** (position-independent executables) lets ASLR randomize where your code lives (`-fPIE` when compiling, `-pie` when linking on Linux; on by default on macOS).
- The OpenSSF publishes a maintained "Compiler Options Hardening Guide for C and C++" worth bookmarking.

#### CERT C
The **SEI CERT C Coding Standard** (from Carnegie Mellon's Software Engineering Institute) is a free catalog of rules like "INT30-C: Ensure that unsigned integer operations do not wrap" and "STR31-C: Guarantee that storage for strings has sufficient space," each with bad and fixed examples. `clang-tidy`'s `cert-*` checks enforce some of them. **MISRA C** is the stricter equivalent used in automotive and other safety-critical work.

#### `-fbounds-safety`: Bounds Checking for C
Apple has developed **`-fbounds-safety`**, a Clang extension that lets you annotate pointers with their bounds so the compiler inserts checks automatically and traps on an out-of-bounds access:
```c
#include <ptrcheck.h>

/* "buf points to len ints" -- every access through buf is bounds-checked */
int sum(int *__counted_by(len) buf, size_t len);
```
It ships in Apple's Clang today (it compiled fine on this guide's macOS test machine), and the work to upstream it into mainline LLVM was still in progress when this was written, so check your toolchain's documentation. It's a glimpse of where C safety is heading: incremental adoption, file by file, without rewriting in another language.

> **Try It Yourself (3 mins):** Write `printf(argv[1]);` in a tiny program and compile with `-Wformat=2`: read the warning. Run it with `./a.out "%p %p %p"` to see it leak stack values. Then fix it to `printf("%s\n", argv[1]);`.

---

### 35. C and Other Languages: FFI from Python and Rust

#### Why This Matters
C's ABI is the universal adapter (Section 1). A **foreign function interface (FFI)** lets another language call C functions directly. This is how NumPy, SQLite bindings, OpenSSL wrappers and most game engines' scripting layers work, and it's a great way to speed up a hot loop or reuse a battle-tested C library.

#### Step 1: Build `kv` as a Shared Library
```bash
cc -std=c17 -O2 -shared -fPIC src/kv.c src/store.c -o libkv.so      # Linux
cc -std=c17 -O2 -shared -fPIC src/kv.c src/store.c -o libkv.dylib   # macOS
```
`-shared` makes a shared library instead of an executable; `-fPIC` makes position-independent code so it can be loaded at any address.

#### Python with `ctypes` (No Compiler Needed on the Python Side)
```python
import ctypes, sys

lib = ctypes.CDLL(sys.argv[1])           # path to libkv.so or libkv.dylib

lib.kv_new.restype = ctypes.c_void_p     # declare signatures, or pointers get truncated
lib.kv_free.argtypes = [ctypes.c_void_p]
lib.kv_set.argtypes = [ctypes.c_void_p, ctypes.c_char_p, ctypes.c_char_p]
lib.kv_get.argtypes = [ctypes.c_void_p, ctypes.c_char_p]
lib.kv_get.restype = ctypes.c_char_p
lib.kv_count.argtypes = [ctypes.c_void_p]
lib.kv_count.restype = ctypes.c_size_t

t = lib.kv_new()
lib.kv_set(t, b"lang", b"C")
lib.kv_set(t, b"caller", b"Python")
print(lib.kv_get(t, b"lang").decode(), lib.kv_count(t))   # C 2
lib.kv_free(t)                           # Python's GC knows nothing about C memory
```
```bash
python3 use_kv.py ./libkv.dylib
```
Declaring `restype` and `argtypes` matters: without them `ctypes` assumes `int`, and a 64-bit pointer gets chopped to 32 bits. For bigger bindings, **cffi** can parse your header for you, and **Cython**, **pybind11** (C++) or the raw CPython C API build real extension modules.

#### Rust
Rust declares the C functions in an `extern "C"` block, and every call is `unsafe` because Rust can't verify C's promises:
```rust
use std::ffi::{c_char, c_void, CStr, CString};

unsafe extern "C" {
    fn kv_new() -> *mut c_void;
    fn kv_free(t: *mut c_void);
    fn kv_set(t: *mut c_void, key: *const c_char, value: *const c_char) -> i32;
    fn kv_get(t: *const c_void, key: *const c_char) -> *const c_char;
}

fn main() {
    let key = CString::new("lang").unwrap();
    let val = CString::new("C").unwrap();
    unsafe {
        let t = kv_new();
        kv_set(t, key.as_ptr(), val.as_ptr());
        let got = CStr::from_ptr(kv_get(t, key.as_ptr()));
        println!("{}", got.to_str().unwrap());
        kv_free(t);
    }
}
```
Link it with a `build.rs` that tells Cargo where `libkv` is (or use the `cc` crate to compile the C files as part of the Rust build). **bindgen** generates these declarations from a header automatically, and **cbindgen** goes the other way, generating a C header for Rust code. A good Rust wrapper would put `kv_new`/`kv_free` inside a struct with a `Drop` impl so the free can't be forgotten. *(The Pro Enough Guide to Rust covers `unsafe` and FFI properly.)*

#### The Rules at the Boundary
- **Only C types cross:** integers, floats, pointers, plain structs. No Python objects, Rust `String`s or C++ classes.
- **Decide who frees what**, and free memory with the same library that allocated it.
- **Strings:** C wants NUL-terminated bytes; most languages have length-prefixed, often UTF-8, strings. Convert explicitly (`b"..."`, `CString`).

> **Try It Yourself (4 mins):** Build `libkv` and run the Python script. Then delete the `lib.kv_new.restype` line and run it again. On a 64-bit machine you'll likely get a crash or garbage: the pointer was truncated to an `int`.

---

### 36. Embedded C: Registers, `volatile` and Life Without a Heap

#### Why This Matters
Most of the world's CPUs aren't in laptops or servers. They're microcontrollers (MCUs) in cars, appliances, sensors and toys, often with kilobytes of RAM and no operating system. C is still the default language there, and the rules shift: no `printf` to a terminal, often no `malloc`, and hardware you control by writing to specific addresses.

#### Memory-Mapped Registers
On an MCU, hardware peripherals (GPIO pins, timers, UARTs) appear at fixed memory addresses. Writing to an address *does* something physical. The datasheet tells you the addresses and bit meanings:
```c
#include <stdint.h>

/* Illustrative addresses; the real ones come from your chip's reference manual */
#define GPIOA_BASE  0x40020000u
#define GPIOA_MODER (*(volatile uint32_t *)(GPIOA_BASE + 0x00))
#define GPIOA_ODR   (*(volatile uint32_t *)(GPIOA_BASE + 0x14))

void led_init(void) {
    GPIOA_MODER &= ~(3u << (5 * 2));   /* clear the 2 mode bits for pin 5 */
    GPIOA_MODER |=  (1u << (5 * 2));   /* set pin 5 to output */
}

void led_toggle(void) {
    GPIOA_ODR ^= (1u << 5);            /* flip pin 5 */
}
```
Everything from Part 2 comes together here: fixed-width types (Section 5), bit manipulation (Section 14), pointers to specific addresses (Section 9), and **`volatile`** (Section 15), without which the compiler could merge, reorder or delete these "pointless" writes. In practice, vendors ship headers (often CMSIS for ARM Cortex-M chips) that define all of this as structs, so you write `GPIOA->ODR ^= 1u << 5;`.

#### Why Embedded Code Often Avoids the Heap
- **Fragmentation:** after millions of `malloc`/`free` calls, a small heap can have enough free bytes but no single block big enough. On a device that must run for years, that's a time bomb.
- **Determinism:** `malloc`'s timing varies. Real-time code needs bounded, predictable timing.
- **Certification:** safety standards like MISRA C restrict or forbid dynamic allocation.

The alternative: **allocate everything statically** at compile time (global or `static` arrays sized for the worst case), or use fixed-size **memory pools** where every block is the same size. The linker then tells you at build time whether everything fits.

#### Other Embedded Realities
- **Interrupts:** hardware events call an **ISR** (interrupt service routine). Like signal handlers (Section 31), keep them tiny, and share data with the main loop through `volatile` variables. Disable interrupts briefly (or use `<stdatomic.h>` / hardware atomic registers) around **both** multi-byte updates and any read-modify-write (`count++`, `flags |= BIT`, `ODR ^= mask`), since even a single-word read-modify-write takes multiple instructions and can race with an ISR.
- **Cross-compiling:** you build on your laptop for a different CPU, with a toolchain like `arm-none-eabi-gcc`, and flash the result onto the board.
- **No OS (bare metal)** or a small **RTOS** (real-time operating system) such as FreeRTOS or Zephyr.
> **Try It Yourself (5 mins):** No board? Practice the register idiom on a plain variable: make `static volatile uint32_t fake_reg;`, write `set_pin(int n)`, `clear_pin(int n)` and `read_pin(int n)` with masks and shifts, and test them with `printf("0x%08x\n", fake_reg)`.

---

## Part 6: When Things Go Wrong

### 37. The "Something Broke, Now What?" Playbook

When a C program misbehaves, resist the urge to sprinkle random `printf`s and change things until it works. Match the symptom, then follow the steps.

```mermaid
flowchart TD
    A["Something broke"] --> B{"Did it build?"}
    B -->|"no: compiler error"| C["Fix the FIRST error, rebuild"]
    B -->|"no: linker error"| D["Missing .c, library or definition"]
    B -->|yes| E{"Crash?"}
    E -->|yes| F["Rebuild with -g -fsanitize=address,undefined"]
    E -->|"no: wrong output"| G["Warnings, UBSan, then debugger"]
    F --> H["Read the top frame of the report"]
```

#### Symptom: Segmentation Fault
The program touched memory it doesn't own.

1. **Rebuild with sanitizers:** `cc -g -O0 -fsanitize=address,undefined ...` and run again. Nine times out of ten the report names the line and the kind of bug.
2. **Or run it in the debugger** (`lldb ./prog` or `gdb ./prog`, then `run`, then `bt`). Look at the top frame *that's your code*.
3. **Check the usual suspects:** a NULL pointer (unchecked `malloc`/`fopen`/`strchr`), an index off by one, a missing `'\0'`, a pointer to a local that went out of scope, or a freed pointer used again.
4. **Address near zero** (`0x0`, `0x8`, `0x10`) means NULL or a field of a NULL struct pointer. A random-looking address means a garbage or dangling pointer.

#### Symptom: "Undefined Reference" / "Undefined Symbols" (Linker Errors)
The compiler was happy, but the linker can't find a definition.

1. **Is the `.c` file in the build?** `cc main.c -o prog` doesn't include `kv.c`. Check the Makefile or `CMakeLists.txt`.
2. **Is the library linked, and in the right order?** Math on Linux needs `-lm`; threads may need `-pthread`. Put `-l` flags *after* the files that use them.
3. **Does the spelling and signature match?** A typo in the header or definition, or a function marked `static` in its `.c` file (private), produces this error.
4. **Mixing C and C++?** C++ mangles names; C headers used from C++ need `extern "C"`.
5. **"Duplicate symbol" instead?** You defined a variable or function in a header included by two files (Section 17).

#### Symptom: Garbage Output
Numbers that make no sense, random characters, or results that change between runs.

1. **Compile with `-Wall -Wextra`** and fix every warning. Wrong `printf` specifiers and uninitialized variables are the top causes.
2. **Missing terminator:** a string built byte by byte without a final `'\0'` prints garbage until it happens to hit a zero.
3. **Integer surprises:** signed/unsigned mixing, integer division (`1 / 2` is `0`; write `1.0 / 2`), or a truncating assignment (Section 6).
4. **Run under UBSan** and, on Linux with Clang, MSan for uninitialized reads.

#### Symptom: Memory Keeps Growing (Leaks)
1. Run `valgrind --leak-check=full ./prog` (Linux) or `leaks --atExit -- ./prog` (macOS), or build with ASan on Linux for LeakSanitizer.
2. The report shows where each leaked block was **allocated**. Follow that pointer's life: which path forgets to free it? Early `return`s and error paths are the usual culprits.
3. Fix it structurally: one cleanup path per function (the `goto` pattern from Section 7) and paired `_new`/`_free` functions.

#### Symptom: Works in Debug, Breaks in Release (or Vice Versa)
Almost always **undefined behavior** that `-O0` happened to tolerate (Section 30), or a timing-dependent race.

1. Build release flags *plus* sanitizers: `-O2 -g -fsanitize=address,undefined`.
2. Look for uninitialized variables (`-O0` often leaves zeros on the stack by luck), signed overflow checks, strict-aliasing casts and missing `volatile` on shared hardware/signal flags.
3. Code inside `assert()` disappears with `-DNDEBUG`. Never put work with side effects inside an `assert`.
4. For multithreaded code, run `-fsanitize=thread`.
5. Try the other compiler. If GCC and Clang disagree, you're almost certainly relying on UB.

#### The General Loop
1. **Read the first error**, all of it. Later errors are often fallout from the first.
2. **Reproduce it reliably** with the smallest input you can.
3. **Turn on the tools:** warnings, sanitizers, debugger, in that order.
4. **Change one thing at a time**, and write a test that fails before your fix and passes after.

> [!CAUTION]
> **Never "fix" a crash by making a buffer bigger or adding a random `+ 1` until it stops.** That hides the bug instead of fixing it, and hidden memory bugs are exactly what attackers look for. Find out *why* it overflowed.

---

## Appendix A: The "Pro Enough" C Cheat Sheet

Grouped by job. Section numbers point to the full story.

### Building
| Task | Command | Notes |
| :--- | :--- | :--- |
| Compile and link | `cc -std=c17 -Wall -Wextra -g main.c -o prog` | Add `-Werror` in your own projects (4) |
| Stop after a stage | `-E` / `-S` / `-c` | Preprocess / assembly / object file (3) |
| Multi-file build | `cc -c a.c && cc -c b.c && cc a.o b.o -o prog` | Or `make` (17, 18) |
| Release build | `-O2 -DNDEBUG` | Turns off `assert` (16) |
| Shared library | `cc -shared -fPIC x.c -o libx.so` | `.dylib` on macOS (35) |
| Link a library | `-lm`, `-pthread`, `-Lpath -lfoo` | Put after your files (37) |
| See symbols | `nm file.o` | `U` = needed, `T` = defined (3) |

### Checking and Debugging
| Task | Command | Notes |
| :--- | :--- | :--- |
| Memory errors | `-g -fsanitize=address` | Overflows, use-after-free (29) |
| Undefined behavior | `-fsanitize=undefined` | Overflow, bad shifts (29, 30) |
| Data races | `-fsanitize=thread` | Not with ASan |
| Leaks | `valgrind --leak-check=full ./prog` / `leaks --atExit -- ./prog` | Linux / macOS (29) |
| Static analysis | `clang --analyze`, `clang-tidy`, `cppcheck`, `gcc -fanalyzer` | (29) |
| Debugger | `lldb -- ./prog args` / `gdb --args ./prog args` | `run`, `bt`, `p x`, `n`, `s` (22) |

### Syntax Quick Reference
| Want | Write | Notes |
| :--- | :--- | :--- |
| Address / value at | `&x` / `*p` | (9) |
| Struct field via pointer | `p->field` | Same as `(*p).field` (13) |
| Element count | `sizeof a / sizeof a[0]` | Real arrays only, not parameters (10) |
| Set / clear / toggle / test bit | `x \|= m`, `x &= ~m`, `x ^= m`, `x & m` | Use unsigned (14) |
| Function pointer type | `typedef int (*cmp_fn)(const void *, const void *);` | (21) |
| Include guard | `#ifndef X_H` / `#define X_H` / `#endif` | (16) |
| Private to file | `static` | (17) |
| Overflow-checked add | `ckd_add(&r, a, b)` | C23, `<stdckdint.h>` (33) |

### Safe Replacements
| Instead of | Use | Why |
| :--- | :--- | :--- |
| `gets(buf)` | `fgets(buf, sizeof buf, stdin)` | `gets` can't know the size (11) |
| `strcpy` / `sprintf` | `snprintf(dst, sizeof dst, "%s", src)` | Always terminates, reports truncation |
| `strncpy` | `snprintf` or `strlcpy` | `strncpy` may not terminate |
| `atoi` | `strtol` with `end` and `errno` checks | Detects junk and overflow (19) |
| `p = realloc(p, n)` | `tmp = realloc(p, n); if (tmp) p = tmp;` | Don't leak on failure (12) |
| `malloc(n * size)` | `calloc(n, size)` or `ckd_mul` first | Overflow check (6, 34) |
| `printf(user)` | `printf("%s", user)` | Format-string attack (34) |
| `while (!feof(f))` | `while (fgets(...))` | Avoids the double last line (20) |

---

## Appendix B: The "Pro Enough" Glossary

Every term, acronym and tool mentioned in this guide, in plain English.

### A
- **ABI (Application Binary Interface):** The binary-level rules (calling conventions, data layout) that let separately compiled code work together. C's ABI is the common one.
- **Address:** The number identifying a byte's location in memory.
- **Alignment:** Placing data at addresses that are multiples of its size, which CPUs prefer.
- **ANSI C / C89 / C90:** The first standardized C, from ANSI (1989) and ISO (1990).
- **ASan (AddressSanitizer):** A compiler feature that detects out-of-bounds access, use-after-free and double free at run time.
- **ASLR (Address Space Layout Randomization):** An OS defense that loads programs at random addresses.
- **Assembler / assembly:** Human-readable CPU instructions, and the tool that turns them into machine code.
- **`assert`:** A macro that aborts if a condition is false; removed by `-DNDEBUG`.
- **Async-signal-safe:** Functions safe to call inside a signal handler, like `write`.

### B
- **B / BCPL:** C's predecessor languages, from Ken Thompson (B) and Martin Richards (BCPL).
- **Backtrace:** The list of active function calls at a moment; the debugger's `bt`.
- **Bell Labs:** AT&T's research lab where Unix and C were created.
- **Bit field:** A struct member a specific number of bits wide.
- **Bitwise operator:** `& | ^ ~ << >>`, operating on individual bits.
- **Buffer overflow:** Writing past the end of a buffer, corrupting nearby memory.
- **Build system:** A tool (make, CMake, Meson) that rebuilds only what changed.

### C
- **C11 / C17 / C23 / C2y:** Later C standards; C2y is the working name for the next one.
- **`calloc`:** Allocates zeroed memory for `n` items, checking the multiplication.
- **Callback:** A function passed as a pointer for another function to call.
- **CERT C:** SEI's secure coding rules for C.
- **cffi / ctypes:** Python libraries for calling C code.
- **Clang:** The C front end of the LLVM project; macOS's default compiler.
- **clang-tidy / clangd:** LLVM's linter and static analyzer, and its language server.
- **CMake:** A cross-platform build-system generator.
- **CMSIS:** ARM's standard headers for Cortex-M microcontrollers.
- **`const`:** A promise not to modify a value through this name.
- **`constexpr`:** C23 keyword for true compile-time constants.
- **Core dump:** A saved memory snapshot of a crashed process.
- **cppcheck:** An open-source static analyzer for C and C++.
- **Cross-compiling:** Building on one machine for a different CPU or OS.

### D
- **Dangling pointer:** A pointer to memory that has been freed or gone out of scope.
- **Declaration / definition:** A declaration says something exists; a definition creates it.
- **Decay:** An array name converting to a pointer to its first element.
- **Dereference:** Following a pointer with `*` to reach the value.
- **Designated initializer:** `{ .x = 1 }` style initialization by field name.
- **Double free:** Freeing the same block twice.

### E
- **Endianness:** Byte order of multi-byte numbers; little-endian (x86, ARM) or big-endian (network order).
- **`enum`:** A set of named integer constants.
- **`errno`:** Global error code set by failing library and system calls.
- **`#embed`:** C23 directive that includes a file's bytes as data.
- **`exec`:** POSIX calls that replace the current program with another.
- **Exit status:** The integer a program returns; `0` means success.
- **`extern`:** Declares something defined in another file.

### F
- **FFI (Foreign Function Interface):** Calling functions written in another language.
- **File descriptor:** A small integer naming an open file or socket in POSIX.
- **FNV-1a:** A simple, fast non-cryptographic hash function.
- **`fork`:** POSIX call that clones the current process.
- **`_FORTIFY_SOURCE`:** A macro enabling checked versions of risky library functions.
- **Function pointer:** A variable holding a function's address.

### G
- **GCC (GNU Compiler Collection):** The GNU project's compiler; Linux's default.
- **GDB (GNU Debugger) / LLDB:** Command-line debuggers from GNU and LLVM.
- **`goto` cleanup:** Jumping to shared cleanup code at the end of a function.

### H
- **Hash table:** A structure mapping keys to buckets via a hash function for fast lookup.
- **Header file:** A `.h` file of declarations shared between source files.
- **Heap:** Memory you manage with `malloc`/`free`.

### I
- **Implementation-defined behavior:** Behavior each compiler chooses and documents.
- **Include guard:** `#ifndef`/`#define`/`#endif` preventing double inclusion.
- **Integer promotion:** Small integer types converted to `int` before arithmetic.
- **ISR (Interrupt Service Routine):** Code that runs when hardware raises an interrupt.

### K
- **K&R:** Kernighan and Ritchie's book *The C Programming Language*, and the pre-standard C it described.

### L
- **libc:** The C standard library implementation (glibc, musl, Apple's libSystem).
- **Linkage (internal / external):** Whether a name is visible only in its file (`static`) or program-wide.
- **Linker:** Combines object files and libraries into an executable.
- **LLVM:** A compiler infrastructure project; Clang is its C front end.
- **Load factor:** Entries divided by buckets in a hash table.
- **LSan (LeakSanitizer):** ASan's leak detector (Linux).

### M
- **Macro:** A preprocessor text substitution defined with `#define`.
- **make / Makefile:** The classic build tool and its rules file.
- **`malloc` / `free`:** Allocate and release heap memory.
- **MCU (Microcontroller Unit):** A small computer on one chip.
- **Memory leak:** Allocated memory that's never freed.
- **Memory-mapped register:** A hardware control at a fixed memory address.
- **Meson / Ninja:** A modern build system and the fast build runner it uses.
- **MISRA C:** Strict C coding rules for safety-critical systems.
- **MSan (MemorySanitizer):** Detects reads of uninitialized memory (Clang, Linux).
- **MSVC (Microsoft Visual C++):** Microsoft's C and C++ compiler, `cl.exe`.
- **MSYS2:** A Windows environment for installing GCC/Clang toolchains.

### N
- **NULL / `nullptr`:** The null pointer; `nullptr` is C23's typed version.
- **Null terminator:** The `'\0'` byte ending a C string.

### O
- **Object file (`.o`):** Compiled machine code not yet linked.
- **Opaque type:** A struct declared but not defined in a header, hiding its fields.
- **Optimization level:** `-O0` to `-O3`/`-Os`, trading build time and debuggability for speed or size.
- **Ownership:** The convention for which code is responsible for freeing memory.

### P
- **Padding:** Unused bytes the compiler adds inside structs for alignment.
- **PIC / PIE:** Position-independent code / executables, loadable at any address.
- **Pipe:** A one-way channel between processes.
- **Pointer:** A variable holding an address.
- **Pointer arithmetic:** Adding to a pointer moves by whole elements.
- **POSIX (Portable Operating System Interface):** The standard Unix API.
- **Preprocessor:** The `#` stage that includes files and expands macros.

### Q
- **`qsort`:** Standard library sort that takes a comparison callback.

### R
- **`realloc`:** Resize a heap block, possibly moving it.
- **RTOS (Real-Time Operating System):** A small OS with predictable timing, like FreeRTOS or Zephyr.

### S
- **Sanitizer:** Compiler instrumentation that detects bugs at run time.
- **Segmentation fault (segfault):** Crash from accessing memory the process doesn't own.
- **Signal / `sigaction`:** An asynchronous process notification, and the call to handle it.
- **`sig_atomic_t`:** Integer type safe to write from a signal handler.
- **`size_t`:** Unsigned type for sizes and counts.
- **`snprintf`:** Bounded formatted output into a buffer.
- **Socket:** An endpoint for network communication.
- **Stack / stack frame:** Automatic memory for function calls; one frame per active call.
- **Stack protector (canary):** A guard value that detects stack overwrites.
- **Static analysis:** Finding bugs by examining code without running it.
- **`static`:** File-private at file scope; persistent local inside a function.
- **`<stdint.h>`:** Header with fixed-width types like `uint32_t`.
- **Strict aliasing:** The rule that objects should be accessed only through compatible pointer types.
- **String literal:** Text in quotes; stored in read-only memory.
- **Struct:** A type grouping named fields.
- **System call:** A request from a program to the OS kernel.

### T
- **Tagged union:** A union plus an enum recording which member is valid.
- **Translation unit:** One `.c` file plus everything it includes.
- **TSan (ThreadSanitizer):** Detects data races.
- **`typedef`:** Creates a new name for a type.
- **`typeof`:** The type of an expression (standard in C23).

### U
- **UB (Undefined Behavior):** Code the standard places no requirements on.
- **UBSan (UndefinedBehaviorSanitizer):** Detects many kinds of UB at run time.
- **Union:** A type whose members share the same memory.
- **Unity / CMocka / Criterion:** C unit-testing frameworks.
- **Use-after-free:** Accessing memory after it was freed.

### V
- **Valgrind:** A tool that runs programs on a virtual CPU to find memory errors and leaks.
- **`void *`:** A generic pointer with no element type.
- **`volatile`:** Tells the compiler a value may change outside the program's view.

### W
- **Warning flags:** `-Wall`, `-Wextra`, `-Wpedantic`, `-Werror`.
- **WSL (Windows Subsystem for Linux):** Runs Linux on Windows.

### X
- **Xcode Command Line Tools:** Apple's package with clang, lldb, make and git.

---

## Appendix C: Where to Learn More

### Books
- ***The C Programming Language*, 2nd ed. (Kernighan & Ritchie, Prentice Hall):** The classic: short, elegant, still worth reading (pre-C99, so skim the dated parts).
- ***Effective C*, 2nd ed. (Robert C. Seacord, No Starch Press):** Modern, security-minded C by a CERT C author. The best "next book" after this guide.
- ***Modern C* (Jens Gustedt, Manning):** A deep, current take on C by a standards committee member.
- ***C Programming: A Modern Approach* (K. N. King, W. W. Norton):** The most thorough textbook; great for self-study.
- ***The Linux Programming Interface* (Michael Kerrisk, No Starch Press):** The definitive guide to POSIX and Linux system calls.
- ***Advanced Programming in the UNIX Environment* (Stevens & Rago):** The classic Unix system programming reference.
### Official Docs and References
- **cppreference.com (C section):** The best quick reference for the standard library and language, by version.
- **The GCC and Clang manuals:** Every flag, warning and sanitizer option.
- **`man` pages:** `man 3 printf` for library functions, `man 2 open` for system calls.
- **SEI CERT C Coding Standard (wiki.sei.cmu.edu):** Free secure-coding rules with examples.
- **OpenSSF Compiler Options Hardening Guide:** Maintained recommendations for hardening flags.

### Sites, Videos and Communities
- **Beej's Guides (beej.us):** Free, friendly guides to C, network programming and IPC.
- **Compiler Explorer (godbolt.org):** See the assembly any compiler produces for your code, live.
- **Jacob Sorber (YouTube):** Clear, practical C and systems programming videos.
- **CS50 (Harvard, free online):** Its first weeks are a gentle, well-produced C introduction.
- **r/C_Programming:** An active, helpful community.

### Practice
- **Exercism (C track):** Small exercises with mentor feedback.
- **Advent of Code:** Yearly puzzles; doing them in C is great practice.
- **Build your own X:** A shell, a `malloc`, an HTTP server, a tiny interpreter (*Crafting Interpreters* by Robert Nystrom builds one in C, free online).
- **Raspberry Pi Pico C SDK:** Cheap, documented entry to embedded C.
