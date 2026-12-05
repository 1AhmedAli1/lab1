# CSCI313 – Software Engineering | Lab 01: Git

GitHub username: **1AhmedAli1**

## 1. Why Git?

Git is a distributed version control system. It tracks changes, preserves project history, supports branches, and helps developers collaborate without keeping separate folders for every version.

## 2. Git configuration levels

| Level | Scope |
| --- | --- |
| System | All users on the computer |
| Global | All repositories of the current user |
| Local | The current repository |

## 3. Configure Git

Run these commands in Git Bash or a terminal.

### A. Set username and email

```bash
git config --global user.name "1AhmedAli1"
git config --global user.email "187987462+1AhmedAli1@users.noreply.github.com"
```

The email shown uses GitHub's ID-based no-reply format. Confirm it in GitHub Settings > Emails, or replace it with an email verified on your account.

### B. Set VS Code as the default editor

```bash
git config --global core.editor "code --wait"
```

The `code` command requires VS Code to be installed and available on your PATH.

### C. Check the configuration

```bash
git config --list
```

### D. Configure line endings

Run only the command for your operating system.

**Windows**

```bash
git config --global core.autocrlf true
```

**macOS / Linux**

```bash
git config --global core.autocrlf input
```

The Windows setting converts LF to CRLF on checkout and CRLF to LF when adding text files. The macOS/Linux setting converts CRLF to LF when adding text files without converting LF to CRLF on checkout.

Check the final configuration:

```bash
git config --list
```

Example expected output for Windows (other settings may also appear):

```text
user.name=1AhmedAli1
user.email=187987462+1AhmedAli1@users.noreply.github.com
core.editor=code --wait
core.autocrlf=true
```

On macOS/Linux, the last value should be `input`.

## 4. Git Help

General help:

```bash
git help
```

Help for a specific command:

```bash
git help config
```

Help using the --help option:

```bash
git config --help
```

Short command help (useful if a manual viewer is unavailable):

```bash
git config -h
```

## 5. Verification

The configuration commands for both line-ending options and the general help command were tested in an isolated Git environment. The example output above is illustrative, not a screenshot or a record of the student's own computer.

Git global configuration is stored locally on each computer. Publishing this README does not change the Git settings on your computer; run the commands locally to complete the practical setup. The handout does not specify additional programming exercises or a required submission format.
