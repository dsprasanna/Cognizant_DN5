# Git Hands-on Lab 5 – Cleaning Up and Synchronizing with Remote Repository

## Objective

The objective of this hands-on lab is to understand how to synchronize a local Git repository with a remote repository hosted on GitHub. This lab demonstrates how to verify the repository status, list available branches, pull the latest changes from the remote repository, push pending local commits, and ensure that both local and remote repositories remain synchronized.

---

## Repository Used

**GitHub Repository:** GitDemo

**Repository Link:**

```text
https://github.com/dsprasanna/GitDemo
```

---

## Tasks Performed

### 1. Opened the Existing Git Repository

Navigated to the existing **GitDemo** repository.

```bash
cd GitDemo
```

---

### 2. Verified Repository Status

Checked whether the working directory was clean before performing any synchronization operations.

```bash
git status
```

Verified that there were no uncommitted changes and the repository was ready for synchronization.

---

### 3. Listed All Available Branches

Displayed the available local branches.

```bash
git branch
```

Listed both local and remote branches.

```bash
git branch -a
```

Verified that the repository was currently on the **main** branch.

---

### 4. Pulled the Latest Changes from GitHub

Fetched and merged the latest updates from the remote repository.

```bash
git pull origin main
```

Verified that the local repository was synchronized with the latest version available on GitHub.

---

### 5. Pushed Pending Local Changes

Uploaded all committed local changes to the remote GitHub repository.

```bash
git push origin main
```

Verified that the push operation completed successfully and all commits were reflected in the remote repository.

---

### 6. Verified the Remote Repository

Opened the GitHub repository in a web browser and confirmed that:

- The latest commits were visible.
- All project files were successfully uploaded.
- The local and remote repositories were fully synchronized.

Repository Link:

```text
https://github.com/dsprasanna/GitDemo
```

---

## Git Commands Used

- `git status`
- `git branch`
- `git branch -a`
- `git pull`
- `git push`

---

## Synchronization Workflow

```text
Local Repository
       │
       │  git status
       ▼
Verify Working Tree
       │
       │  git pull origin main
       ▼
Download Latest Changes
       │
       │  git push origin main
       ▼
Upload Local Commits
       │
       ▼
Remote GitHub Repository
```

---

## Repository Structure

```text
GitDemo/
│
├── .git/
├── .gitignore
├── welcome.txt
├── branch.txt
├── hello.xml
└── README.md
```

---

## Learning Outcomes

After completing this hands-on lab, I was able to:

- Verify the current status of a Git repository.
- List available local and remote branches.
- Synchronize the local repository with the remote repository using `git pull`.
- Push local commits to GitHub using `git push`.
- Verify that changes were successfully reflected in the remote repository.
- Understand the workflow required to keep local and remote repositories synchronized.

---

## Result

Successfully verified the repository status, listed all available branches, synchronized the local repository with the remote GitHub repository by pulling the latest changes, pushed all pending commits, and confirmed that the **GitDemo** repository was fully updated on GitHub.

---

## GitHub Repository

**Repository Name:** GitDemo

**Repository URL:**  
https://github.com/dsprasanna/GitDemo
