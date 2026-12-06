+++
date = '2026-12-06T15:00:00+01:00'
draft = false
title = 'When a C array walks off the stack: Exploring memory safety and undefined behavior'

translationKey = 'exploring-c-string-memory-safety'
+++

C makes it remarkably easy to work directly with memory. That's one of its strengths, but also one of its greatest hazards. I wanted to understand what actually happens when a C program reads beyond the end of an array. Not just what the language standard says should happen, but what happens at the machine level.

This experiment started with a tiny array, a loop, and a missing null terminator. It eventually led me to stack canaries, little-endian integers, compiler-generated assembly, and a surprising interaction between two local variables.

Let's investigate.

## Test environment

- Architecture: x86-64
- Compiler: gcc 16.2.1 20260810
- OS: GNU/Linux
- Byte order: little-endian
- Build flags: `-O0`, with and without `-fno-stackprotector`

## An array that isn't a string

Consider this program:

```c
#include <stdio.h>

int main(void) {
    char test[] = {'a', 'b', 'c', 'd'};

    for (int i = 0; test[i] != '\0'; i++)
        printf("%d: %c\n", i, test[i]);
}
```

A C string is a sequence of characters terminated by a null character (`'\0'`, encoded as a `0x00` byte). Our array contains exactly four elements:

```text
Index:  0   1   2   3
Value:  a   b   c   d
```

There is no fifth element containing `'\0'`.

Consequently, when `i` reaches 4, the program evaluates:

```c
test[4] != '\0'
```

This accesses memory outside the array.

In C, that is undefined behavior (UB). The program is no longer guaranteed to behave in any particular way.

Yet when I ran it, it printed:

```text
0: a
1: b
2: c
3: d
```

And then stopped. Why?

The likely explanation is that the byte immediately following the array happened to be zero. We'll see why that is plausible when we inspect the generated assembly.

But this is only an explanation of one particular executable. The C language makes no guarantees about what happens after an out-of-bounds access.

## Writing beyond the array

Let's make the experiment more interesting:

```c
#include <stdio.h>

int main(void) {
    char test[] = {'a', 'b', 'c', 'd'};

    *(test + 4) = 'x';

    for (int i = 0; test[i] != '\0'; i++) {
        printf("%d: %c\n", i, test[i]);
    }
}
```

The expression:

```c
*(test + 4)
```

is equivalent to:

```c
test[4]
```

The pointer `test + 4` is valid to form: it points one past the end of the array. Dereferencing it, however, is not valid.

We now have undefined behavior from both an out-of-bounds write and the subsequent out-of-bounds reads.

On my machine, the program printed some additional characters and eventually terminated with:

```text
*** stack smashing detected ***: terminated
Aborted (core dumped)
```

This is not the operating system spontaneously deciding that my program has been misbehaving. It is a stack-protection mechanism detecting corruption.

## Stack canaries

Compilers can insert stack-protection code into functions. One common implementation uses a *stack canary*: a guard value placed in a function's stack frame and checked before the function returns.

The basic idea is:

1. Save a guard value in the function's stack frame.
2. Execute the function.
3. Compare the saved value against the original.
4. Abort if it has changed.

Let's inspect the generated assembly:

```bash
objdump -d -Mintel --disassemble=main normal
```

The relevant instructions in my protected build were:

```asm
1149: push rbp
114a: mov rbp,rsp
114d: sub rsp,0x10

1151: mov rax,QWORD PTR fs:0x28
115a: mov QWORD PTR [rbp-0x8],rax

1160: mov DWORD PTR [rbp-0xc],0x64636261
1167: mov BYTE PTR [rbp-0x8],0x78
```

Let's decode them.
First, the function sets up its stack frame. The instruction:

```asm
mov rax,QWORD PTR fs:0x28
```

loads the stack guard from thread-local storage. The next instruction saves it in the current stack frame:

```asm
mov QWORD PTR [rbp-0x8],rax
```

The array is initialized at `[rbp-0xc]`:

```asm
mov DWORD PTR [rbp-0xc],0x64636261
```

On this little-endian x86-64 machine, the four bytes are stored in this order:

```text
61 62 63 64
```

Which correspond to:

```text
a  b  c  d
```

The array therefore occupies these addresses:

```text
[rbp-0xc]  test[0]
[rbp-0xb]  test[1]
[rbp-0xa]  test[2]
[rbp-0x9]  test[3]
```

The next byte is:

```text
[rbp-0x8]  first byte of the canary
```

And that's precisely where our out-of-bounds write lands:

```asm
mov BYTE PTR [rbp-0x8],0x78
```

The value `0x78` is the ASCII value of `'x'`. We've overwritten the first byte of the saved stack canary.

This also helps explain the first experiment. On this particular Linux x86-64 environment, the first byte of the stack guard is zero. So when the first program reads `test[4]`, it happens to read that zero byte and exits its loop.

The canary check happens near the end of `main`:

```asm
mov rdx,QWORD PTR [rbp-0x8]
sub rdx,QWORD PTR fs:0x28
je ...
call __stack_chk_fail@plt
```

The program compares the saved guard with the original value. Since our write changed it, the comparison fails and `__stack_chk_fail` is called.

This explains the stack-smashing message.

An important detail: the loop doesn't need to reach the canary for it to be corrupted. The write to `test[4]` has already overwritten it.

## Removing the stack protector

I wanted to see what happened without that protection mechanism.

So I compiled another executable:

```bash
gcc -O0 -fno-stack-protector -g test.c -o unprotected
```

Now the program no longer aborts because of a canary mismatch.

Instead, the generated loop continues reading bytes beyond the array until its condition encounters a zero byte. The output can contain strange or non-printable characters.

## Inspecting the unprotected stack frame

The unprotected build gives us a clearer view of what is happening because the stack-canary slot is no longer part of the picture.

For the first version, the relevant assembly is:

```asm
1141: mov DWORD PTR [rbp-0x8],0x64636261
1148: mov DWORD PTR [rbp-0x4],0x0
```

The compiler has placed the array at `[rbp-0x8]` and the loop counter at `[rbp-0x4]`.

The array occupies:

```text
[rbp-0x8]  test[0]
[rbp-0x7]  test[1]
[rbp-0x6]  test[2]
[rbp-0x5]  test[3]
```

The counter starts immediately after it:

```text
[rbp-0x4]  first byte of i
[rbp-0x3]  second byte of i
[rbp-0x2]  third byte of i
[rbp-0x1]  fourth byte of i
```

In this particular stack layout, the out-of-bounds read at `test[4]` therefore reads the first byte of `i`.

The loop condition is implemented with instructions like these:

```asm
117b: mov eax,DWORD PTR [rbp-0x4]
117e: cdqe
1180: movzx eax,BYTE PTR [rbp+rax*1-0x8]
1185: test al,al
1187: jne 1151
```

The compiler loads `i`, uses it as an offset from the array's address, reads one byte, and tests whether that byte is zero.

This is the key to understanding the strange output.

## Manipulating the loop counter's bytes

I wanted to understand why the program stopped where it did, so I started experimenting with the initial value of the loop counter.

My first version with the out-of-bounds write was:

```c
#include <stdio.h>

int main(void) {
    char test[] = {'a', 'b', 'c', 'd'};

    *(test + 4) = 'x';

    for (int i = 0; test[i] != '\0'; i++)
        printf("%d: %c\n", i, test[i]);
}
```

Interestingly, this consistently printed:

```text
0: a
1: b
2: c
3: d
4:
```

The character printed at index 4 was invisible. But why did the loop stop there?

Let's revisit the assembly from the unprotected executable:

```asm
1141: mov DWORD PTR [rbp-0x8],0x64636261
1148: mov BYTE PTR [rbp-0x4],0x78
114c: mov DWORD PTR [rbp-0x4],0x0
```

The array starts at `[rbp-0x8]`, and the loop counter is stored at `[rbp-0x4]`.

That means `test[4]` and the loop counter occupy the same memory address.

The compiler first writes `'x'` to that address, but then initializes `i` to zero:

```asm
mov DWORD PTR [rbp-0x4],0x0
```

This overwrites the `'x'` with four zero bytes.

However, there's a subtlety: the loop counter is subsequently incremented, and those increments modify the very bytes that the loop reads as array elements.

Let's look at the first few iterations:

| Moment | `i` | Bytes of `i` (little-endian) | Next array index |
|---|---:|---|---:|
| Initial condition | 0 | `00 00 00 00` | 0 |
| After iteration 0 | 1 | `01 00 00 00` | 1 |
| After iteration 1 | 2 | `02 00 00 00` | 2 |
| After iteration 2 | 3 | `03 00 00 00` | 3 |
| After iteration 3 | 4 | `04 00 00 00` | 4 |
| After iteration 4 | 5 | `05 00 00 00` | 5 |

At index 4, the program reads the first byte of `i`, which is now `0x04`.

That's a nonzero byte, so the loop continues. But `0x04` is a non-printable control character, explaining the blank after `4:`.

At index 5, the program reads the second byte of `i`, which is still `0x00`. The loop finally terminates.

## Changing the initial value

I then wondered: what if I could change the bytes of `i` so that the bytes overlapping the array were different?

I introduced an offset:

```c
#include <stdio.h>

#define offset 0b00000000000000000001000000000000

int main(void) {
    char test[] = {'a', 'b', 'c', 'd'};

    *(test + 4) = 'x';

    for (int i = offset; test[i - offset] != '\0'; i++)
        printf("%d: %c\n", i - offset, test[i - offset]);
}
```

This offset is `4096`.

The program printed:

```text
0: a
1: b
2: c
3: d
4:
5:
```

Again, the blank characters are non-printable bytes.

The assembly shows the relevant initialization:

```asm
1141: mov DWORD PTR [rbp-0x8],0x64636261
1148: mov BYTE PTR [rbp-0x4],0x78
114c: mov DWORD PTR [rbp-0x4],0x1000
```

The counter is initialized to `0x1000` *after* the out-of-bounds write, so this initialization overwrites the `'x'`.

The counter's initial bytes are:

```text
00 10 00 00
```

As the loop increments `i`, those bytes change. When the loop reaches index 4, the counter is `0x1004`, whose first byte is `0x04`. At index 5, the counter is `0x1005`, whose second byte is `0x10`. Both are nonzero.

At index 6, the counter is `0x1006`, whose third byte is still `0x00`. The loop stops.

This matches the two invisible characters in the output.

I experimented with different initial values until I found one that made the loop continue much farther:

```c
#define offset 0b11111111111111111111000000000000
```

This bit pattern is `0xfffff000`. On this GCC x86-64 build, it is an unsigned 32-bit integer constant. When used to initialize the signed `int i`, GCC produces the bit pattern `0xfffff000`, interpreted as `-4096` on this target.

The output now contained many more characters before eventually reaching a zero byte.

The assembly confirms the initialization:

```asm
1141: mov DWORD PTR [rbp-0x8],0x64636261
1148: mov BYTE PTR [rbp-0x4],0x78
114c: mov DWORD PTR [rbp-0x4],0xfffff000
```

Again, the counter initialization overwrites the earlier `'x'` write. Its initial bytes are:

```text
00 f0 ff ff
```

As the counter increments, the bytes read beyond the array change. At indices 4 through 7, the loop reads the four bytes of the counter. They are nonzero after the counter has been incremented to those values.

After that, the reads move beyond the counter's storage and into other stack memory. The loop continues until one of those bytes happens to be zero.

This was the first clue that the integer representation of `i` was directly influencing the memory traversal.

## Moving the initialization changes everything

Only after those experiments did I make another change: I moved the initialization of `i` before the out-of-bounds write.

Previously, the loop counter was declared in the `for` initializer. Now I explicitly initialized it before writing beyond the array:

```c
#include <stdio.h>

#define offset 0b11111111111111111111000000000000

int main(void) {
    char test[] = {'a', 'b', 'c', 'd'};

    int i = offset;
    *(test + 4) = 'x';

    for (; test[i - offset] != '\0'; i++)
        printf("%d: %c\n", i - offset, test[i - offset]);
}
```

The output suddenly started at index 120:

```text
120: �
121: �
122: 7
123: �
124: �
125: �
126: �
127: H
128: �
129: �
130: =
131:
...
```

This was the most interesting result so far.

### Why index 120?

I inspected the new assembly:

```asm
1141: mov DWORD PTR [rbp-0x8],0x64636261
1148: mov DWORD PTR [rbp-0x4],0xfffff000
114f: mov BYTE PTR [rbp-0x4],0x78
```

The compiler still placed the array at `[rbp-0x8]` and the loop counter at `[rbp-0x4]`.

But now the order of the instructions is different:

1. Initialize `i` to `0xfffff000`.
2. Write `'x'` to the first byte of `i`.

On this little-endian machine, the integer initially occupies memory like this:

```text
Address       Byte
[rbp-0x4]     00
[rbp-0x3]     f0
[rbp-0x2]     ff
[rbp-0x1]     ff
```

The out-of-bounds write changes the first byte:

```text
Address       Byte
[rbp-0x4]     78
[rbp-0x3]     f0
[rbp-0x2]     ff
[rbp-0x1]     ff
```

The resulting 32-bit bit pattern is:

```text
0xfffff078
```

On this target, interpreting that bit pattern as a signed 32-bit integer gives `-3976`.

Our loop calculates its array index as:

```c
i - offset
```

There is an important integer-promotion detail here. The `0xfffff000` binary literal does not fit in a signed 32-bit `int`, so GCC gives it the type `unsigned int`. When it is used in the subtraction, the signed `i` is converted to `unsigned int` as well.

The subtraction therefore takes place using 32-bit unsigned arithmetic:

```text
0xfffff078 - 0xfffff000 = 0x00000078
```

And:

```text
0x78 = 120
```

The assembly shows this calculation:

```asm
1155: mov eax,DWORD PTR [rbp-0x4]
1158: add eax,0x1000
```

The compiler adds `0x1000` to the 32-bit representation of `i`. The result wraps around to `0x78`, which is the index used for the first read.

> There is one more technical caveat in the original experiment: the last two versions use `%d` to print `i - offset`, but that expression has type `unsigned int`. The matching conversion specifier is `%u`. Passing an `unsigned int` to `%d` is a format/type mismatch and itself invokes undefined behavior. The observed `120` matches the value in the register on this ABI, but a cleaned-up reproduction should use `%u` for those versions.

The out-of-bounds write has modified the bytes at the address where the compiler placed the loop counter. The machine code then uses that changed bit pattern to calculate the first array index.

### What happens after index 120?

The assembly shows that the loop counter is incremented in place:

```asm
1186: add DWORD PTR [rbp-0x4],0x1
```

The array access, meanwhile, reads from:

```asm
movzx eax,BYTE PTR [rbp+rax*1-0x8]
```

This calculates a byte address from the array's starting address, `[rbp-0x8]`, plus the index.

With an initial index of 120, the first read is 120 bytes beyond the beginning of `test`. The subsequent reads move forward from there until this particular execution encounters a zero byte.

The exact output and stopping point depend on the surrounding memory contents and the generated machine code.

This experiment exposed an accidental interaction between two local objects: an invalid array access and the loop counter.

It also demonstrated how changing one byte can change an integer's value dramatically when interpreted as part of a little-endian representation.

## What this experiment teaches us

There are several lessons worth taking away.

### Undefined behavior is not necessarily an immediate crash

An invalid access might appear to work. It might print garbage, corrupt another variable, trigger a stack-protector failure, or crash much later. There is no guarantee that it will behave consistently.

### Stack layout is an implementation detail

The compiler chooses how local variables are represented in the stack frame. Their order, spacing, and possible reuse are not guaranteed by C. Changing a seemingly unrelated declaration or initializer can change the generated code.

### Security mechanisms are not substitutes for correctness

Stack canaries can detect certain memory corruptions, but they do not prevent all invalid accesses. AddressSanitizer and other tools can help detect memory errors during testing, but the fundamental solution is to write code that respects object boundaries.

### Machine-level explanations do not change C semantics

We can explain exactly why a particular executable calculates an index of `120`.
But that does not make the program valid C. Once undefined behavior occurs, the compiler is not required to preserve the behavior we observe in one particular build.

## Conclusion

What started as a missing null terminator turned into a small investigation of how C programs interact with memory.

By inspecting the generated assembly, we saw:

- How a stack canary is stored and checked.
- How a one-byte out-of-bounds write can overwrite bytes used by another local variable.
- How little-endian representation affects the value of an integer.
- How integer conversions and unsigned arithmetic explain the index of `120`.
- Why the compiler's stack layout can produce surprising output.
- Why undefined behavior makes these observations non-portable and unreliable.

**Memory being accessible does not mean it belongs to your program's object.**

C gives programmers considerable control over memory, but that control comes with responsibility. The CPU sees addresses and bytes. The C language sees objects, lifetimes, and bounds. This understanding is essential to writing safe C.
