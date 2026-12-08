# linux-fundamentals-and-pwn-dojos

**Author:** Sori Likisa (`github.com/sorilikisa13-sgtm`)  
**Program:** Cybersecurity Bootcamp · Linux Assignment  
**Focus:** Linux Command-Line Foundations & Hands-On Security Labs  

This repository documents what I learned and practiced while completing our cybersecurity bootcamp assignment across two hands-on training platforms:

1. **TryHackMe — Linux Fundamentals Part 1**: [https://tryhackme.com/room/linuxfundamentalspart1](https://tryhackme.com/room/linuxfundamentalspart1)
2. **pwn.college — Dojos Curriculum**: [https://pwn.college/dojos](https://pwn.college/dojos)

Rather than just listing answers, I wrote the TryHackMe notes in my own words so anyone else starting Linux can follow along, practice the exact commands, and verify the output with my lab screenshots.

---

## Repository Structure

```text
linux-fundamentals-and-pwn-dojos/
├── README.md
├── tryhackme/
│   └── linux-fundamentals-part1.md    # My walkthrough, explanations, and solved room tasks
├── pwn-college/
│   └── dojos-overview.md              # Full guide to pwn.college Dojos, modules, and belts
└── screenshots/
    ├── 01-whoami-echo.png             # Task 4 screenshot
    ├── 02-ls-cd-pwd-cat.png           # Task 5 screenshot
    ├── 03-find-grep-access-log.png    # Task 6 screenshot
    └── 04-shell-operators.png         # Task 7 screenshot
``

`# pwn.college screenshots


- `pwn-01-cat-command.png`
- `pwn-02-absolute-path.png`
- `pwn-03-grep-command.png`
- `pwn-04-diff-command.png`
- `pwn-05-standard-streams.png`
- `pwn-06-output-redirection.png`
- `pwn-07-append-output.png`
- `pwn-08-error-redirection.png`
- `pwn-09-input-redirection.png`
- `pwn-10-piping-grep.png`

---

## Quick Summary of What I Practiced

| Platform | Topic Covered | Key Skills & Commands | Document |
| :--- | :--- | :--- | :--- |
| **TryHackMe** | Linux Fundamentals Part 1 | `whoami`, `echo`, `ls`, `cd`, `pwd`, `cat`, `find`, `grep`, `&`, `&&`, `>`, `>>` | [Read Walkthrough](./tryhackme/linux-fundamentals-part1.md) |
| **pwn.college** | Dojos & Belt Progression | Linux Luminarium, Computing 101, Program Security, System Security, Exploitation | [Read Dojo Guide](./pwn-college/dojos-overview.md) |

---

## Key Takeaways

- **Start with small commands and read what they actually return:** Understanding *where* you are (`pwd`) and *who* you are (`whoami`) stops half of beginner terminal mistakes before they happen.
- **Let the machine search for you:** Using `find` for filenames and `grep` for text inside logs saves huge amounts of time during investigations.
- **Hands-on repetition matters:** Both TryHackMe and pwn.college force you to run real commands inside live Linux environments instead of memorizing slides.
