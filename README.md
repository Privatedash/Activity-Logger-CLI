
# Activity Logger CLI

A dead-simple, ultra-lightweight activity logger for your Linux terminal. It allows you to log your tasks in-line with plain text, automatically timestamps them, and lets you list or filter them by date. No heavy dependencies, no quotes required.

## Features
- **In-line logging:** Add a log instantly without wrapping text in quotes.
- **Automatic timestamping:** Appends the exact date and time to every entry.
- **Simple listing:** View all your logged activities chronologically.
- **Date filtering:** Quickly look up logs from a specific day or time.

---

## Installation & Setup

Choose the instructions matching your terminal shell (`fish` or `bash`/`zsh`).

### 1. Fish Shell
Run this single command in your terminal to create and automatically save the function globally:

```fish
function logger
    set -l log_file "$HOME/.local_activity.log"
    
    if test "$argv[1]" = "list"
        cat "$log_file" 2>/dev/null; or echo "No logs found yet."
    else if test "$argv[1]" = "-d"
        set -l search_date "$argv[2..-1]"
        grep --color=never "$search_date" "$log_file" 2>/dev/null; or echo "No logs found for $search_date."
    else
        echo "$argv - $(date +"%b %d  %I:%M %p")" >> "$log_file"
    end
end; funcsave logger

```

### 2. Bash / Zsh

Append the function to your configuration file (`.bashrc` or `.zshrc`) and reload your terminal layout:

```bash
# Append the function to .bashrc (Change to ~/.zshrc if using Zsh)
echo 'logger() {
    local log_file="$HOME/.local_activity.log"
    if [ "$1" = "list" ]; then
        cat "$log_file" 2>/dev/null || echo "No logs found yet."
    elif [ "$1" = "-d" ]; then
        shift
        grep --color=never "$*" "$log_file" 2>/dev/null || echo "No logs found for $*."
    else
        echo "$* - $(date +"%b %d  %I:%M %p")" >> "$log_file"
    fi
}' >> ~/.bashrc

# Reload your configuration
source ~/.bashrc

```

---

## Usage

### Add a log

Simply type `logger` followed by your message. Spaces are handled natively; quotes are optional.

```bash
logger worked on service line slip code cleanup
logger clarified doubts of Arya related to User Role

```

### List all logs

To see your entire chronological log history:

```bash
logger list

```

### Filter logs by date

To view tasks logged on a specific day, use the `-d` flag followed by the date pattern:

```bash
logger -d May 26

```

**Output Example:**

```text
granded salestracker access to Ajidesh - May 26  10:57 AM
Worked on 4933 Service line split - coding and migration handling - May 26  10:59 AM
clarified doubts with Sandra related to 4933 service line split - May 26  11:10 AM

```

---

## Storage

All your entries are cleanly stored inside a single plain text file located at:

`~/.local_activity.log`
