#  Raspberry Pi Linux Commands: Student Reference Guide

A simple guide to the most important Linux commands for the Raspberry Pi. Each command has a short explanation and an example you can try yourself.

>  **How to use this guide:** Open the **Terminal** on your Raspberry Pi (the black icon on the top bar), type the command, and press **Enter**.

---

## 📑 Table of Contents

1. [Before You Start](#-before-you-start)
2. [Navigating Files and Folders](#-1-navigating-files-and-folders)
3. [Creating, Viewing and Editing Files](#-2-creating-viewing-and-editing-files)
4. [Copying, Moving and Deleting](#-3-copying-moving-and-deleting)
5. [Permissions and Admin Rights](#-4-permissions-and-admin-rights)
6. [Help and History](#-5-help-history-and-screen)
7. [Raspberry Pi Configuration](#-6-raspberry-pi-configuration)
8. [Networking](#-7-networking)
9. [Installing and Updating Software](#-8-installing-and-updating-software)
10. [System Information](#-9-system-information)
11. [Useful Extras](#-10-useful-extras)
12. [Quick Cheat Sheet](#-quick-cheat-sheet)
13. [Practice Exercise](#-practice-exercise)
14. [Tips and Warnings](#-tips-and-warnings)

---

## 🚀 Before You Start

The terminal prompt looks like this:

```
pi@raspberrypi:~ $
```

| Part | Meaning |
|---|---|
| `pi` | your username |
| `raspberrypi` | the name of your Pi |
| `~` | you are in your **home folder** |
| `$` | the terminal is ready for a command |

> ⚠️ Linux is **case-sensitive**. `Hello.txt` and `hello.txt` are two different files.

---

## 📂 1. Navigating Files and Folders

### `pwd`: Print Working Directory
Shows the folder you are currently in.

```bash
pwd
```
Output: `/home/pi`

---

### `ls`: List files and folders
Shows what is inside the current folder.

```bash
ls              # simple list
ls -l           # long list (permissions, size, date)
ls -a           # also show hidden files (names starting with a dot)
ls -la          # long list + hidden files
ls /home/pi     # list a specific folder
```

---

### `cd`: Change Directory
Moves you into another folder.

```bash
cd Documents    # go into the Documents folder
cd ..           # go one folder back (up)
cd ~            # go to your home folder
cd /            # go to the root folder
cd -            # go back to the previous folder
```

---

## 📝 2. Creating, Viewing and Editing Files

### `mkdir`: Make Directory
Creates a new folder.

```bash
mkdir projects                  # create a folder named projects
mkdir -p projects/led/code      # create nested folders in one go
```

---

### `touch`: Create an empty file
```bash
touch notes.txt
```

---

### `cat`: Show file contents
Prints the whole file on the screen.

```bash
cat notes.txt
cat file1.txt file2.txt         # show two files one after the other
```

---

### `nano`: Simple text editor
Opens a file for editing (creates it if it does not exist).

```bash
nano hello.py
```

| Shortcut | Action |
|---|---|
| `Ctrl + O` then `Enter` | **Save** the file |
| `Ctrl + X` | **Exit** nano |
| `Ctrl + K` | Cut the current line |
| `Ctrl + U` | Paste the line |
| `Ctrl + W` | Search for text |

---

### `echo`: Print text or write to a file
```bash
echo "Hello Raspberry Pi"             # print on screen
echo "Hello" > hello.txt              # write to file (replaces old content)
echo "Second line" >> hello.txt       # add to the end of the file
```

---

## 📋 3. Copying, Moving and Deleting

### `cp`: Copy
```bash
cp notes.txt backup.txt               # copy a file
cp -r projects projects_backup        # copy a whole folder (-r = recursive)
```

### `mv`: Move or rename
```bash
mv notes.txt Documents/               # move a file into a folder
mv oldname.txt newname.txt            # rename a file
```

### `rm`: Remove (delete) files
```bash
rm notes.txt                          # delete a file
rm -r old_folder                      # delete a folder and everything inside
rm -i notes.txt                       # ask before deleting (safer)
```

> 🚨 **Warning:** `rm` has **no recycle bin**. Deleted files cannot be recovered. Never run `rm -rf /` or `rm -rf *` unless you are 100% sure.

### `rmdir`: Remove an empty folder
```bash
rmdir empty_folder
```
> `rmdir` only works on **empty** folders. For a folder with files, use `rm -r`.

---

## 🔐 4. Permissions and Admin Rights

### `sudo`: Run as administrator
"**S**uper**U**ser **DO**". Used for tasks that need admin rights, such as installing software or changing system settings.

```bash
sudo apt update
sudo reboot
sudo nano /etc/hosts
```
> Use `sudo` only when needed. It gives the command full power over the system.

---

### `chmod`: Change file permissions
Controls who can **read (r)**, **write (w)** and **execute (x)** a file.

```bash
chmod +x script.sh        # make a script runnable
chmod 755 script.sh       # owner: all, others: read + run
chmod 644 notes.txt       # owner: read + write, others: read only
```

**Understanding the numbers:**

| Number | Permission | Meaning |
|---|---|---|
| 4 | `r` | read |
| 2 | `w` | write |
| 1 | `x` | execute |

Add them up: `7 = 4+2+1` (all), `6 = 4+2` (read + write), `5 = 4+1` (read + execute).

The three digits are for **Owner, Group, Others**. Example: `755` means Owner = 7, Group = 5, Others = 5.

**Run a script after making it executable:**
```bash
chmod +x led.sh
./led.sh
```

---

### `whoami`: Show the current user
```bash
whoami
```

---

## 🆘 5. Help, History and Screen

### `man`: Manual pages (built-in help)
```bash
man ls          # show the manual for ls
man chmod
```
Press `q` to quit the manual. Use the arrow keys or `Space` to scroll.

> Quick help: `ls --help` gives a short summary.

---

### `history`: Show previous commands
```bash
history             # list all earlier commands
history | tail -10  # show only the last 10
!25                 # run command number 25 again
```
Tip: press the **↑ arrow key** to bring back the last command.

---

### `clear`: Clean the screen
```bash
clear
```
Shortcut: `Ctrl + L`

---

## ⚙️ 6. Raspberry Pi Configuration

### `raspi-config`: Pi settings menu
```bash
sudo raspi-config
```

A blue menu opens. Use the **arrow keys**, **Enter** and **Tab**.

| Menu item | What it is for |
|---|---|
| **System Options** | Wi-Fi, password, hostname, boot options |
| **Interface Options** | Enable **SSH, I2C, SPI, Serial, Camera, VNC** |
| **Performance Options** | Overclock, memory split |
| **Localisation Options** | Time zone, keyboard, language |
| **Advanced Options** | Expand filesystem |
| **Update** | Update the tool itself |

> 🔌 **For sensors:** enable **I2C** or **SPI** under *Interface Options*, then reboot.

```bash
sudo reboot         # restart the Pi
sudo shutdown now   # turn off the Pi safely
```
> Always shut down properly. Pulling the power can corrupt the SD card.

---

## 🌐 7. Networking

### `ifconfig`: Show network details (IP address)
```bash
ifconfig
```
Look for:
- `wlan0`: Wi-Fi connection
- `eth0`: LAN cable connection
- `inet 192.168.x.x`: your Pi's **IP address**

> ℹ️ On newer Raspberry Pi OS, `ifconfig` may not be installed. Use `ip a` instead, or install it with `sudo apt install net-tools`.

```bash
ip a                # modern alternative to ifconfig
hostname -I         # show only the IP address
```

---

### `ping`: Test a connection
```bash
ping google.com             # press Ctrl + C to stop
ping -c 4 google.com        # send only 4 packets
```

---

### `iwconfig`: Wi-Fi details
```bash
iwconfig
```

---

### `ssh`: Log in to your Pi from another computer
```bash
ssh pi@192.168.1.25
```
(Enable SSH first in `raspi-config`. Replace the address with your Pi's IP.)

---

### `wget`: Download a file from the internet
```bash
wget https://example.com/file.zip
```

---

## 📦 8. Installing and Updating Software

### `apt`: Package manager
```bash
sudo apt update                 # refresh the list of available software
sudo apt upgrade -y             # install updates
sudo apt install python3-pip    # install a program
sudo apt remove python3-pip     # remove a program
```

> ✅ Run `sudo apt update` **before** installing anything.

### `pip`: Python libraries
```bash
pip3 install gpiozero
```

---

## 📊 9. System Information

```bash
uname -a                    # OS and kernel details
vcgencmd measure_temp       # Pi CPU temperature
df -h                       # disk (SD card) space
free -h                     # memory (RAM) usage
uptime                      # how long the Pi has been running
date                        # current date and time
top                         # live running programs (press q to quit)
```

---

## 🧰 10. Useful Extras

### `grep`: Search inside files
```bash
grep "error" log.txt            # lines containing "error"
grep -i "led" notes.txt         # ignore upper/lower case
```

### `find`: Search for files
```bash
find /home/pi -name "*.py"      # find all Python files
```

### `i2cdetect`: Find connected I2C devices
```bash
sudo apt install i2c-tools
sudo i2cdetect -y 1
```
Shows the addresses of your sensors and displays (for example `3c` for an OLED).

### `python3`: Run a Python program
```bash
python3 hello.py
```

### `Ctrl + C`: Stop a running program
Use this when a program keeps running or the terminal seems stuck.

### `Tab` key: Auto-complete
Type the first letters of a file name and press **Tab**. This saves typing and avoids spelling mistakes.

---

## 🧾 Quick Cheat Sheet

| Command | What it does |
|---|---|
| `pwd` | Show current folder |
| `ls` | List files |
| `cd` | Change folder |
| `mkdir` | Create folder |
| `touch` | Create empty file |
| `cat` | Show file content |
| `nano` | Edit a file |
| `cp` | Copy |
| `mv` | Move / rename |
| `rm` | Delete file |
| `rmdir` | Delete empty folder |
| `chmod` | Change permissions |
| `sudo` | Run as administrator |
| `man` | Show help manual |
| `history` | Show old commands |
| `clear` | Clear screen |
| `raspi-config` | Pi settings menu |
| `ifconfig` / `ip a` | Network / IP address |
| `ping` | Test connection |
| `apt update` | Refresh software list |
| `reboot` | Restart the Pi |

---

## 🏋️ Practice Exercise

Try these steps in order:

```bash
cd ~                              # 1. go to the home folder
mkdir practice                    # 2. create a folder
cd practice                       # 3. enter it
nano hello.py                     # 4. write: print("Hello Pi")  then save and exit
cat hello.py                      # 5. check the content
python3 hello.py                  # 6. run the program
cp hello.py backup.py             # 7. make a copy
ls -l                             # 8. see both files
chmod +x hello.py                 # 9. change permission
rm backup.py                      # 10. delete the copy
cd ..                             # 11. go back
rm -r practice                    # 12. delete the folder
history                           # 13. see all your commands
clear                             # 14. clean the screen
```

---

## ⚠️ Tips and Warnings

- ✅ Press **Tab** to auto-complete and **↑** to repeat commands.
- ✅ Use `ls` before `rm` to make sure you are deleting the right thing.
- ✅ Shut down with `sudo shutdown now`. Don't pull the power cable.
- ⚠️ Be careful with `sudo rm -rf`. It can erase your whole system.
- ⚠️ Spaces matter: `cd..` is wrong, `cd ..` is correct.
- 📖 When stuck, type `man <command>` or `<command> --help`.

---

## 📚 More to Learn

- Official documentation: <https://www.raspberrypi.com/documentation/>
- Linux command practice: try the commands above on your own Pi.

---

⭐ If this guide helped you, don't forget to **star** the repository.

*Happy learning!* 🍓
