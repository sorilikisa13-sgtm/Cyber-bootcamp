# TryHackMe: Linux Fundamentals Part 1 — My Practice Notes

**Room Link:** [https://tryhackme.com/room/linuxfundamentalspart1](https://tryhackme.com/room/linuxfundamentalspart1)  
**Written By:** Cybersecurity Bootcamp Student  

When I started this room, my goal wasn't just to type commands to grab the flags—I wanted to actually understand what each command does so I could explain it to a classmate sitting next to me. Below is how I worked through the room step by step, with practice examples you can try yourself.

---

<<<<<<< HEAD
## Task 1 : Why Linux Matters (Background)

Before touching the terminal, the room gives a quick history check. Linux powers servers, cloud infrastructure, routers, and almost every security tool we use in cybersecurity.

TryHackMe gives us an in-browser Linux machine so we don't have to install anything locally first. Once the machine boots up, everything happens inside the bash shell.

---
=======
## Task 1  Why Linux Matters (Background)

Before touching the terminal, the room gives a quick history check. Linux powers servers, cloud infrastructure, routers, and almost every security tool we use in cybersecurity

TryHackMe gives us an in-browser Linux machine so we don't have to install anything locally first. Once the machine boots up, everything happens inside the bash shell.

>>>>>>> origin/main

## Task 2: Running Your First Commands (`echo` and `whoami`)

Think of these two commands as saying "hello" to the system and checking your ID badge.

### 1. `echo` — Printing Text Back to the Screen
`echo` simply repeats whatever text you pass to it back into the terminal. It sounds too simple at first, but later on we combine it with redirection (`>` and `>>`) to write lines into files without opening a text editor.
<<<<<<< HEAD

**Try it yourself:**
=======
Example
>>>>>>> origin/main
```bash
echo "Hello Friend"
echo "TryHackMe"
```

### 2. `whoami` — Checking Which User You Are
In cybersecurity, you always need to know what account you are logged in as—especially when checking permissions or after getting access to a machine. Typing `whoami` prints your current username immediately.

**Try it yourself:**
```bash
whoami
# Output: tryhackme
```

<<<<<<< HEAD
![TryHackMe terminal showing whoami and echo command output](../screenshots/01-whoami-echo.png)
*Screenshot: Terminal proof showing my current username (tryhackme) and printing text with echo.*

### Task 4 Solved Answers
=======
![TryHackMe terminal showing whoami and echo command output](![Screenshot: whoami and echo](../screenshots/01-whoami-echo.png))
*Screenshot: Terminal proof showing my current username (tryhackme) and printing text with echo.*

### Task 2 Solved Answers
>>>>>>> origin/main
- **If we wanted to output the text "TryHackMe", what would our command be?**  
  `echo TryHackMe` (or `echo "TryHackMe"`)
- **What is the username of who you're logged in as on your deployed Linux machine?**  
  `tryhackme`

---

## Task 3: Moving Around the Filesystem (`ls`, `cd`, `pwd`, `cat`)

Without a mouse or file explorer window, you use four core commands to see what exists and move between folders. I like to think of it like walking through rooms in a building:

| Command | Plain-English Meaning | How I Use It in Practice |
| :--- | :--- | :--- |
| `ls` | **List** what is in this room | Shows files and folders right where I am standing (`ls -la` also shows hidden files). |
| `cd` | **Change Directory** (walk into a folder) | `cd folder4` moves me inside `folder4`; `cd ..` steps back one folder. |
| `pwd` | **Print Working Directory** (where am I?) | Prints the full path from `/` so I never get lost (e.g., `/home/tryhackme`). |
| `cat` | **Concatenate** (read a file's contents) | Displays the text inside a file directly in the terminal without editing it. |

**How I solved the Task 5 challenge step by step:**

1. First, I ran `ls` in my home folder to see what directories were sitting there:
   ```bash
   ls
   # access.log  folder1  folder2  folder3  folder4
   ```
2. Next, I moved into `folder4` using `cd` and confirmed my location with `pwd`:
   ```bash
   cd folder4
   pwd
   # /home/tryhackme/folder4
   ```
3. I ran `ls` again inside `folder4` to see what file was inside, then read it with `cat`:
   ```bash
   ls
   # note.txt
   cat note.txt
   # Hello World
   ```

<<<<<<< HEAD
![TryHackMe terminal showing ls, cd, pwd, and cat output inside folder4](../screenshots/02-ls-cd-pwd-cat.png)
*Screenshot: Listing directories, checking my full path with pwd, moving into folder4, and reading the note.*

### Task 3 Solved Answers
=======
![TryHackMe terminal showing ls, cd, pwd, and cat output inside folder4](![Screenshot: Linux navigation commands](../screenshots/02-ls-cd-pwd-cat.png))
*Screenshot: Listing directories, checking my full path with pwd, moving into folder4, and reading the note.*

### Task Solved Answers
>>>>>>> origin/main
- **On the Linux machine that you deploy, how many folders are there?**  
  `4` (`folder1`, `folder2`, `folder3`, `folder4`)
- **Which directory contains a file?**  
  `folder4`
- **What is the contents of this file?**  
  `Hello World`
- **Use the cd command to navigate to this file and find out the new current working directory. What is the path?**  
  `/home/tryhackme/folder4`

---

## Task 4: Letting Linux Search for You (`find` and `grep`)

Imagine a server with thousands of folders and a log file with 50,000 lines. Clicking around manually isn't realistic. That is where `find` and `grep` become essential.

### 1. `find` — Finding Files by Name
When you know a filename (or even just part of it), `find` walks through your current directory and every subfolder automatically.

**Practice examples:**
```bash
# Search for a specific file name starting from the current folder
find -name passwords.txt
# Output: ./folder1/passwords.txt

# Search for every .txt file using a wildcard (*)
find -name "*.txt"
```

### 2. `grep` — Finding Text Inside Files
While `find` looks for **file names**, `grep` looks **inside** files for matching words or patterns. This is one of the most useful commands in log analysis and CTFs.

**How I solved the Task 6 flag:**
I made sure I was back in `/home/tryhackme` (using `cd ~` or `cd ..`), then asked `grep` to scan `access.log` for anything containing `THM`:
```bash
grep "THM" access.log
```
Instead of reading hundreds of web requests by eye, `grep` jumped straight to the line containing the flag.

<<<<<<< HEAD
![TryHackMe terminal showing find -name and grep THM access.log output](../screenshots/03-find-grep-access-log.png)
=======
![TryHackMe terminal showing find -name and grep THM access.log output](![Screenshot: find and grep commands](../screenshots/03-find-grep-access-log.png))
>>>>>>> origin/main
*Screenshot: Locating passwords.txt with find and pulling the THM{ACCESS} flag out of access.log with grep.*

### Task 6 Solved Answers
- **Use grep on "access.log" to find the flag that has a prefix of "THM". What is the flag?**  
  `THM{ACCESS}`

---

## Task 5: Shell Operators (`&`, `&&`, `>`, `>>`)

The last part of the room shows how to combine commands and save output into files:

- **`&` (Background):** Runs a command in the background so you get your prompt back right away.
- **`&&` (Logical AND):** Runs the second command *only if* the first command succeeds (for example: `cd folder4 && ls`).
- **`>` (Overwrite Redirection):** Takes what a command normally prints to the screen and writes it into a file. **Careful:** if the file already has text, `>` replaces all of it.
- **`>>` (Append Redirection):** Adds the new output to the *bottom* of the file without deleting what was already there.

**Practice example I tested:**
```bash
echo "password123" > passwords
cat passwords
# password123

echo "tryhackme" >> passwords
cat passwords
# password123
# tryhackme

<<<<<<< HEAD
=======
*Screenshot: Practicing > to create/overwrite a file and >> to append a second line without erasing the first.*

---
>>>>>>> origin/main

## Quick Practice Cheat Sheet (For Review)

```bash
whoami                      # Check current logged-in user
echo "text"                 # Print text to terminal
pwd                         # Show full current folder path
ls -la                      # List all files including hidden ones
cd <folder>                 # Move into a folder (cd .. goes up one level)
cat <file>                  # Read file contents
find -name "<pattern>"      # Search directories for a matching filename
grep "<text>" <file>        # Search inside a file for matching text
echo "line 1" > file.txt    # Create or overwrite file.txt
echo "line 2" >> file.txt   # Append line 2 to file.txt
```
