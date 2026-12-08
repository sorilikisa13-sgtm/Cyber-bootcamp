
# pwn.college – Linux Luminarium: Commands and Piping

**Prepared by:** Sori Likisa  
**Platform:** [pwn.college](https://pwn.college/)  
**Learning Path:** Linux Luminarium

## 1. Introduction

In this assignment, I studied two modules from pwn.college Linux Luminarium: **Comprehending Commands** and **Practicing Piping**.

These modules explain how to execute Linux commands, work with files, search for information, and control how commands receive and send data.

## 2. Comprehending Commands

This module introduces useful Linux commands and explains how commands work with arguments and file paths.

### 2.1 The `cat` Command

The `cat` command is used to read file contents and combine multiple files.

Example:

```bash
cat /path/to/file
```

To display multiple files:

```bash
cat myfile yourfile
```

**What I learned:** I can use `cat` to read files directly from the terminal.

**Practice Screenshot:**

![Screenshot: cat command](../screenshots/pwn-01-cat-command.png)

### 2.2 Absolute Paths

An absolute path specifies the complete location of a file, starting from the root directory `/`.

Example:

```bash
cat /flag
```

**What I learned:** I can access a file using its full path without depending on my current directory.

**Practice Screenshot:**

![Screenshot: absolute path](../screenshots/pwn-02-absolute-path.png)

### 2.3 Searching with `grep`

The `grep` command searches a file for lines containing a specific string.

Example:

```bash
grep SEARCH_STRING /path/to/file
```

**What I learned:** `grep` helps find specific information in large files without reading every line.

**Practice Screenshot:**

![Screenshot: grep command](../screenshots/pwn-03-grep-command.png)

### 2.4 Comparing Files with `diff`

The `diff` command compares two files line by line and displays their differences.

Example:

```bash
diff file1 file2
```

**What I learned:** I can use `diff` to identify changes between two files.

**Practice Screenshot:**

![Screenshot: diff command](../screenshots/pwn-04-diff-command.png)

## 3. Practicing Piping

This module explains how Linux processes communicate through standard input, standard output, and standard error. It also introduces input and output redirection.

### 3.1 Standard Input, Output, and Error

Linux processes use three standard communication channels:

| Channel | File Descriptor | Purpose |
|---|---:|---|
| stdin | 0 | Receives input |
| stdout | 1 | Produces normal output |
| stderr | 2 | Produces error messages |

**Practice Screenshot:**

![Screenshot: standard input output and error](../screenshots/pwn-05-standard-streams.png)

### 3.2 Redirecting Output (`>`)

The `>` operator redirects standard output into a file.

Example from the module:

```bash
echo hi > asdf
cat asdf
```

Output:

```text
hi
```

This saves the output of `echo` in the file `asdf`.

**Practice Screenshot:**

![Screenshot: output redirection](../screenshots/pwn-06-output-redirection.png)

### 3.3 Appending Output (`>>`)

The `>>` operator adds output to the end of an existing file instead of replacing its contents.

Example:

```bash
echo pwn > outfile
echo college >> outfile
cat outfile
```

Output:

```text
pwn
college
```

**Practice Screenshot:**

![Screenshot: appending output](../screenshots/pwn-07-append-output.png)

### 3.4 Redirecting Errors (`2>`)

The `2>` operator redirects standard error (file descriptor 2) into a file.

Example:

```bash
some_command 2> errors.log
```

This saves error messages in `errors.log`.

**Practice Screenshot:**

![Screenshot: error redirection](../screenshots/pwn-08-error-redirection.png)

### 3.5 Redirecting Input (`<`)

The `<` operator allows a command to receive input from a file.

Example from the module:

```bash
echo yo > message
rev < message
```

Output:

```text
oy
```

**Practice Screenshot:**

![Screenshot: input redirection](../screenshots/pwn-09-input-redirection.png)

### 3.6 Using Pipes (`|`)

The pipe operator connects the standard output of one command to the standard input of another command.

Example from the module:

```bash
echo yes-yes | grep yes
```

Output:

```text
yes-yes
```

**What I learned:** Pipes allow commands to work together and process information directly without first saving it to a file.

**Practice Screenshot:**

![Screenshot: piping with grep](../screenshots/pwn-10-piping-grep.png)

## 4. Important Concepts Learned

| Concept | What I learned |
|---|---|
| `cat` | Reading and combining files |
| Absolute paths | Accessing files through their full locations |
| `grep` | Searching for specific text |
| `diff` | Comparing file contents |
| `stdin` | Receiving input |
| `stdout` | Producing normal output |
| `stderr` | Producing error messages |
| `>` | Redirecting output |
| `>>` | Appending output |
| `2>` | Redirecting errors |
| `<` | Redirecting input |
| `|` | Connecting commands |

## 5. Conclusion

Through these two Linux Luminarium modules, I learned how to use important Linux commands, access files through absolute paths, search and compare file contents, and manage communication between Linux processes.

I also understood how redirection and pipes make command-line operations more flexible and efficient. These concepts provide an important foundation for my continued Linux and cybersecurity studies.

## 6. Official References

- [Comprehending Commands – pwn.college](https://pwn.college/linux-luminarium/commands/)
- [Practicing Piping – pwn.college](https://pwn.college/linux-luminarium/piping/)
