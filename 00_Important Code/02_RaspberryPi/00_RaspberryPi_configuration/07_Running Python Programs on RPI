# Running Python Programs on Raspberry Pi

This guide explains how to write and run Python programs on Raspberry Pi OS, using either the terminal or the Thonny editor. It covers installing libraries, working with virtual environments, and controlling GPIO pins from Python.

## Contents

1. [Check the Python installation](#1-check-the-python-installation)
2. [Create a working directory](#2-create-a-working-directory)
3. [Write and run a program](#3-write-and-run-a-program)
4. [Using the Thonny editor](#4-using-the-thonny-editor)
5. [Further examples](#5-further-examples)
6. [Installing libraries](#6-installing-libraries)
7. [Virtual environments](#7-virtual-environments)
8. [Running a script directly](#8-running-a-script-directly)
9. [GPIO example: blinking an LED](#9-gpio-example-blinking-an-led)
10. [GPIO example: button and LED](#10-gpio-example-button-and-led)
11. [Running a script at startup](#11-running-a-script-at-startup)
12. [Common errors](#12-common-errors)
13. [Summary](#13-summary)
14. [Practice tasks](#14-practice-tasks)

---

## 1. Check the Python installation

Raspberry Pi OS includes Python 3. Check the installed version:

```bash
python3 --version
```

Use the command `python3` rather than `python`. On many systems `python` is either missing or refers to an old version.

To start the interactive interpreter, type:

```bash
python3
```

Commands are executed as you type them. Exit with `exit()` or `Ctrl + D`.

---

## 2. Create a working directory

Keep your programs in one place:

```bash
cd ~
mkdir python_programs
cd python_programs
```

---

## 3. Write and run a program

Create a file named `hello.py`:

```bash
nano hello.py
```

Enter the following code:

```python
print("Hello, Raspberry Pi!")
```

Save with `Ctrl + O` and `Enter`, then exit with `Ctrl + X`. Run the program:

```bash
python3 hello.py
```

Output:

```
Hello, Raspberry Pi!
```

Python is an interpreted language, so there is no separate compile step. The interpreter reads the file and runs it line by line.

Press `Ctrl + C` to stop a program that is still running.

---

## 4. Using the Thonny editor

Thonny is a beginner-friendly Python editor that is installed with Raspberry Pi OS (desktop version).

1. Open the menu, then **Programming**, then **Thonny**.
2. Type the program in the editor area.
3. Click **Save** and enter a file name ending in `.py`.
4. Click the green **Run** button. The output appears in the **Shell** panel at the bottom.

---

## 5. Further examples

### Reading input

`add.py`

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

print("Sum =", a + b)
```

```bash
python3 add.py
```

```
Enter first number: 10
Enter second number: 20
Sum = 30
```

`input()` always returns text, so `int()` converts it to a number.

### Loops and conditions

```python
for i in range(1, 6):
    if i % 2 == 0:
        print(i, "is even")
    else:
        print(i, "is odd")
```

Python uses **indentation** (four spaces) to mark blocks of code. Inconsistent indentation causes an `IndentationError`.

### Functions

```python
def square(n):
    return n * n

print(square(5))
```

### Lists

```python
temps = [28.5, 29.1, 30.2]
for t in temps:
    print("Temperature:", t)
print("Average:", sum(temps) / len(temps))
```

### Using a module

```python
import time
import random

for _ in range(3):
    print("Random value:", random.randint(1, 100))
    time.sleep(1)
```

---

## 6. Installing libraries

Python libraries can be installed in two ways.

**With apt (recommended for common libraries)**

```bash
sudo apt update
sudo apt install python3-gpiozero python3-numpy
```

Libraries installed this way are available to every Python program on the system.

**With pip**

On Raspberry Pi OS Bookworm and later, `pip` refuses to install packages directly into the system Python and reports an `externally-managed-environment` error. Install them inside a virtual environment instead (next section).

---

## 7. Virtual environments

A virtual environment is an isolated folder that holds the libraries for one project.

```bash
cd ~/python_programs
python3 -m venv myenv                # create the environment
source myenv/bin/activate            # activate it
```

The prompt now begins with `(myenv)`. Install libraries with `pip`:

```bash
pip install requests
```

Run your program as usual, then leave the environment:

```bash
python hello.py
deactivate
```

Inside an active environment, `python` and `pip` refer to the environment's own copies.

To use system libraries such as `gpiozero` inside the environment, create it with access to the system packages:

```bash
python3 -m venv --system-site-packages myenv
```

To list installed libraries or save them to a file:

```bash
pip list
pip freeze > requirements.txt
```

---

## 8. Running a script directly

A script can be run without typing `python3`.

Add this line at the very top of the file (the "shebang"):

```python
#!/usr/bin/env python3
```

Make the file executable, then run it:

```bash
chmod +x hello.py
./hello.py
```

---

## 9. GPIO example: blinking an LED

The `gpiozero` library controls the GPIO pins with very little code. It works on all Raspberry Pi models, including the Raspberry Pi 5.

**Circuit:** GPIO17 (physical pin 11) to a 330 ohm resistor, then to the LED anode (long leg). Connect the LED cathode (short leg) to GND (physical pin 9).

`blink.py`

```python
from gpiozero import LED
from time import sleep

led = LED(17)

while True:
    led.on()
    sleep(1)
    led.off()
    sleep(1)
```

```bash
python3 blink.py
```

Press `Ctrl + C` to stop. If `gpiozero` is missing, install it with `sudo apt install python3-gpiozero`.

The number in `LED(17)` is the **GPIO (BCM) number**, not the physical pin number.

---

## 10. GPIO example: button and LED

**Circuit:** Connect one side of a push button to GPIO2 (physical pin 3) and the other side to GND. The LED is connected as in the previous example.

`button_led.py`

```python
from gpiozero import LED, Button
from signal import pause

led = LED(17)
button = Button(2)

button.when_pressed = led.on
button.when_released = led.off

pause()
```

`gpiozero` enables the internal pull-up resistor on the button pin by default, so no external resistor is needed.

---

## 11. Running a script at startup

To run a script each time the board boots, add it to the user's `crontab`:

```bash
crontab -e
```

Add this line at the end of the file (replace `username` with your user name, and use full paths):

```
@reboot /usr/bin/python3 /home/username/python_programs/blink.py &
```

Save the file, then reboot to test it. The `&` runs the program in the background.

---

## 12. Common errors

| Message | Likely cause | Fix |
|---|---|---|
| `python: command not found` | Command name | Use `python3` |
| `ModuleNotFoundError: No module named 'gpiozero'` | Library not installed | `sudo apt install python3-gpiozero` |
| `externally-managed-environment` | `pip` used on system Python | Use a virtual environment |
| `IndentationError` | Inconsistent spaces or tabs | Use four spaces for every level |
| `SyntaxError` | Missing colon, bracket or quote | Check the line reported, and the one before it |
| `NameError: name 'x' is not defined` | Variable used before assignment, or a typo | Check the spelling and the order of the code |
| `ValueError: invalid literal for int()` | Text entered where a number was expected | Enter digits only, or handle the error with `try` / `except` |
| `can't open file ... No such file or directory` | Wrong directory or file name | Check with `pwd` and `ls` |
| `PermissionError` on GPIO | Insufficient access | Make sure the user is in the `gpio` group, or run with `sudo` |
| `GPIO busy` or `pin already in use` | Another program is using the pin | Stop the other program, then run again |

Python reports the file name and the line number in every error message. Read the last line of the message first, because it names the error.

---

## 13. Summary

```bash
cd ~/python_programs
nano hello.py              # write the program
python3 hello.py           # run it
```

| Task | Command |
|---|---|
| Check the version | `python3 --version` |
| Run a program | `python3 file.py` |
| Stop a program | `Ctrl + C` |
| Install a system library | `sudo apt install python3-<name>` |
| Create a virtual environment | `python3 -m venv myenv` |
| Activate it | `source myenv/bin/activate` |
| Leave it | `deactivate` |

---

## 14. Practice tasks

1. Print your name and the name of your institution.
2. Read two numbers and print their sum, difference and product.
3. Print the multiplication table of a number entered by the user.
4. Check whether a number is even or odd.
5. Blink an LED three times using `gpiozero`, then stop the program.
6. Turn an LED on while a button is held down.
