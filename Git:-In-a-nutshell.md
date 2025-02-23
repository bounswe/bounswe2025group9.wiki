Git is a distributed version control system, originally developed by Linus Torvalds (in 2005) to track Linux kernel development.


## 🔹 Installing Git
To install Git, use the following command based on your OS:

- **Windows:** Download from [git-scm.com](https://git-scm.com/)
- **Mac:** Install via Homebrew:
  ```bash
  brew install git

## 🔹 Basic Git Commands

### 📌 Initialize a New Repository
Creates a new Git repository in your project folder.

```bash
git init
```

---

### 📌 Clone an Existing Repository
Downloads a copy of a repository from GitHub.

```bash
git clone <repository-url>
```

Example:
```bash
git clone https://github.com/user/repository.git
```

---

### 📌 Check the Status of Your Repo
Displays modified files and staged changes.

```bash
git status
```

---

### 📌 Display History As A Tree
Display commit history as a visual tree.

```bash
git log --graph --oneline
```

---

### 📌 Changing Branches
branch, switch and checkout are all useful for branching. First one creates a new branch, second switches to another and third both creates and checks out a new branch.

```bash
git branch iss53
```

---

```bash
git switch iss53
```

---

```bash
git checkout iss53
```

---

## 🔹 Resources/ Useful Links
- [Git-reference](https://git-scm.com/docs) categorizes common commands and gives clear descriptions of each command. 
- [Oh My Git!](https://ohmygit.org) is an open source game about learning Git. With its visuals and carefully designed levels, it's a fun way to master Git.
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)



### [Some Example Repositories](https://github.com/bounswe/bounswe2025group9/wiki/Example-GitHub-Repositories)

## 🔹 Intermediate Git  

### 📌 Cherry-Picking a Commit  
`git cherry-pick <commit-hash>` applies a specific commit from another branch onto the current branch. It’s useful when you want to apply a fix or feature without merging the entire branch.  

```bash
git cherry-pick a1b2c3d
```
This applies the commit `a1b2c3d` to the current branch.  

---

### 📌 Merge vs Rebase  

#### **Merge (`git merge`)**  
Combines changes from another branch into the current branch, creating a new merge commit.  
✅ Keeps commit history  
✅ Preserves original branch structure  
❌ Can cause merge commits (messy history)  

```bash
git merge feature-branch
```  

#### **Rebase (`git rebase`)**  
Moves the current branch on top of another branch, rewriting commit history.  
✅ Creates a linear history  
✅ No merge commits  
❌ Can cause conflicts if used incorrectly  

```bash
git rebase main
```  

---

### 📌 Squashing Commits (`git rebase -i`)  
Squashing combines multiple commits into one, keeping the history cleaner.  

1. Run interactive rebase:  
   ```bash
   git rebase -i HEAD~3  # Squash last 3 commits
   ```
2. Change `pick` to `squash (s)` for the commits you want to combine.  
3. Save and close the editor.  
4. Edit commit message and finalize.  

After squashing, push with force:  
```bash
git push origin branch-name --force
```