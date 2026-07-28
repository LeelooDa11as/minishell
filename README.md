# Minishell · `eggshell`

### A compact Unix shell implemented in C

[![C](https://img.shields.io/badge/C-language-A8B9CC?logo=c&logoColor=white)](https://en.wikipedia.org/wiki/C_(programming_language))
![Shell](https://img.shields.io/badge/shell-Bash--inspired-informational?logo=gnubash&logoColor=white)
![Execution](https://img.shields.io/badge/execution-fork%20%2B%20execve-success)
![I/O](https://img.shields.io/badge/I%2FO-pipes%20%26%20redirections-blueviolet)
![Platform](https://img.shields.io/badge/platform-POSIX-lightgrey)
![42 Project](https://img.shields.io/badge/42-minishell-000000)

A Bash-inspired command interpreter featuring command history, environment expansion, pipes, redirections, heredocs, built-ins, process creation, and signal handling.

```text
eggshell~$
```

## Authors

This project was developed as a team by:

* [Kate](https://github.com/LeelooDa11as)
* [Izar Magnelli](https://github.com/outsiderice)

We collaborated on the shell architecture, parsing, built-in commands, process execution, pipes, redirections, heredocs, signal handling, testing, and debugging.

---

## About

**Minishell** is an educational Unix shell written in C as part of the 42 curriculum.

The project recreates a focused subset of Bash behavior while exploring core operating-system concepts:

- lexical analysis and parsing
- environment-variable management
- process creation with `fork()`
- program execution with `execve()`
- inter-process communication through pipes
- file-descriptor duplication and redirection
- interactive input with GNU Readline
- signal handling
- exit-status propagation
- dynamic-memory management

The interactive prompt used by the program is:

```text
eggshell~$
```

## Processing pipeline

```mermaid
flowchart LR
    A[Readline input] --> B[Quote validation]
    B --> C[Tokenizer]
    C --> D[Syntax checks]
    D --> E[Variable and quote expansion]
    E --> F[Argument preparation]
    F --> G[Heredoc and redirections]
    G --> H{Command type}
    H -->|Standalone built-in| I[Execute in parent process]
    H -->|External command or pipeline| J[Fork child processes]
    J --> K[Connect pipes and file descriptors]
    K --> L[Resolve PATH]
    L --> M[execve]
    I --> N[Update exit status]
    M --> N
    N --> A
```

## Features

| Area | Supported behavior |
|---|---|
| Interactive prompt | Input through GNU Readline |
| History | Commands are added to Readline history |
| External commands | Resolution through the `PATH` environment variable |
| Absolute/relative paths | Direct execution through `execve()` |
| Pipes | Multi-command pipelines using `\|` |
| Input redirection | `< file` |
| Output redirection | `> file` |
| Append redirection | `>> file` |
| Heredoc | `<< delimiter` |
| Environment expansion | `$VARIABLE` |
| Exit-status expansion | `$?` |
| Quotes | Single and double quotes |
| Built-ins | `echo`, `cd`, `pwd`, `export`, `unset`, `env`, `exit` |
| Signals | Interactive and heredoc-specific signal handling |
| Shell level | Maintains and increments `SHLVL` |
| Development checks | AddressSanitizer enabled during linking |

## Built-in commands

| Command | Description |
|---|---|
| `echo` | Prints its arguments; supports one or more valid `-n` options |
| `cd` | Changes the working directory and updates `PWD` and `OLDPWD` |
| `pwd` | Prints the current working directory |
| `export` | Adds, updates, or displays exported environment variables |
| `unset` | Removes environment variables |
| `env` | Displays the current environment |
| `exit` | Exits the shell with optional numeric status handling |

Examples:

```bash
echo "Hello, $USER"
echo -n "No trailing newline"
pwd
cd ..
cd -
export PROJECT=minishell
echo "$PROJECT"
unset PROJECT
env
exit
```

## Shell syntax

### Commands and arguments

```bash
ls -la
printf "hello\n"
grep minishell Makefile
```

### Environment-variable expansion

```bash
echo "$HOME"
echo "$USER"
echo "Previous status: $?"
```

Single quotes preserve literal content:

```bash
echo '$HOME'
```

Double quotes allow variable expansion:

```bash
echo "$HOME"
```

### Pipes

```bash
ls -la | grep ".c"
cat Makefile | grep SRC | wc -l
env | sort | head
```

### Redirections

```bash
echo "hello" > output.txt
echo "another line" >> output.txt
cat < output.txt
cat < output.txt | grep hello > matches.txt
```

### Heredoc

```bash
cat << EOF
hello
$USER
EOF
```

An unquoted heredoc delimiter allows environment-variable expansion. Quoting the delimiter suppresses expansion:

```bash
cat << 'EOF'
$USER remains literal
EOF
```

## Architecture

The shell separates state, parsing, and execution into several core structures:

| Structure | Responsibility |
|---|---|
| `t_ms` | Global shell state, environment, tokens, commands, pipes, PIDs, paths, and exit status |
| `t_tokens` | Linked list of lexical tokens |
| `t_args` | Parsed command nodes containing arguments and redirection state |
| `t_env` | Linked-list representation of environment variables |

### Execution model

A standalone built-in is executed in the parent shell when its state changes must persist, such as `cd`, `export`, or `unset`.

External commands and commands participating in pipelines are executed in child processes:

```mermaid
sequenceDiagram
    participant U as User
    participant S as Minishell
    participant C as Child process
    participant P as External program

    U->>S: enter command
    S->>S: tokenize, parse, expand
    alt standalone built-in
        S->>S: execute built-in
        S->>S: update shell state
    else external command or pipeline
        S->>C: fork()
        C->>C: configure pipes/redirections
        C->>P: execve()
        P-->>S: exit status
    end
    S-->>U: display next prompt
```

## Requirements

The project targets a Unix-like POSIX environment.

Required tools and libraries:

- `cc` or another C compiler
- `make`
- GNU Readline
- a termcap-compatible library
- standard POSIX process, signal, and file-descriptor APIs

On Debian or Ubuntu, the required packages are commonly installed with:

```bash
sudo apt update
sudo apt install build-essential libreadline-dev libncurses-dev
```

The repository contains its own `libft` implementation, which is built automatically by the main Makefile.

> [!IMPORTANT]
> The current Makefile links against the system `readline` and `termcap` libraries. Library package names and linker paths may differ on macOS or other Unix-like systems.

## Build

Clone the repository:

```bash
git clone https://github.com/LeelooDa11as/minishell.git
cd minishell
```

Compile:

```bash
make
```

This creates:

```text
minishell
```

Available Makefile targets:

```bash
make          # Build the executable
make clean    # Remove object and dependency files
make fclean   # Remove build files and the executable
make re       # Rebuild from scratch
```

The current build uses:

```text
-Wall -Wextra -Werror -g
```

AddressSanitizer is also enabled during the final link step.

## Run

```bash
./minishell
```

The program does not accept command-line arguments. Once launched, it displays:

```text
eggshell~$
```

Example session:

```text
eggshell~$ echo "Hello, $USER"
Hello, leeloo
eggshell~$ export PROJECT=minishell
eggshell~$ echo "$PROJECT"
minishell
eggshell~$ printf "alpha\nbeta\nalpha\n" | grep alpha | wc -l
2
eggshell~$ echo "saved output" > result.txt
eggshell~$ cat result.txt
saved output
eggshell~$ exit
exit
```

## Signal behavior

| Input | Interactive behavior |
|---|---|
| `Ctrl-C` | Clears the current input and redraws the prompt |
| `Ctrl-\` | Ignored while waiting at the prompt |
| `Ctrl-D` | Exits when Readline reaches end-of-file |
| `Ctrl-C` in heredoc | Interrupts heredoc input with status `130` |

Signal handling is adjusted depending on whether the shell is waiting for user input, executing commands, or reading a heredoc.

## Repository structure

```text
.
├── Makefile
├── inc/
│   └── minishell.h
├── lib/
│   ├── libft/
│   └── readline/
└── src/
    ├── main.c
    ├── signals.c
    ├── get_input.c
    ├── error.c
    ├── free.c
    ├── env_handler.c
    ├── env2.c
    ├── env_utils.c
    ├── prep_execution.c
    ├── prep_utils.c
    ├── execution.c
    ├── exec_1.c
    ├── exec_path.c
    ├── exec_utils.c
    ├── heredoc.c
    ├── heredoc_expansion.c
    ├── open.c
    ├── parsing/
    │   ├── check_quotes.c
    │   ├── tokenize.c
    │   ├── token_utils.c
    │   ├── tokens_lst_utils.c
    │   ├── parser.c
    │   ├── expand.c
    │   └── expand_utils.c
    └── builtins/
        ├── handle_builtins.c
        ├── builtins_utils.c
        ├── echo.c
        ├── cd.c
        ├── pwd.c
        ├── env.c
        ├── export.c
        ├── export_utils.c
        ├── unset.c
        └── exit.c
```

## Main modules

### Input and signals

`get_input.c` wraps GNU Readline, stores command history, and handles end-of-file.  
`signals.c` defines separate behavior for the normal prompt and heredoc input.

### Tokenization and parsing

The parser:

1. validates quote pairing
2. separates words, pipes, and redirection operators
3. validates pipe and redirection placement
4. classifies heredoc delimiters
5. expands variables and removes quote delimiters

### Environment management

Environment variables are converted from `envp` into a linked list. Built-ins and expansion routines read and update this internal representation.

### Execution

The executor:

1. converts parsed tokens into command nodes
2. opens redirection targets
3. prepares heredocs
4. allocates pipes and PID storage
5. runs standalone built-ins in the shell process
6. forks other commands
7. connects file descriptors with `dup2()`
8. resolves executables through `PATH`
9. calls `execve()`
10. collects child exit statuses with `waitpid()`

## Suggested manual tests

### Built-ins

```bash
echo hello
echo -nnn hello
pwd
cd /tmp
cd -
export TEST=value
echo "$TEST"
unset TEST
env
exit 42
```

### Expansion and quoting

```bash
echo '$USER'
echo "$USER"
echo $USER
false
echo $?
echo "prefix-$HOME-suffix"
```

### Pipes

```bash
echo "one two three" | wc -w
cat Makefile | grep ".c" | wc -l
env | grep PATH
```

### Redirections

```bash
echo first > test.txt
echo second >> test.txt
cat < test.txt
cat < test.txt | wc -l > count.txt
```

### Heredoc

```bash
cat << EOF
hello $USER
EOF
```

```bash
cat << 'EOF'
hello $USER
EOF
```

### Error handling

```bash
|
echo hello |
cat <
command_that_does_not_exist
cd /path/that/does/not/exist
```

## Scope and limitations

This implementation focuses on the required Minishell feature set rather than complete Bash emulation.

Before using it outside an educational context, consider:

- expanding automated integration tests
- auditing all malformed-input edge cases
- checking behavior against multiple shells
- reviewing platform-specific Readline and termcap linking
- disabling AddressSanitizer for release builds
- adding continuous integration
- documenting any intentionally unsupported Bash syntax


## Acknowledgements

To Developed as part of the **42 Minishell project**, with emphasis on Unix processes, shell parsing, file descriptors, signals, and environment management.
