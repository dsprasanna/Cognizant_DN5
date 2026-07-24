# Git Hands-on Lab 1 – Git Configuration and Basic Repository Operations

## Objective

The objective of this hands-on lab is to become familiar with the basic Git workflow and essential Git commands. This lab covers:

- Configuring Git on the local machine
- Setting up user credentials
- Configuring Notepad++ as the default Git editor
- Creating a local Git repository
- Adding files to version control
- Committing changes to the local repository
- Connecting the local repository to a remote GitHub repository
- Pushing the repository to GitHub

---

## Repository Used

GitHub Repository: **GitDemo**

> Replace this with your repository URL:

```text
https://github.com/<your-username>/GitDemo
```

---

## Tasks Performed

### 1. Verified Git Installation

Verified that Git was successfully installed on the local machine.

```bash
git --version
```

---

### 2. Configured Git

Configured the global username and email associated with GitHub.

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@gmail.com"
```

Verified the configuration.

```bash
git config --global --list
```

---

### 3. Configured Notepad++ as Default Git Editor

Configured Notepad++ to open commit messages.

```bash
git config --global core.editor "notepad++.exe -multiInst -nosession"
```

Verified the editor configuration.

```bash
git config --global -e
```

---

### 4. Created a Local Git Repository

Created a new project directory and initialized it as a Git repository.

```bash
mkdir GitDemo
cd GitDemo
git init
```

Verified repository initialization.

```bash
ls -a
```

---

### 5. Added a File to the Repository

Created a text file.

```bash
echo "Welcome to the version control" > welcome.txt
```

Verified file contents.

```bash
cat welcome.txt
```

---

### 6. Checked Repository Status

Checked the repository status before staging.

```bash
git status
```

Observed that the file was untracked.

---

### 7. Added File to the Staging Area

```bash
git add welcome.txt
```

Verified staging.

```bash
git status
```

---

### 8. Committed the Changes

Created the first commit.

```bash
git commit -m "Added welcome.txt"
```

Verified that the working tree was clean.

```bash
git status
```

---

### 9. Connected Local Repository to GitHub

Created a GitHub repository named **GitDemo** and added it as the remote origin.

```bash
git remote add origin https://github.com/<your-username>/GitDemo.git
```

Verified the remote.

```bash
git remote -v
```

---

### 10. Pushed the Repository

```bash
git branch -M main
git push -u origin main
```

Verified that the project was successfully uploaded to GitHub.

---

## Git Commands Used

- git --version
- git config
- git init
- git status
- git add
- git commit
- git remote
- git push
- git branch

---

## Learning Outcomes

After completing this hands-on lab, I was able to:

- Configure Git for local development.
- Understand the Git working directory, staging area, and local repository.
- Create and initialize a Git repository.
- Track files using Git.
- Commit changes to the local repository.
- Connect a local repository with a remote GitHub repository.
- Push local commits to GitHub successfully.

---

## Repository Structure

```text
GitDemo/
│
├── .git/
├── welcome.txt
└── README.md
```

---

## Result

Successfully configured Git, initialized a local repository, tracked files, created commits, connected the repository to GitHub, and pushed the project to the remote repository.