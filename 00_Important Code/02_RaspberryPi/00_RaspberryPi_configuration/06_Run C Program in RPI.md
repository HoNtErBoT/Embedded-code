# Running a C Program on Raspberry Pi

This guide explains how to write, compile and run a C program on Raspberry Pi OS using the GCC compiler and the terminal. It starts with a simple program and moves on to programs with input, libraries and multiple source files.

## Contents

1. [How compilation works](#1-how-compilation-works)
2. [Check the compiler](#2-check-the-compiler)
3. [Create a working directory](#3-create-a-working-directory)
4. [Write the program](#4-write-the-program)
5. [Compile](#5-compile)
6. [Run](#6-run)
7. [Further examples](#7-further-examples)
8. [Compiler options](#8-compiler-options)
9. [Programs with multiple files](#9-programs-with-multiple-files)
10. [Common errors](#10-common-errors)
11. [Example: blinking an LED](#11-example-blinking-an-led)
12. [Summary](#12-summary)
13. [Practice tasks](#13-practice-tasks)

---

## 1. How compilation works

The processor cannot run C source code directly. The compiler first translates the source file into an executable program.

```
hello.c  ->  gcc (compiler)  ->  hello (executable)  ->  ./hello  ->  output
```

---

## 2. Check the compiler

Raspberry Pi OS normally includes GCC. Check the installed version:

```bash
gcc --version
```

If the command is not found, install the build tools:

```bash
sudo apt update
sudo apt install build-essential
```

---

## 3. Create a working directory

Keep your programs together in one directory:

```bash
cd ~
mkdir c_programs
cd c_programs
```

---

## 4. Write the program

Create a file named `hello.c` with the nano editor:

```bash
nano hello.c
```

Enter the following code:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, Raspberry Pi!\n");
    return 0;
}
```

Save with `Ctrl + O` and `Enter`, then exit with `Ctrl + X`.

| Line | Explanation |
|---|---|
| `#include <stdio.h>` | Includes the standard input/output library (`printf`, `scanf`) |
| `int main(void)` | Entry point. Execution starts here |
| `printf("...\n");` | Prints text. `\n` starts a new line |
| `return 0;` | Reports to the system that the program ended normally |

To confirm the file was saved:

```bash
ls
cat hello.c
```

---

## 5. Compile

```bash
gcc hello.c -o hello
```

| Part | Meaning |
|---|---|
| `gcc` | The C compiler |
| `hello.c` | Source file |
| `-o hello` | Name of the output executable |

If the compiler prints nothing, the build succeeded. The new file `hello` appears in the directory listing (`ls`).

---

## 6. Run

```bash
./hello
```

Output:

```
Hello, Raspberry Pi!
```

The `./` tells the shell to run the program from the current directory. Without it, the shell searches only the system directories and reports `command not found`.

---

## 7. Further examples

### Reading input

`add.c`

```c
#include <stdio.h>

int main(void)
{
    int a, b;

    printf("Enter first number: ");
    scanf("%d", &a);

    printf("Enter second number: ");
    scanf("%d", &b);

    printf("Sum = %d\n", a + b);
    return 0;
}
```

```bash
gcc add.c -o add
./add
```

```
Enter first number: 10
Enter second number: 20
Sum = 30
```

### Using a loop

```c
#include <stdio.h>

int main(void)
{
    for (int i = 1; i <= 5; i++)
    {
        printf("Number: %d\n", i);
    }
    return 0;
}
```

### Using the math library

```c
#include <stdio.h>
#include <math.h>

int main(void)
{
    double x = 16.0;
    printf("Square root of %.0f = %.2f\n", x, sqrt(x));
    return 0;
}
```

Programs that use `math.h` functions must be linked with `-lm`:

```bash
gcc math_demo.c -o math_demo -lm
./math_demo
```

---

## 8. Compiler options

| Option | Purpose | Example |
|---|---|---|
| `-o name` | Set the output file name | `gcc hello.c -o hello` |
| `-Wall` | Enable all common warnings (recommended) | `gcc -Wall hello.c -o hello` |
| `-g` | Include debugging information | `gcc -g hello.c -o hello` |
| `-O2` | Optimise for speed | `gcc -O2 hello.c -o hello` |
| `-lm` | Link the math library | `gcc m.c -o m -lm` |

Compiling with warnings enabled is good practice:

```bash
gcc -Wall hello.c -o hello
```

---

## 9. Programs with multiple files

Larger programs are split into several files. This example uses `main.c`, `greet.c` and `greet.h`.

`greet.h`

```c
void greet(void);
```

`greet.c`

```c
#include <stdio.h>
#include "greet.h"

void greet(void)
{
    printf("Welcome to Embedded C\n");
}
```

`main.c`

```c
#include "greet.h"

int main(void)
{
    greet();
    return 0;
}
```

Compile all source files together:

```bash
gcc -Wall main.c greet.c -o app
./app
```

### Using a Makefile

A Makefile records the build command so that it does not have to be typed each time. Create a file named `Makefile`:

```makefile
app: main.c greet.c greet.h
	gcc -Wall main.c greet.c -o app

clean:
	rm -f app
```

The indented line must begin with a **Tab** character, not spaces.

```bash
make            # build
./app           # run
make clean      # remove the built program
```

---

## 10. Common errors

| Message | Likely cause | Fix |
|---|---|---|
| `gcc: command not found` | Compiler not installed | `sudo apt install build-essential` |
| `fatal error: stdio.h: No such file` | Development files missing | `sudo apt install build-essential` |
| `expected ';' before ...` | Missing semicolon | Check the line **before** the one reported |
| `undefined reference to 'sqrt'` | Math library not linked | Add `-lm` at the end of the command |
| `undefined reference to 'main'` | No `main` function | Add `int main(void)` |
| `./hello: No such file or directory` | Build failed, or wrong directory | Run `ls`, then compile again |
| `Permission denied` | File not executable | `chmod +x hello` |
| `hello: command not found` | `./` omitted | Run `./hello` |

An error message begins with the file name and line number. For example, `hello.c:5:3: error: ...` refers to line 5 of `hello.c`. Fix the first error first, because later errors are often caused by it.

---

## 11. Example: blinking an LED

This example uses the `pigpio` library. It supports Raspberry Pi 4 and earlier models. Raspberry Pi 5 does not support `pigpio`; use `libgpiod` on that board.

**Circuit:** GPIO17 (physical pin 11) to a 330 ohm resistor, then to the LED anode (long leg). Connect the LED cathode (short leg) to GND (physical pin 9).

**Install the library:**

```bash
sudo apt install pigpio
```

`blink.c`

```c
#include <stdio.h>
#include <pigpio.h>

#define LED_PIN 17

int main(void)
{
    if (gpioInitialise() < 0)
    {
        printf("pigpio initialisation failed\n");
        return 1;
    }

    gpioSetMode(LED_PIN, PI_OUTPUT);

    for (int i = 0; i < 10; i++)
    {
        gpioWrite(LED_PIN, 1);     /* LED on */
        gpioDelay(500000);         /* 500,000 microseconds = 0.5 s */
        gpioWrite(LED_PIN, 0);     /* LED off */
        gpioDelay(500000);
    }

    gpioTerminate();
    return 0;
}
```

**Compile and run:**

```bash
gcc -Wall -o blink blink.c -lpigpio -lrt -pthread
sudo ./blink
```

If the program reports that it cannot lock the pigpio PID file, the `pigpiod` service is already running. Stop it and run the program again:

```bash
sudo killall pigpiod
sudo ./blink
```

---

## 12. Summary

```bash
cd ~/c_programs
nano hello.c                   # write the program
gcc -Wall hello.c -o hello     # compile
./hello                        # run
```

| Step | Command |
|---|---|
| Check the compiler | `gcc --version` |
| Write the code | `nano hello.c` |
| Compile | `gcc hello.c -o hello` |
| Run | `./hello` |
| Fix errors | Read the reported line number, edit the file and compile again |

---

## 13. Practice tasks

1. Print your name and the name of your institution.
2. Read two numbers and print their sum, difference and product.
3. Print the multiplication table of a number entered by the user.
4. Check whether a number is even or odd.
5. Print the numbers 1 to 10 using a `for` loop.
