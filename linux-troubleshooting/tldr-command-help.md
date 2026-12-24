# tldr and Command Help - When You Forget the Flag

How to find any flag, any command, and any built-in option on Linux. Verified on RHEL 10.3, Alma 10.3, and WSL2 Alma 9.9.

📺 Playlist: [Linux Troubleshooting Series](https://youtube.com/@SysTelligence)

---

## 1. The Interview Moment

- You know the command. You forgot the flag.
- Do not freeze. Do not guess. Run the workflow.
- **Rule:** You do not need the flag memorized. You need the workflow memorized.

---

## 2. Help First, the Short Path

```bash
ls --help | head -15
# Usage: ls [OPTION]... [FILE]...
# -a, --all
# -A, --almost-all
# --author
# --block-size=SIZE
# -B, --ignore-backups
# -c

help cd | head -10
# cd: cd [-L|[-P [-e]] [-@]] [dir]
# Change the shell working directory.
# -L  force symbolic links to be followed
# -P  use the physical directory structure

Rule: Every command with --help gives the flags in one screen. Shell built-ins use help instead.

3. Man, the Full Reference

man ls | head -20
# LS(1) User Commands LS(1)
# NAME: ls - list directory contents
# SYNOPSIS: ls [OPTION]... [FILE]...
# DESCRIPTION: List information about the FILEs...
# -a, --all
# -A, --almost-all

Rule: The SYNOPSIS section tells you the order of arguments before you read anything else.

4. The Discovery Path (apropos)

apropos "list directory"
# dir (1)   - list directory contents
# ls (1)    - list directory contents
# vdir (1)  - list directory contents

man -k compress | head -10
# bunzip2 (1)  - a block-sorting file compressor
# bzcat (1)    - decompresses files to stdout
# bzip2 (1)    - a block-sorting file compressor

Rule: You do not know the command name. You know what it does. apropos searches the descriptions.

5. What Am I Actually Calling

type ls
# ls is aliased to 'ls --color=auto'

command -v ls
# alias ls='ls --color=auto'

which ls
# /usr/bin/ls

Rule: type and command -v tell you the truth. which only shows the binary. It misses aliases.

6. The tldr Package

which tldr
# /usr/bin/tldr

tldr --version
# tldr 3.3.0 (Client Specification 2.2)

Rule: Same version 3.3.0 on RHEL 10.3, Alma 10.3, and WSL2 Alma 9.9.

7. The tldr Output for tar

tldr tar
# tar
# Archiving utility.
# Often combined with a compression method, such as gzip or bzip2.
# - [c]reate an archive and write it to a [f]ile:
#   tar cf path/to/target.tar path/to/file1 path/to/file2 ...
# - [c]reate a g[z]ipped archive and write it to a [f]ile:
#   tar czf path/to/target.tar.gz path/to/file1 path/to/file2 ...
# - E[x]tract a (compressed) archive [f]ile into the current directory [v]erbosely:
#   tar xvf path/to/source.tar.ext
# - Lis[t] the contents of a tar [f]ile [v]erbosely:
#   tar tvf path/to/source.tar
# - E[x]tract files matching a pattern from an archive [f]ile:
#   tar xf path/to/source.tar --wildcards "*.html"

Rule: tldr gives the five flags you actually use. The man page gives you four hundred lines.

8. The Shell Built-In Help

help cd | head -10
# cd: cd [-L|[-P [-e]] [-@]] [dir]
# Change the shell working directory.
# -L  force symbolic links to be followed
# -P  use the physical directory structure
# -e  if the -P option is supplied, exit with a non-zero status

Rule: Built-in shell commands do not have man pages. help is the only place the flags are documented.

9. The Four Tools Compared
Tool	Output	Best For
ls --help	One screen	Flags only
man ls	Full manual	Description, examples, exit codes
tldr tar	Community cheatsheet	Five real examples
help cd	Shell built-in	Only place for built-in flags
10. The Interview Answer
Say what you are doing. "I am checking the flags."

Run the tool. ls --help or tldr tar.

Read the flag out loud.

Explain what the flag does.

Apply it. Show the result.

Rule: You do not need the flag memorized. You need the workflow memorized.

11. The Forbidden Answer
Do not say "I do not know" and stop.

Say "I do not remember the flag. Let me check the help."

Then run the command, read the flag, apply it.

Rule: The interviewer watches how you recover, not whether you already know.

12. Reference Card
Section	Commands
Quick help	ls --help · help cd · --help works on most commands · help only for shell built-ins
Full manual	man ls · NAME · SYNOPSIS · DESCRIPTION
Discovery	apropos "list directory" · man -k compress · apropos searches descriptions · returned dir, ls, vdir
Command type	type ls returns aliased · command -v ls · which ls returns /usr/bin/ls · which misses aliases
Modern shortcut	tldr --version returns 3.3.0 · tldr tar returns five examples · same version on RHEL, Alma, WSL2
Disclaimer
Verified on RHEL 10.3, Alma 10.3, and WSL2 Alma 9.9. The tldr version was 3.3.0 on all three. Always verify the tool is installed before you rely on it.
