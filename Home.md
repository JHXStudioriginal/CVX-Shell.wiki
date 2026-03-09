# CVX Shell

**CVX**, or rather **Compact Virtual eXecutor**, is a lightweight POSIX-style shell written in C, focused on fast and efficient command execution.

---

## Key Features

- Fast and lightweight command execution
- Supports **pipes (`|`)**, **redirections (`<`, `>`, `>>`, `<<`)**, logical **AND (`&&`)**, logical **OR (`||`)**
- Job control support:
  - Background execution (`&`)
  - Stopped jobs (`Ctrl+Z`)
  - Foreground and background job control (`fg`, `bg`)
- Command history and escape sequences in `echo`
- Modular design makes it easy to extend
- Supports **aliases** and simple **scripting**
- Works smoothly on most Linux environments
- Built-in safety: max 16 commands per pipeline

---

## Built-in Commands

CVX comes with a set of essential built-in commands:

| Command | Description |
|---------|-------------|
| `cd` | Change the current working directory (`cd ~`, `cd /tmp`, etc.) |
| `pwd` | Show the current working directory (`-L` logical, `-P` physical, `--help`) |
| `help` | Show all available built-in commands |
| `history` | Show the list of executed commands |
| `echo [args]` | Print arguments, supports environment variables (`$HOME`) and escape sequences |
| `export VAR=value` | Set environment variables |
| `ls` | Lists files, automatically adds `--color=auto` |
| `jobs` | List active background and stopped jobs |
| `fg [job]` | Resume a job in the foreground |
| `bg [job]` | Resume a stopped job in the background |
| `exit` | Exit the CVX shell |
| `cvx --version` | Display CVX Shell version |
| `cvx -version` | Alternative version display |
| `cvx -v` | Another alternative version display |

---

## Job Control

CVX includes a POSIX-style job control system similar to traditional Unix shells.

- Run a command in the background:
`sleep 10 &`
- Suspend running jobs with `Ctrl+Z`
- List jobs:
`jobs`
- Resume jobs:
`fg %1`
`bg %1`

Job control works with simple commands and partially with pipelines and background pipelines.

---

### Notes

- Pipelines support up to **16 commands**. Beyond that, CVX will refuse to run the pipeline.
- `cvx -l` loads `/etc/profile` and `~/.profile`.
- Job control relies on proper process group and terminal handling.
- Fast, tiny C implementation with [linenoise](https://github.com/antirez/linenoise) for line editing.

---

### Technical Details

- Written in **100% C**
- Binary size: **~70 KB**
- No external dependencies – only links against `libc` and `libm`

---

### For configuration and advanced usage, see the [Configuration page](https://github.com/JHXStudioriginal/CVX-Shell/wiki/Configuration).

---

#### License

###### CVX Shell is free software, released under Elasna Open Source License V3.  
###### Includes [linenoise](https://github.com/antirez/linenoise) by antirez (BSD 2-Clause License).
