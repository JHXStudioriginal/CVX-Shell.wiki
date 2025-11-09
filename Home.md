# CVX Shell

CVX is a simple, lightweight shell written in C, perfect for tinkering, learning, or just messing around in your terminal.

---

## Key Features

- Fast and lightweight command execution
- Supports **pipes (`|`)**, **redirections (`<`, `>`, `>>`, `<<`)**, **logical AND (`&&`)**, **history expansion (`!!`, `!N`, `!-N`)**, and escape sequences in `echo`
- Modular design makes it easy to extend
- Supports **aliases** and simple **scripting**
- Works smoothly on most Linux environments
- Built-in safety: max 16 commands per pipeline

---

## Built-in Commands

CVX comes with a handful of essential built-in commands:

| Command | Description |
|---------|-------------|
| `cd` | Change the current working directory (`cd ~`, `cd /tmp`, etc.) |
| `pwd` | Show the current working directory (`-L` logical, `-P` physical, `--help`) |
| `help` | Show all available built-in commands |
| `history` | Show the list of executed commands |
| `!!` | Repeat the last command from history |
| `echo [args]` | Print arguments, supports environment variables (`$HOME`) and escape sequences (`\n`, `\t`, `\xHH`, etc.) |
| `export VAR=value` | Set environment variables |
| `ls` | Lists files, automatically adds `--color=auto` |
| `cvx --version` | Display CVX Shell version |
| `cvx -version` | Alternative version display |
| `cvx -v` | Another alternative version display |

---

### Notes

- Pipelines support up to 16 commands. Beyond that, CVX will refuse to run the pipeline.
- `cvx -l` loads `/etc/profile` and `~/.profile`. Be careful not to overwrite important files.
- Fast, tiny C implementation with [linenoise](https://github.com/antirez/linenoise) for line editing.

---

### Technical Details
- Written in **99% C, 1% Makefile**
- Binary size: **~99 KB** (smaller than dash!)
- No external dependencies – only links against `libc`

---

### For configuration and advanced usage, see the [Configuration page](https://github.com/JHXStudioriginal/CVX-Shell/wiki/Configuration).

---

#### License

###### CVX Shell is free software, released under GNU GPL v3.0.  
###### Includes [linenoise](https://github.com/antirez/linenoise) by antirez (BSD 2-Clause License).