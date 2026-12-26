# Bandit Level 25 → 26

#### Level Goal

Logging in to Bandit26 from Bandit25 should be fairly easy. However, the shell for user `bandit26` is not `/bin/bash`, but something else.

Find out what it is, how it works, and how to break out of it.

### Step 1: Login to Bandit25

First, I logged in to Bandit25 and found an SSH private key for Bandit26.

```bash
ssh bandit25@bandit.labs.overthewire.org -p 2220

bandit25@bandit:~$ ls
bandit26.sshkey
```

### Step 2: Connect to Bandit26

I copied the SSH private key into another terminal and used it to connect to Bandit26.

Before connecting, I reduced my terminal size because the restricted shell uses a text viewer that displays `--More--`.

```bash
stty rows 5 columns 157

ssh -i bandit26.sshkey bandit26@bandit.labs.overthewire.org -p 2220
```

### Step 3: Escape the Restricted Shell

I didn't get a normal shell connection. Instead, I got a `--More--` prompt.

I pressed `v` to open the Vim editor.

Inside Vim, I executed the following commands:

```vim
:set shell=/bin/bash
:shell
```

This opened a Bash shell and allowed me to escape the restricted environment.

### Step 4: Read the Bandit26 Password

After getting access to the shell, I listed the available files.

```bash
bandit26@bandit:~$ ls

bandit27-do  text.txt
```

Then I read the password for Bandit26:

```bash
cat /etc/bandit_pass/bandit26
```

**Password:**

```text
jHdv2ELQhT22BkprMNDjybZDAkw1zeBJ
```

### What I Learned

- How to connect to another user using an SSH private key.
- How terminal dimensions can affect text-based applications.
- How the `more` command works.
- How to open Vim from the `more` prompt.
- How to use Vim's `:set shell` and `:shell` commands to escape a restricted environment.
