##### Level Goal

A program is running automatically at regular intervals using **cron**, the time-based job scheduler. Look in `/etc/cron.d/` for the configuration and identify the command being executed.

##### Step 1: Login and Explore Cron Configuration

Login to Bandit22:

```bash
ssh bandit22@bandit.labs.overthewire.org -p 2220
```

Navigate to the cron directory:

```bash
cd /etc/cron.d/
```

List the files:

```bash
ls -la
```

Read the Bandit23 cron configuration:

```bash
cat cronjob_bandit23
```

This file shows which script runs automatically as the `bandit23` user.

##### Step 2: Read the Bash Script

Read the script:

```bash
cat /usr/bin/cronjob_bandit23.sh
```

The output:

```bash
#!/bin/bash

myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget
```

**Understanding the script:**

- `whoami`: Gets the username running the script.
- `$(...)`: Stores command output in a variable.
- `md5sum`: Generates an MD5 hash.
- `cut -d ' ' -f 1`: Extracts the hash from the output.
- `cat ... > ...`: Copies the password into a temporary file.

The script generates a temporary filename using the MD5 hash of the text `I am user bandit23` because the cron job runs as `bandit23`.

##### Step 3: Generate the Correct Filename

Since we are logged in as `bandit22`, using `whoami` directly would generate the wrong hash.

Instead, manually generate the hash using the username `bandit23`:

```bash
echo I am user bandit23 | md5sum
```

The hash is:

```text
8ca319486bfbbc3663ea0fbe81326349
```

##### Step 4: Read the Password

Use the generated hash as the temporary filename:

```bash
cat /tmp/8ca319486bfbbc3663ea0fbe81326349
```

Successfully obtained the Bandit23 password!

##### What I Learned

- **Cron Jobs:** Automatically execute commands at scheduled intervals.
- **Command Substitution:** Stores command output in a variable using `$(...)`.
- **MD5 Hashing:** Generates a hash from input text.
- **Pipes (`|`):** Pass the output of one command to another.
- **Dynamic Filenames:** Generate filenames using command output.
- **Linux Permissions:** Understand how scheduled scripts can access files using another user's privileges.
