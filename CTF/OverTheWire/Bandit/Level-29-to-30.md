# Bandit Level 29 → 30

#### Level Goal

There is a Git repository available at:

```text
ssh://bandit29-git@bandit.labs.overthewire.org/home/bandit29-git/repo
```

It uses port `2220`. The password for the user `bandit29-git` is the same as the password for the user `bandit29`.

### Step 1: Create a Directory

First, I created a directory named `bandit29` in my Linux system and changed into that directory.

```bash
mkdir -p ~/bandit29
cd ~/bandit29
```

### Step 2: Clone the Git Repository

I cloned the given Git repository using the specified SSH port (`2220`) and the Bandit29 password.

```bash
GIT_SSH_COMMAND="ssh -p 2220" git clone ssh://bandit29-git@bandit.labs.overthewire.org/home/bandit29-git/repo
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
Some notes for level30 of bandit.

## credentials

- username: bandit30
- password: <no passwords in production!>
```

The password was not available in the default branch.

### Step 4: Investigate Other Git Branches

Since the password was hidden in the default branch, I checked the available local and remote branches.

```bash
git branch -a
```

**Output:**

```text
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
  remotes/origin/sploits-dev
```

I found another branch named `dev`. I switched to that branch using:

```bash
git switch -c dev origin/dev
```

**Output:**

```text
branch 'dev' set up to track 'origin/dev'.
Switched to a new branch 'dev'
```

Then I read the README file again:

```bash
cat README.md
```

**Output:**

```text
# Bandit Notes
Some notes for level30 of bandit.

## credentials

- username: bandit30
- password: <Bandit30 Password>
```

I successfully found the password for Bandit30 in the `dev` branch.

**Password:**

```text
jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX
```

### What I Learned

- How to clone a remote Git repository using SSH.
- How to list local and remote branches using `git branch -a`.
- How to switch between branches using `git switch`.
- How to investigate remote branches.
- How sensitive information can be stored in a different Git branch.
