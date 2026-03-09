## Configuration
CVX Shell allows custom aliases and other prompt customizations.
* Configuration files: /etc/cvx.conf and ~/.cvx.conf

### 1. Aliases:
   You can add your own aliases using this line:

   `ALIAS="name-command"`

   #### Example alias:
   `ALIAS="ll-ls -l"`

   #### NOTE:
   * You can have a maximum of 64 aliases.
   * Each alias must be on a separate line.

### 2. Custom prompts:
   #### Default prompt:
   `PROMPT=default`
   #### Own prompts:
   CVX Shell allows users to fully customize their command prompt using the `PROMPT` environment variable. You can define any string as your prompt, including dynamic values that update automatically.
   #### Setting a Custom Prompt:
   To set a basic prompt, simply assign a string to the `PROMPT` variable:
   `PROMPT="..."`
   #### Using Dynamic Variables:
   CVX Shell supports dynamic variables such as $USER and $HOST to include system information in your prompt:

  `PROMPT="[$USER@$HOST] cvx> "`

  #### Example output:

  `[user@mycomputer] cvx> `

#### Using Escape Sequences:
You can also include escape sequences for formatting or special effects:

| Sequence | Description |
|-----------|-------------|
| `\n` | New line |
| `\t` | Tab |
| `\r` | Carriage return |
| `\a` | Bell sound |
| `\v` | Vertical tab |
| `\\` | Backslash |
| `\"` | Double quote |
| `\$` | Literal dollar sign |
| `\xHH` | Hex byte |

   #### NOTE:
   * We do not recommend using the formatting options listed above for colors, as they may cause glitches. Anyone choosing to use them does so at their own risk.

### 3. History:
  CVX Shell allows you to enable or disable command history, so you can keep track of previously executed commands or turn it off for a cleaner session.

  #### Enabling Command History:
  `HISTORY=true`
  #### Disabling Command History:
  `HISTORY=false`

### 4. Starting Directory:
  CVX Shell allows you to specify a custom starting directory for your sessions using the `STARTDIR` environment variable. This is useful if you want CVX Shell to open in a specific folder every time you launch it.
  #### Setting a Custom Starting Directory:
  Assign the desired directory path to the `STARTDIR` variable:
  `STARTDIR="/usr"`

  When CVX Shell starts, it will automatically change to this directory:
  `/usr`
#### NOTE
  * Make sure the specified directory exists, otherwise CVX Shell will default to the current user's home directory.

---

### For installation instructions see the [Installation page](https://github.com/JHXStudioriginal/CVX-Shell/wiki/Installation).

---