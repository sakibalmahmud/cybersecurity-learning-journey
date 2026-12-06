# Linux Shells

**Platform:** TryHackMe  
**Room:** Linux Shells  
**Link:** https://tryhackme.com/room/linuxshells

## Introduction

A Linux Shell is a command-line interpreter that allows users to communicate with the Linux operating system by typing commands.

### 1. How Does a Shell Work?

The basic process is:

1. **User:** Enters a command.
2. **Shell:** Interprets the command.
3. **Linux Kernel:** Performs the requested operation.
4. **Shell:** Displays the output to the user.

To see which shell we are currently using:

```bash
echo $SHELL
```

To see the available shells:

```bash
cat /etc/shells
```

### 2. Shell vs Terminal vs Kernel

These three terms are different:

| Component | Function |
|---|---|
| Terminal | Provides the interface where you type commands. |
| Shell | Interprets and executes commands. |
| Kernel | Core of the operating system; manages hardware and system resources. |

### 3. Popular Linux Shells

| Shell | Description |
|---|---|
| Bash | Bourne Again Shell; widely used in Linux. |
| Zsh | Advanced shell with customization features. |
| Fish | User-friendly shell with helpful suggestions. |
| Sh | Bourne Shell; an older Unix shell. |
| Ksh | Korn Shell; another Unix shell. |

### Bash vs Fish vs Zsh

| Feature | Bash | Fish | Zsh |
|---|---|---|---|
| Full Name | Bourne Again Shell | Friendly Interactive Shell | Z Shell |
| Scripting | Offers widely compatible scripting with extensive documentation. | Has limited scripting features compared to the other two shells. | Offers excellent scripting capabilities, combining traditional Bash features with additional functionality. |
| Tab Completion | Basic tab completion. | Advanced tab completion with suggestions based on previous commands. | Tab completion can be heavily extended using plugins. |
| Customization | Basic customization. | Good customization through interactive tools. | Advanced customization through the Oh My Zsh framework. |
| User Friendliness | Less user-friendly, but widely used and familiar. | The most user-friendly shell. | Can be highly user-friendly with proper customization. |
| Syntax Highlighting | Not available by default. | Built-in syntax highlighting. | Available through plugins. |

### 4. Bash Script Running

After writing a Bash script, give it execution permission using:

```bash
chmod +x first_script.sh
```

Then run the script:

```bash
./first_script.sh
```

## Task Questions & Completion

### Question 1: Which file has the keyword?

**Given information:**

- **Flag:** `thm-flag01-script`
- **Directory:** `/var/log`

**Step 1:** First, log in through SSH and switch to the root user:

```bash
sudo su
```

**Step 2:** I found a Bash script and opened it. Then I changed three parts of the script according to the given information.

**Updated Bash Script:**

```bash
#!/bin/bash

# Defining the directory to search our flag
directory="/var/log"

# Defining the flag to search
flag="thm-flag01-script"

echo "Flag search in directory: $directory in progress..."

# Iterate over all .log files
for file in "$directory"/*.log; do
    # Check if the file contains the flag
    if grep -q "$flag" "$file"; then
        echo "Flag found in: $(basename "$file")"
    fi
done
```

**Step 3:** Give execution permission and run the Bash script.

**Answer:** `authentication.log`

### Question 2: Where is the cat sleeping?

Read the file found in the previous task:

```bash
cat /var/log/authentication.log
```

**Answer:** `under the table`
