# Git Hands-on Lab 2 – Using .gitignore to Ignore Unwanted Files

## Objective

The objective of this hands-on lab is to understand the purpose and usage of the **.gitignore** file in Git. This lab demonstrates how to prevent unwanted files and directories from being tracked by Git, ensuring that temporary, generated, or unnecessary files are excluded from the repository.

---

## Repository Used

GitHub Repository: **GitDemo**

Repository Link:

```text
https://github.com/dsprasanna/GitDemo
```

> Replace `<your-username>` with your actual GitHub username.

---

## Tasks Performed

### 1. Opened the Existing Git Repository

Navigated to the previously created **GitDemo** repository.

```bash
cd GitDemo
```

Verified the repository status.

```bash
git status
```

---

### 2. Created a Log File

Created a sample log file in the repository.

```bash
echo "Application started" > error.log
```

Verified that the file was created.

```bash
ls
```

---

### 3. Created a Log Directory

Created a folder named **log** and added a sample log file inside it.

```bash
mkdir log
echo "Server running" > log/server.log
```

Verified the directory structure.

```bash
ls
```

---

### 4. Checked Git Status

Checked the repository status to observe that the newly created files were untracked.

```bash
git status
```

Observed:

- `error.log`
- `log/`

were listed as **Untracked Files**.

---

### 5. Created the .gitignore File

Created a new **.gitignore** file in the repository.

```bash
touch .gitignore
```

Opened the file using the configured editor.

```bash
notepad++ .gitignore
```

---

### 6. Added Ignore Rules

Configured Git to ignore all log files and the log directory by adding the following rules:

```text
*.log
log/
```

Saved the file.

---

### 7. Verified Ignore Rules

Executed the following command:

```bash
git status
```

Verified that:

- `error.log` was ignored.
- `log/` directory was ignored.
- Only `.gitignore` appeared as an untracked file.

---

### 8. Added .gitignore to the Repository

Added the `.gitignore` file to the staging area.

```bash
git add .gitignore
```

---

### 9. Committed the Changes

Committed the newly created `.gitignore` file.

```bash
git commit -m "Added .gitignore file"
```

Verified that the working tree was clean.

```bash
git status
```

---

### 10. Pushed Changes to GitHub

Pushed the updated repository to GitHub.

```bash
git push origin main
```

---

## Git Commands Used

- `git status`
- `touch`
- `mkdir`
- `git add`
- `git commit`
- `git push`

---

## Files Created

```text
GitDemo/
│
├── .gitignore
├── welcome.txt
├── error.log        (Ignored)
└── log/             (Ignored)
    └── server.log
```

---

## .gitignore Configuration

```gitignore
*.log
log/
```

### Explanation

- `*.log` ignores every file with the `.log` extension.
- `log/` ignores the entire **log** directory along with all its contents.

---

## Learning Outcomes

After completing this hands-on lab, I was able to:

- Understand the purpose of the **.gitignore** file.
- Exclude unnecessary files from version control.
- Ignore specific file types using wildcard patterns.
- Ignore complete directories in Git.
- Verify ignored files using `git status`.
- Commit only relevant project files to the repository.

---

## Result

Successfully created and configured a `.gitignore` file to ignore unwanted files and directories. Verified that ignored files no longer appeared in Git status, committed the changes, and pushed the updated repository to GitHub.
