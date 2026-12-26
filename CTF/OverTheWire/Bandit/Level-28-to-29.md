# Bandit Level 28 → 29

#### Level Goal

There is a Git repository available at:

```text
ssh://bandit28-git@bandit.labs.overthewire.org/home/bandit28-git/repo
```

It uses port `2220`. The password for the user `bandit28-git` is the same as the password for the user `bandit28`.

### Step 1: Create a Directory

First, I created a directory named `bandit28` in my Linux system and changed into that directory.

```bash
mkdir -p ~/bandit28
cd ~/bandit28
```

### Step 2: Clone the Git Repository

I cloned the given Git repository using the specified SSH port (`2220`) and the Bandit28 password.

```bash
GIT_SSH_COMMAND="ssh -p 2220" git clone ssh://bandit28-git@bandit.labs.overthewire.org/home/bandit28-git/repo
```

### Step 3: Read the README File

After cloning the repository, I entered the `repo` directory and read the `README.md` file.

```bash
cd repo
cat README.md
```

**Output:**

```text
# Bandit Notes
Some notes for level29 of bandit.

## credentials

- username: bandit29
- password: xxxxxxxxxx
```

The password was hidden in the latest version of the README file.

### Step 4: Investigate Git History

Since the password was not visible in the latest version, I used Git commands to investigate the repository's commit history.

**View Commit History:**

```bash
git log --oneline
```

**Output:**

```text
801b85f (HEAD -> master, origin/master, origin/HEAD) fix info leak
df10da1 add missing data
388bcd3 initial commit of README.md
```

I noticed an earlier commit named `add missing data`, so I investigated it using `git show`.

```bash
git show df10da1
```

**Output:**

```diff
commit df10da19c2625f7c59e071e16030bd587d8c409d

Author: Morla Porla <morla@overthewire.org>

Date:   Sun Oct 25 13:37:24 2026 +0000

    add missing data

diff --git a/README.md b/README.md
index 7ba2d2f..42331d9 100644
--- a/README.md
+++ b/README.md
@@ -4,5 +4,5 @@ Some notes for level29 of bandit.

 ## credentials

 - username: bandit29
-- password: <TBD>
+- password: <Bandit29 Password>
```

The previous commit revealed the password that had been removed from the latest version.

**Password:**

```text
Em7eGtqaMySwNFjCpwzzHhLhospOcdt0
```

Successfully retrieved the password for Bandit29.

### What I Learned

- How to clone a remote Git repository using SSH.
- How to view commit history using `git log`.
- How to inspect previous commits using `git show`.
- How sensitive information can remain accessible in Git history even after being removed from the latest version.
