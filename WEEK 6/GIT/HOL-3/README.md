# Git Hands-on Lab 3 – Branching and Merging in Git

## Objective

The objective of this hands-on lab is to understand Git branching and merging. This lab demonstrates how to create a new branch, make independent changes, switch between branches, compare differences, merge changes into the main branch, and delete a merged branch.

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

Verified the current branch.

```bash
git branch
```

---

### 2. Created a New Branch

Created a new branch named **GitNewBranch**.

```bash
git branch GitNewBranch
```

Listed all available branches.

```bash
git branch
```

Verified that the new branch was successfully created.

---

### 3. Switched to the New Branch

Moved from the main branch to **GitNewBranch**.

```bash
git checkout GitNewBranch
```

Verified the active branch.

```bash
git branch
```

---

### 4. Added a New File

Created a new file named **branch.txt** inside the repository.

```bash
echo "This file was created in GitNewBranch" > branch.txt
```

Verified the file.

```bash
ls
```

---

### 5. Checked Repository Status

Verified that the newly created file appeared as an untracked file.

```bash
git status
```

---

### 6. Added the File to the Staging Area

```bash
git add branch.txt
```

Verified the staging area.

```bash
git status
```

---

### 7. Committed the Changes

Committed the changes made in **GitNewBranch**.

```bash
git commit -m "Added branch.txt in GitNewBranch"
```

Verified that the working tree was clean.

```bash
git status
```

---

### 8. Switched Back to the Main Branch

Returned to the main development branch.

```bash
git checkout main
```

---

### 9. Compared Both Branches

Compared the differences between the **main** branch and **GitNewBranch**.

```bash
git diff main GitNewBranch
```

Observed the changes introduced in the new branch.

---

### 10. Merged the Branch

Merged **GitNewBranch** into the **main** branch.

```bash
git merge GitNewBranch
```

Verified that the merge completed successfully.

---

### 11. Verified Commit History

Displayed the commit history in a graphical format.

```bash
git log --oneline --graph --decorate
```

Observed the merge history and commit relationships.

---

### 12. Deleted the Merged Branch

Deleted the branch after successfully merging it.

```bash
git branch -d GitNewBranch
```

Listed the remaining branches.

```bash
git branch
```

---

### 13. Pushed the Updated Repository

Pushed the merged changes to the remote GitHub repository.

```bash
git push origin main
```

---

## Git Commands Used

- `git branch`
- `git checkout`
- `git status`
- `git add`
- `git commit`
- `git diff`
- `git merge`
- `git log`
- `git push`

---

## Branch Workflow

```text
main
 │
 ├───────────────┐
 │               │
 │        GitNewBranch
 │               │
 │        branch.txt added
 │               │
 └────── Merge ──┘
        │
      main
```

---

## Repository Structure After Merge

```text
GitDemo/
│
├── .git/
├── .gitignore
├── welcome.txt
├── branch.txt
└── README.md
```

---

## Learning Outcomes

After completing this hands-on lab, I was able to:

- Understand the purpose of Git branches.
- Create and switch between branches.
- Develop features independently in a separate branch.
- Compare changes between branches using `git diff`.
- Merge feature branches into the main branch.
- View branch history using `git log`.
- Delete branches after successful merging.
- Synchronize merged changes with the remote GitHub repository.

---

## Result

Successfully created a new branch (**GitNewBranch**), performed development in an isolated branch, committed the changes, compared differences with the main branch, merged the branch into the main branch, deleted the merged branch, and pushed the updated repository to GitHub. This hands-on lab provided practical experience with Git's branching and merging workflow, which is commonly used in collaborative software development.
