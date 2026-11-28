##### Level Goal

A program is running automatically at regular intervals using **cron**, the time-based job scheduler. Look in `/etc/cron.d/` for the configuration and identify the command being executed.

##### Step 1: Login and Navigate to the Cron Directory

Login to Bandit21:

```bash
ssh bandit21@bandit.labs.overthewire.org -p 2220
```

Navigate to the cron configuration directory:

```bash
cd /etc/cron.d/
```

##### Step 2: Find and Read the Cron Configuration

List the files:

```bash
ls -la
```

We find a file named `cronjob_bandit22`.

Read its contents:

```bash
cat cronjob_bandit22
```

The output shows that `/usr/bin/cronjob_bandit22.sh` runs automatically as the `bandit22` user every minute.

##### Step 3: Read the Executed Script

Read the script to understand what it does:

```bash
cat /usr/bin/cronjob_bandit22.sh
```

We find two important commands:

```bash
chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv

cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
```

**What these commands do:**

- `chmod 644`: Changes the temporary file's permissions so other users can read it.
- `cat ... > ...`: Copies the Bandit22 password into the temporary file.

##### Step 4: Read the Password

Initially, I tried executing the two commands manually, but received permission errors because I was logged in as `bandit21`.

The cron job already executes these commands automatically with `bandit22` privileges.

Therefore, I only needed to read the temporary file:

```bash
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
```

Successfully obtained the Bandit22 password!

##### What I Learned

- **Cron:** A time-based job scheduler that automatically executes commands.
- **`/etc/cron.d/`:** Stores cron job configuration files.
- **`chmod 644`:** Changes file permissions.
- **Output Redirection (`>`):** Writes command output into a file.
- **Linux Permissions:** A user cannot modify another user's files without the required permissions.
