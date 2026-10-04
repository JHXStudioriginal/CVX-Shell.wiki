# CVX Shell

**CVX**, or rather **Compact Virtual eXecutor**, is a lightweight POSIX-style shell written in C, focused on fast and efficient command execution.

---

## Key Features

- **Fast and lightweight** command execution.
- Supports **Pipes (`|`)**, **Redirections (`>`, `>>`, `<`, `<<` heredoc)**.
- Logical operators: **AND (`&&`)** and **OR (`||`)**.
- **Control Flow**:
  - **Conditional statements** (`if`/`else`).
  - **Loops**: `for`, `while`, and `until`.
  - Loop control using `break` and `continue`.
  - Block definition using the null command (`:`).
- **Job Control** support:
  - Background execution (`&`).
  - Stopped jobs (`Ctrl+Z`).
  - Foreground and background job control (`fg`, `bg`).
- **Advanced Features**:
  - **Functions**: Define and manage your own shell functions.
  - **Execution**: Dynamic command execution via `exec`.
  - **Quoting**: Proper handling of arguments with spaces using quotes.
  - **Globbing**: File pattern matching (e.g., `*.c`, `?`).
- Command history and escape sequences in `echo`.
- Modular design and easy to extend.
- Built-in safety: maximum of 16 commands per pipeline.

---

## Built-in Commands

CVX comes with a set of essential built-in commands:

| Command | Description |
|---------|-------------|
| `cd` | Change the current working directory (supports `~`). |
| `pwd` | Show the current working directory (`-L` logical, `-P` physical, `--help`). |
| `help` | Show all available built-in commands. |
| `history` | Show the list of executed commands. |
| `ls` | Lists files, automatically adds `--color=auto`. |
| `echo` | Print arguments, supports environment variables and escape sequences. |
| `export` | Set environment variables (`VAR=value`). |
| `alias` | Create an alias (`alias name-command`). |
| `unalias` | Remove a specified alias. |
| `functions` | List all defined shell functions. |
| `delfunc` | Delete a specified function. |
| `jobs` | List active background and stopped jobs. |
| `fg [job]` | Resume a job in the foreground. |
| `bg [job]` | Resume a stopped job in the background. |
| `break [n]` | Exit from within a for, while, or until loop. |
| `continue [n]` | Resume the next iteration of an enclosing loop. |
| `:` | Null command (returns 0 exit status). |
| `exec [cmd]` | Replace the shell with the specified command. |
| `exit` | Exit the CVX shell. |

---

### Startup Arguments:
- `cvx --version` / `-v`: Display shell version.
- `cvx -c "<command>"`: Run a command and exit.
- `cvx -l`: Load `/etc/profile` and `~/.profile`.

---

## Job Control

CVX includes a POSIX-style job control system:

- Run a command in the background:
  `sleep 10 &`
- Suspend running jobs with `Ctrl+Z`.
- List jobs:
  `jobs`
- Resume jobs:
  `fg`
  `bg`

---

## Configuration

Custom settings can be managed via `/etc/cvx.conf` and `~/.cvx.conf`, including:
- Custom prompt string.
- Startup directory.
- History toggle.

See the [Configuration page](https://github.com/JHXStudioriginal/CVX-Shell/wiki/Configuration) for more details.

---

## Technical Details

- **Language**: Written in 100% C.
- **Binary Size**: ~90 KB.
- **Dependencies**: Only links against `libc`.
- **Line Editing**: Powered by [linenoise](https://github.com/antirez/linenoise).

---

#### License

CVX Shell is software, released under the **Elasna Open Source License V3**.  
Includes [linenoise](https://github.com/antirez/linenoise) by antirez (BSD 2-Clause License).