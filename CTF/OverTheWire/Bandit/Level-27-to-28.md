# Bandit Level 27 → 28

#### Level Goal

There is a Git repository available at:

```text
ssh://bandit27-git@bandit.labs.overthewire.org/home/bandit27-git/repo
```

It uses port `2220`. The password for the user `bandit27-git` is the same as the password for the user `bandit27`.

### Step 1: Create a Directory

First, I created a directory named `bandit27` in my Linux system and changed into that directory.

```bash
mkdir -p ~/bandit27
cd ~/bandit27
```

### Step 2: Clone the Git Repository

I cloned the given Git repository using the specified SSH port (`2220`) and the Bandit27 password.

```bash
GIT_SSH_COMMAND="ssh -p 2220" git clone ssh://bandit27-git@bandit.labs.overthewire.org/home/bandit27-git/repo
```

### Step 3: Read the README File

After cloning the repository, I changed into the `repo` directory and read the `README` file.

```bash
cd repo
cat README
```

**Output:**

```text
The password to the next level is: <Bandit28 Password>
```

I successfully retrieved the password for Bandit28.
