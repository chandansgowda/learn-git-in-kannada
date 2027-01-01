# Git Notes

Quick, simple notes to remember how Git works day-to-day.

-------------------------------------------------------------------------------------------------------

## 1. Starting & Checking a Repo

### Initialize a repository
```bash
git init
```
- Turns the current folder into a Git repository.
- Creates a hidden `.git` folder that stores all your Git history and tracking data.
-------------------------------------------------------------------------------------------------------
### Check what's going on
```bash
git status
```
- Shows the current state of your folder: which files are modified, staged, or untracked.
- Run this whenever you're unsure what Git sees right now.
- `git status` does not show already-committed files (use `git log` for commit history).
-------------------------------------------------------------------------------------------------------
## 2. Setting Up Your Identity
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```
- Sets the name and email attached to your commits (visible in `git log`).
- Required before Git will let you make your first commit.
- `--global` applies this to **all** repos on your machine. Leave out `--global` if you only want to set it for the current repo.
-------------------------------------------------------------------------------------------------------
---
## 3. Git add .  (look at the dot also)
### Add all the files present in the current directory to the staging area
```bash
git add .
```
- `git add` is used to add files to the staging area.staging area means the files changes you made, which are ready to be commited.
- `.` means all the files in the current directory.
- Staging area is the area where you prepare your changes before committing them.
- Run this whenever you're unsure what Git sees right now.

-------------------------------------------------------------------------------------------------------
## to add the specific file to the staging area
```bash
git add <filename> or git add filename or git add folder/filename.txt
```
-------------------------------------------------------------------------------------------------------

### Git commit -m "your message"
### Use this to save the changes in the staging area to the git repository
```bash
git commit -m "Your message here"
```
- `-m` is used to add a message to the commit. The message should be a short description of the changes you made.like a caption to the snapshot
whenever we execute this command snapshot of the staged changes are saved in the git repository. and we can revert back to this commit if needed.

-------------------------------------------------------------------------------------------------------

### Git log
#### to see the commits history
```bash
git log
```
- This command will show you the commit history of the current branch. 
- each commit has a unique hash, which is a long string of characters. 
- each commit also has a author, date, and message associated with it.
- we can use the hash to revert back to a specific commit.

-------------------------------------------------------------------------------------------------------

### git log --oneline
```bash
git log --oneline
```
- Shows a compact commit history—one line per commit (just the short commit hash and commit message).
- Great for quickly scanning recent commits without all the extra details.
```bash
git log --oneline
```
- Shows a compact commit history—one line per commit (just the short commit hash and commit message).
- Great for quickly scanning recent commits without all the extra details.
-------------------------------------------------------------------------------------------------------
## git restore --staged . 
### Remove the changes in the staging area 
```bash
git restore --staged .
```
- This command will remove the changes in the staging area.meaning the changes you made in the staging area are reverted back to the working directory.
- in simply we can say from staging area to working directory.
- if you want to remove the changes in the working directory, then use `git restore <filename>`.
-------------------------------------------------------------------------------------------------------

## git diff 
### to see the changes in the working directory
```bash
git diff
```
- This command will show you the changes in the working directory.meaning the changes you made in the working directory are not yet added to the staging area.
- simply we  can say diffrence between the staging area and working directory.
- if you want to see the changes in the staging area, then use `git diff --staged`.
-------------------------------------------------------------------------------------------------------

## There are multiple types of git diff
1. working directory vs staging area
```bash
git diff
```
- it is  the diffrence between the staging area and working directory.
- in simply we  can say diffrence between the staging area and working directory.
2. staging area vs last commit
```bash
git diff --staged
```
- it is the diffrence between the last commit and staging area.
3. working directory vs last commit
```bash
git diff HEAD
```
- it is the diffrence between the last commit and working directory.

-------------------------------------------------------------------------------------------------------

### Cycle of git 
1. changes made in working directory
2. git status
3. git diff
4. git add
5. git commit
6. git log
-------------------------------------------------------------------------------------------------------

### Branching

1. ಮೇನ್ ಕೋಡ್ ಸೇಫ್ ಆಗಿರುತ್ತೆ (Safe Main Code)

ನಿಮ್ಮ main (ಅಥವಾ master) ಬ್ರಾಂಚ್‌ನಲ್ಲಿ ಯಾವಾಗಲೂ ಸರಿಯಾಗಿ ಕೆಲಸ ಮಾಡುವ (Working) ಕೋಡ್ ಮಾತ್ರ ಇರುತ್ತೆ. ನೀವು ಏನಾದರೂ ಹೊಸ ಎಕ್ಸ್‌ಪೆರಿಮೆಂಟ್ ಮಾಡುವಾಗ ಅದು ವರ್ಕ್ ಆಗದೇ ಇದ್ದರೆ, ಮೇನ್ ಕೋಡ್ ಹಾಳಾಗಲ್ಲ. ನಿಮ್ಮ ಸಪರೇಟ್ ಬ್ರಾಂಚ್ ಅಲ್ಲೇ ಎಲ್ಲಾ ಟೆಸ್ಟ್ ಮಾಡಬಹುದು.
if works i cn merge with main branch 
2. ಒಂದೇ ಸಮಯದಲ್ಲಿ ಹಲವರು ಕೆಲಸ ಮಾಡಬಹುದು (Parallel Development)

ಒಂದು ಟೀಮ್‌ನಲ್ಲಿ 3-4 ಜನ ಒಂದೇ ಪ್ರಾಜೆಕ್ಟ್ ಮೇಲೆ ಕೆಲಸ ಮಾಡ್ತಿದ್ದಾರೆ ಅಂದುಕೊಳ್ಳಿ:
• ಒಬ್ಬರು Login page ಮಾಡ್ತಿರ್ತಾರೆ (login-feature branch).
• ಇನ್ನೊಬ್ಬರು Payment system ಮಾಡ್ತಿರ್ತಾರೆ (payment-branch).
• ಮತ್ತೊಬ್ಬರು ಯಾವುದೋ Bug fix ಮಾಡ್ತಿರ್ತಾರೆ (bugfix-branch).
ಬ್ರಾಂಚಿಂಗ್ ಇರೋದ್ರಿಂದ ಒಬ್ಬರ ಕೋಡ್ ಇನ್ನೊಬ್ಬರಿಗೆ ಡಿಸ್ಟರ್ಬ್ ಮಾಡಲ್ಲ. ಎಲ್ಲರೂ ತಮ್ಮದೇ ಆದ ಸಪರೇಟ್ ಬ್ರಾಂಚ್‌ನಲ್ಲಿ ಆರಾಮಾಗಿ ಕೆಲಸ ಮಾಡಬಹುದು.

3. ಬಗ್ ಫಿಕ್ಸ್ ಮಾಡೋದು ತುಂಬಾ ಸುಲಭ (Easy Bug Fixes)

ಸಡನ್ ಆಗಿ ಲೈವ್ ಅಲ್ಲಿ ಇರೋ ಆಪ್‌ನಲ್ಲಿ (Production) ಒಂದು ಎರರ್ ಬಂತು ಅಂದುಕೊಳ್ಳಿ. ನೀವು ಹೊಸ ಫೀಚರ್ ಮೇಲೆ ಅರ್ಧಂಬರ್ಧ ಕೆಲಸ ಮಾಡ್ತಿದ್ರೂ, ತಕ್ಷಣ main ಬ್ರಾಂಚ್ ಇಂದ ಒಂದು hotfix ಬ್ರಾಂಚ್ ಕ್ರಿಯೇಟ್ ಮಾಡಿ, ಆ ಬಗ್ ಫಿಕ್ಸ್ ಮಾಡಿ, ವಾಪಸ್ main ಗೆ ಮರ್ಜ್ (Merge) ಮಾಡಬಹುದು. ನಿಮ್ಮ ಅರ್ಧಕ್ಕೆ ನಿಂತಿರೋ ಹೊಸ ಫೀಚರ್ ಕೋಡ್ ಲೈವ್ ಹೋಗೋದಿಲ್ಲ.

4. ಕೋಡ್ ರಿವ್ಯೂ ಮತ್ತು ಕ್ಲೀನ್ ಹಿಸ್ಟರಿ (Code Review)

ನೀವು ಒಂದು ಬ್ರಾಂಚ್‌ನಲ್ಲಿ ಕೆಲಸ ಮುಗಿಸಿದ ಮೇಲೆ, ಡೈರೆಕ್ಟ್ ಆಗಿ ಮೇನ್ ಕೋಡ್‌ಗೆ ಹಾಕೋ ಬದಲು Pull Request (PR) ಕ್ರಿಯೇಟ್ ಮಾಡಬಹುದು. ಆಗ ಟೀಮ್‌ನ ಬೇರೆ ಸದಸ್ಯರು ನಿಮ್ಮ ಕೋಡ್ ಚೆಕ್ ಮಾಡಿ, ಎಲ್ಲಾ ಸರಿ ಇದ್ರೆ ಮಾತ್ರ main ಬ್ರಾಂಚ್ ಜೊತೆ ಸೇರಿಸ್ತಾರೆ (Merge).
ಸಿಂಪಲ್ ಉದಾಹರಣೆ:
ಒಂದು ವರ್ಡ್ ಡಾಕ್ಯುಮೆಂಟ್ (Word Document) ಎಡಿಟ್ ಮಾಡುವಾಗ, ಒರಿಜಿನಲ್ ಫೈಲ್ ಹಾಳಾಗಬಾರದು ಅಂತ ನಾವು ಹೇಗೆ "Save As" ಮಾಡಿ ಇನ್ನೊಂದು ಕಾಪಿ ಇಟ್ಕೊಂಡು ಅದರಲ್ಲಿ ಎಡಿಟ್ ಮಾಡ್ತೀವೋ, Git ಅಲ್ಲಿ Branching ಕೂಡ ಅದೇ ತರ ಕೆಲಸ ಮಾಡುತ್ತೆ. ಎಡಿಟ್ ಎಲ್ಲಾ ಪರ್ಫೆಕ್ಟ್ ಆದ್ಮೇಲೆ ಒರಿಜಿನಲ್ ಫೈಲ್‌ಗೆ (Main branch) ಅಪ್‌ಡೇಟ್ ಮಾಡ್ತೀವಿ.
ಬ್ರೋ, ಇದರಲ್ಲಿ ನಿಮಗೆ ಇನ್ನೂ ಕ್ಲಾರಿಟಿ ಬೇಕಂದ್ರೆ:
Merge ಮತ್ತು Rebase ನಡುವಿನ ವ್ಯತ್ಯಾಸ ಕನ್ನಡದಲ್ಲಿ ಬೇಕಾ?Merge Conflict ಬಂದಾಗ ಹೇಗೆ ಸಾಲ್ವ್ ಮಾಡೋದು ಅಂತ ನೋಡೋಣವಾ?ರಿಯಲ್ ಪ್ರಾಜೆಕ್ಟ್‌ನಲ್ಲಿ Git workflow ಹೇಗೆ ಯೂಸ್ ಮಾಡ್ತಾರೆ ಅಂತ ತಿಳ್ಕೊಬೇಕಾ?
-------------------------------------------------------------------------------------------------------
## git branch command :
```bash
git branch <branch_name>
```
- ನೀವು ಈಗ ಎಲ್ಲಿ ಇದ್ದೀರೋ (ಸಾಮಾನ್ಯವಾಗಿ `main`) **ಅಲ್ಲಿಂದಲೇ ಹೊಸ ಬ್ರಾಂಚ್** ಕ್ರಿಯೇಟ್ ಆಗುತ್ತದೆ.
- **ಹೊಸ ಬ್ರಾಂಚ್ ಒಳಗೆ ಏನಿರುತ್ತದೆ?** ಈಗಾಗಲೇ `main` ಬ್ರಾಂಚ್‌ನಲ್ಲಿ commit ಆಗಿರುವ **ಎಲ್ಲಾ ಫೈಲ್‌ಗಳು ಮತ್ತು ಹಿಸ್ಟರಿ** ಹೊಸ ಬ್ರಾಂಚ್‌ಗೂ ತಾನಾಗಿಯೇ ಬರುತ್ತವೆ—ಸೇಫ್ ಆಗಿ ಕೆಲಸ ಮಾಡಲು ಒಂದು ಕ್ಲೀನ್ ಕಾಪಿ ತೆಗೆದುಕೊಂಡಂತೆ.
- **ಮುಖ್ಯ ವಿಷಯ:** `git branch <branch_name>` ಬ್ರಾಂಚ್ ಅನ್ನು **ಕ್ರಿಯೇಟ್ ಮಾತ್ರ** ಮಾಡುತ್ತದೆ; ನೀವು ಬದಲಾಯಿಸುವವರೆಗೂ `main` ನಲ್ಲೇ ಇರುತ್ತೀರಿ:
  ```bash
  git switch <branch_name>       # ಹೊಸ ಬ್ರಾಂಚ್‌ಗೆ ಹೋಗಲು
  git switch -c <branch_name>    # ಶಾರ್ಟ್‌ಕಟ್: ಒಂದೇ ಸಲಕ್ಕೆ ಕ್ರಿಯೇಟ್ + ಸ್ವಿಚ್ ಆಗಲು
  git branch                     # ಎಲ್ಲಾ ಬ್ರಾಂಚ್‌ಗಳನ್ನು ನೋಡಲು (* ನೀವು ಈಗ ಇರುವ ಬ್ರಾಂಚ್ ತೋರಿಸುತ್ತದೆ)
  git switch main                # To switch to main branch          
  ```
- ಒಮ್ಮೆ ಹೊಸ ಬ್ರಾಂಚ್‌ಗೆ ಹೋದ ಮೇಲೆ, ನೀವು ಮಾಡುವ **ಹೊಸ ಬದಲಾವಣೆಗಳು/commit ಗಳು ಆ ಬ್ರಾಂಚ್‌ನಲ್ಲಿ ಮಾತ್ರ** ಉಳಿಯುತ್ತವೆ—ನೀವು merge ಮಾಡುವವರೆಗೂ `main` ಸುರಕ್ಷಿತವಾಗಿ ಹಾಗೆಯೇ ಇರುತ್ತದೆ.

-------------------------------------------------------------------------------------------------------
## git checkout <branch_name>
```bash
git checkout <branch_name>
```
- ಒಂದು ಬ್ರಾಂಚ್‌ನಿಂದ **ಇನ್ನೊಂದು ಬ್ರಾಂಚ್‌ಗೆ ಹೋಗಲು (switch ಆಗಲು)** ಈ ಕಮಾಂಡ್ ಬಳಸುತ್ತೇವೆ.
- ಹೊಸ ಬ್ರಾಂಚ್ ಅನ್ನು **ಕ್ರಿಯೇಟ್ ಮಾಡಿ ತಕ್ಷಣ ಅದರೊಳಗೆ ಹೋಗಲು** `-b` ಬಳಸಿ:
  ```bash
  git checkout -b <branch_name>   # ಹೊಸ ಬ್ರಾಂಚ್ ಕ್ರಿಯೇಟ್ + ಸ್ವಿಚ್ ಒಟ್ಟಿಗೆ
  ```
- *(ಟಿಪ್: ಹೊಸ Git ನಲ್ಲಿ ಇದೇ ಕೆಲಸಕ್ಕೆ `git switch <branch_name>` ಮತ್ತು `git switch -c <branch_name>` ಕೂಡ ಬಳಸಬಹುದು.)*



> **ಬ್ರಾಂಚ್ ಒಳಗೆ ಇನ್ನೊಂದು ಬ್ರಾಂಚ್ (ಹೇಗೆ ಕೆಲಸ ಮಾಡುತ್ತೆ?):**
> ಹೊಸ ಬ್ರಾಂಚ್ **ಯಾವಾಗಲೂ ನೀವು ಈಗ ಯಾವ ಬ್ರಾಂಚ್‌ನಲ್ಲಿ ಇದ್ದೀರೋ ಅಲ್ಲಿಂದಲೇ ಕಾಪಿ ಆಗುತ್ತದೆ.**

```text
main  ──▶  branch-1     ──▶  branch-2
             (main ಇರುತ್ತೆ)  (main + branch-1 ಇರುತ್ತೆ)
```

- **ನೀವು `main` ನಲ್ಲಿದ್ದು** `branch-1` ಕ್ರಿಯೇಟ್ ಮಾಡಿದರೆ → `branch-1` ಗೆ `main` ನಲ್ಲಿರುವ ಎಲ್ಲಾ ಕೋಡ್ ಬರುತ್ತದೆ.
- **ನೀವು `branch-1` ನಲ್ಲಿದ್ದು** `branch-2` ಕ್ರಿಯೇಟ್ ಮಾಡಿದರೆ → `branch-2` ಗೆ `branch-1` ನಲ್ಲಿರುವ ಎಲ್ಲಾ ಕೋಡ್ ಬರುತ್ತದೆ (ಅಂದರೆ `main` + `branch-1` ನಲ್ಲಿ ಮಾಡಿದ commit ಗಳು ಎರಡೂ ಇರುತ್ತವೆ).
- **ನೀವು `main` ನಲ್ಲಿದ್ದು** `branch-2` ಕ್ರಿಯೇಟ್ ಮಾಡಿದರೆ → `branch-2` ಗೆ **ಕೇವಲ `main` ನಲ್ಲಿರುವ ಕೋಡ್ ಮಾತ್ರ** ಬರುತ್ತದೆ (`branch-1` ನ ಬದಲಾವಣೆಗಳು ಇರುವುದಿಲ್ಲ).
- **ನೆನಪಿಡಿ:** ಬ್ರಾಂಚ್‌ಗಳು ಫೋಲ್ಡರ್ ಒಳಗೆ ಫೋಲ್ಡರ್ ತರ ಅಲ್ಲ—`branch-2` ಕೇವಲ `branch-1` ನ ಕೊನೆಯ commit ಇಂದ ಶುರುವಾಗುತ್ತದೆ, ಆಮೇಲೆ ಅದು ಸ್ವತಂತ್ರವಾಗಿ (independent ಆಗಿ) ಇರುತ್ತದೆ.

-------------------------------------------------------------------------------------------------------

### Merging (ಬ್ರಾಂಚ್‌ಗಳನ್ನು ಸೇರಿಸುವುದು)
```bash
git switch main
git merge <branch_name>
```
- **ಗಮನಿಸಿ:** `git merge` ಮಾಡುವುದು **ಬ್ರಾಂಚ್ ಹೆಸರಿಗೆ** (`<branch_name>`), ಫೈಲ್ ಹೆಸರಿಗೆ ಅಲ್ಲ.
- **ನೆನಪಿಡಬೇಕಾದ 2 ಸ್ಟೆಪ್ಸ್:**
  1. **ಮೊದಲು `main` ಗೆ ಹೋಗಿ** (ಯಾವ ಬ್ರಾಂಚ್ ಒಳಗೆ ಕೋಡ್ ಸೇರಿಸಬೇಕೋ ಅಲ್ಲಿಗೆ ಹೋಗಬೇಕು).
  2. ಆಮೇಲೆ `git merge <branch_name>` ರನ್ ಮಾಡಿ—ಆ ಬ್ರಾಂಚ್‌ನ ಎಲ್ಲಾ commit ಗಳು `main` ಗೆ ಸೇರಿಕೊಳ್ಳುತ್ತವೆ.

#### Merge Conflict ಬಂದರೆ ಏನು ಮಾಡಬೇಕು?
- 1. ಇದು ಯಾಕೆ ಬರುತ್ತದೆ? (ಒಂದು ಸಣ್ಣ ಉದಾಹರಣೆ)

salon/index.html ನಲ್ಲಿ 10ನೇ ಲೈನ್ ಮೊದಲು Lumière Salon ಅಂತ ಇತ್ತು ಅಂದುಕೊಳ್ಳಿ:
ನೀವು main ಬ್ರಾಂಚ್‌ನಲ್ಲಿ ಅದೇ 10ನೇ ಲೈನ್ ಅನ್ನು Lumière Hair Studio ಅಂತ ಬದಲಾಯಿಸಿ commit ಮಾಡಿದ್ರಿ.
fix1 ಬ್ರಾಂಚ್‌ನಲ್ಲಿ ಕೂಡ ಅದೇ 10ನೇ ಲೈನ್ ಅನ್ನು Lumière Spa & Nails ಅಂತ ಬದಲಾಯಿಸಿ commit ಮಾಡಿದ್ರಿ.
ಈಗ ನೀವು main ನಲ್ಲಿ ಕೂತು git merge fix1 ರನ್ ಮಾಡಿದ್ರೆ, Git ಮಧ್ಯದಲ್ಲೇ ನಿಂತುಬಿಡುತ್ತೆ:
"ಎರಡೂ ಬ್ರಾಂಚ್‌ನಲ್ಲಿ ಒಂದೇ 10ನೇ ಲೈನ್ ಬದಲಾಗಿದೆ! ನಾನೇ ಯಾವುದೋ ಒಂದನ್ನು ಅಳಿಸಿಬಿಟ್ಟರೆ ನಿಮ್ಮ ಕೆಲಸ ಹಾಳಾಗುತ್ತೆ—ಆದ್ದರಿಂದ ನೀವೇ ಡಿಸೈಡ್ ಮಾಡಿ" ಅಂತ ಕೇಳುತ್ತೆ.
(ನೆನಪಿಡಿ: ಎರಡು ಬ್ರಾಂಚ್‌ಗಳಲ್ಲಿ ಬೇರೆ ಬೇರೆ ಫೈಲ್ ಅಥವಾ ಬೇರೆ ಬೇರೆ ಲೈನ್ ಎಡಿಟ್ ಮಾಡಿದ್ದರೆ, Git ತಾನಾಗಿಯೇ merge ಮಾಡುತ್ತೆ—ಯಾವುದೇ conflict ಬರಲ್ಲ!)
2. Git ಫೈಲ್ ಒಳಗೆ ಏನು ಬರೆಯುತ್ತೆ?
Git ಆ ಜಾಗವನ್ನು ಹೀಗೆ ಗುರುತು (mark) ಮಾಡುತ್ತೆ:
text
<h1>Lumière Spa & Nails</h1>
ಇದನ್ನು ಒಂದು ಸ್ಯಾಂಡ್‌ವಿಚ್ ತರ ಓದಿ:
ಮೇಲಿನ ಭಾಗ (<<<<<<< HEAD ಇಂದ ======= ವರೆಗೆ) → ನೀವು ಈಗ ಇರುವ ಬ್ರಾಂಚ್ (main) ಕೋಡ್
ಕೆಳಗಿನ ಭಾಗ (======= ಇಂದ >>>>>>> fix1 ವರೆಗೆ) → ಹೊರಗಿಂದ ಬರುತ್ತಿರುವ ಬ್ರಾಂಚ್ (fix1) ಕೋಡ್
3. ಇದನ್ನು ಸರಿಪಡಿಸುವುದು ಹೇಗೆ? (3 ಸಣ್ಣ ಸ್ಟೆಪ್ಸ್)
ನಿಮಗೆ ಬೇಕಾದ್ದನ್ನು ಇಟ್ಟು, ಆ ಮಾರ್ಕ್‌ಗಳನ್ನು ತೆಗೆದುಹಾಕಿ:
ಫೈಲ್‌ನಲ್ಲಿ ನಿಮಗೆ ಬೇಕಾದ ಲೈನ್ ಮಾತ್ರ ಇಟ್ಟು (ಅಥವಾ ಎರಡನ್ನೂ ಸೇರಿಸಿ), <<<<<<< HEAD, =======, >>>>>>> fix1 ಲೈನ್‌ಗಳನ್ನು ಡಿಲೀಟ್ ಮಾಡಿ ಮತ್ತು Save ಮಾಡಿ.
(ಟಿಪ್: ನಿಮ್ಮ ಎಡಿಟರ್‌ನಲ್ಲಿ <<<<<<< HEAD ಮೇಲೆ Accept Current / Accept Incoming / Accept Both ಅಂತ ಬಟನ್‌ಗಳೇ ಕಾಣಿಸುತ್ತವೆ—ಅದನ್ನು ಕ್ಲಿಕ್ ಮಾಡಿದರೂ ಸಾಕು!)
Git ಗೆ "ಫೈಲ್ ಸರಿ ಮಾಡಿದ್ದೀನಿ" ಅಂತ ಹೇಳಿ:
bash
git add salon/index.html
ನಿಂತುಹೋಗಿದ್ದ merge ಅನ್ನು ಪೂರ್ಣಗೊಳಿಸಿ:
bash
git commit -m "resolved merge conflict"

ಅಷ್ಟೇ! ಒಮ್ಮೆ commit ಮಾಡಿದ ತಕ್ಷಣ merge ಮುಗಿಯುತ್ತೆ.   
- **ಫೈಲ್ ಒಳಗೆ ಹೀಗೆ ಕಾಣಿಸುತ್ತದೆ:**
  ```text
  <<<<<<< HEAD
  <h1>Lumière Salon</h1>        <-- ಈಗ ನೀವು ಇರುವ ಬ್ರಾಂಚ್ (main) ಕೋಡ್
  =======
  <h1>Lumière Hair & Spa</h1>   <-- merge ಮಾಡುತ್ತಿರುವ ಬ್ರಾಂಚ್ (fix1) ಕೋಡ್
  >>>>>>> fix1
  ```
- **ಸರಿಪಡಿಸುವ 3 ಸುಲಭ ಸ್ಟೆಪ್ಸ್:**
  1. ನಿಮಗೆ ಬೇಕಾದ ಕೋಡ್ ಮಾತ್ರ ಇಟ್ಟುಕೊಂಡು `<<<<<<<`, `=======`, `>>>>>>>` ಲೈನ್‌ಗಳನ್ನು **ಡಿಲೀಟ್ ಮಾಡಿ** ಮತ್ತು ಫೈಲ್ **ಸೇವ್ (Save)** ಮಾಡಿ.
  2. Git ಗೆ ಸರಿ ಆಗಿದೆ ಅಂತ ತಿಳಿಸಲು stage ಮಾಡಿ:
     ```bash
     git add <file_name>
     ```
  3. ಮರ್ಜ್ ಪೂರ್ಣಗೊಳಿಸಲು commit ಮಾಡಿ:
     ```bash
     git commit -m "resolved merge conflict"
     ```
     - **ನೆನಪಿಡಿ:** ಇದನ್ನು **ನೀವು ಈಗ ಇರುವ `main` ಬ್ರಾಂಚ್‌ನಲ್ಲೇ** commit ಮಾಡಿ—ಬೇರೆ ಬ್ರಾಂಚ್‌ಗೆ switch ಆಗಿ ಮತ್ತೆ merge ಮಾಡುವ ಅಗತ್ಯವಿಲ್ಲ!
- ಮರ್ಜ್ ಬೇಡ ಅನ್ನಿಸಿದರೆ ಮಧ್ಯದಲ್ಲೇ ರದ್ದು ಮಾಡಲು:
  ```bash
  git merge --abort
  ```

#### ಮರ್ಜ್ ಆದ ಮೇಲೆ ಹಳೆ ಬ್ರಾಂಚ್ ಡಿಲೀಟ್ ಮಾಡಲು (Optional):
```bash
git branch -d <branch_name>
```
------------------------------------------------------------------------------------------------

### connecting git with git hub (Git ಮತ್ತು GitHub ಜೋಡಿಸುವುದು)

#### Step 1: GitHub ಗೆ ಲಿಂಕ್ ಮಾಡಿ (ಒಂದು ಬಾರಿ ಮಾತ್ರ)
1. GitHub ನಲ್ಲಿ ಹೊಸ Repository ಕ್ರಿಯೇಟ್ ಮಾಡಿ (ಅಲ್ಲಿ ಒಂದು HTTPS/SSH URL ಸಿಗುತ್ತದೆ).
2. ನಿಮ್ಮ ಲೋಕಲ್ repo ನಲ್ಲಿ ಈ ಕಮಾಂಡ್ ರನ್ ಮಾಡಿ:
   ```bash
   git remote add origin <GitHub-repo-URL>
   ```
   - `origin` ಅಂದರೆ ನಿಮ್ಮ GitHub repo ಗೆ ಕೊಟ್ಟಿರುವ ಶಾರ್ಟ್ ಹೆಸರು (nickname).
3. ಸರಿಯಾಗಿ ಲಿಂಕ್ ಆಗಿದೆಯಾ ಅಂತ ಚೆಕ್ ಮಾಡಲು:
   ```bash
   git remote -v
   ```
4. ಮೊದಲ ಬಾರಿ ಕೋಡ್ ಕಳಿಸಲು:
   ```bash
   git push -u origin main
   ```
   - `-u` ಹಾಕುವುದರಿಂದ `main` ಮತ್ತು `origin/main` ಲಿಂಕ್ ಆಗುತ್ತವೆ—ಮುಂದೆ ಪ್ರತಿ ಸಲ ಬರೀ `git push` ಅಥವಾ `git pull` ಅಷ್ಟೇ ಸಾಕು!

---

#### Step 2: `git push` (ನಿಮ್ಮ ಕೋಡ್ GitHub ಗೆ ಕಳಿಸಲು)
```bash
git push
```
- **ಯಾವಾಗ ಬಳಸಬೇಕು?** ನೀವು ಲೋಕಲ್ ಆಗಿ `git commit` ಮಾಡಿದ ಮೇಲೆ, ಆ commit ಗಳನ್ನು GitHub ಗೆ ಅಪ್‌ಲೋಡ್ ಮಾಡಲು.
- ಬೇರೆಯವರೂ ನಿಮ್ಮ ಹೊಸ ಕೋಡ್ ನೋಡಲು/ಪಡೆಯಲು `git push` ಮಾಡಲೇಬೇಕು.

---

#### Step 3: `git fetch` (ಚೆಕ್ ಮಾಡಲು ಮಾತ್ರ — ಕೋಡ್ ಬದಲಾಗಲ್ಲ!)
```bash
git fetch
```
- **ಯಾವಾಗ ಬಳಸಬೇಕು?** GitHub ನಲ್ಲಿ ಯಾರಾದರೂ ಹೊಸ commit ಹಾಕಿದ್ದಾರಾ ಅಂತ **ಸೇಫ್ ಆಗಿ ಚೆಕ್ ಮಾಡಲು** (ನಿಮ್ಮ ಈಗಿನ ಕೋಡ್‌ಗೆ ಯಾವುದೇ ತೊಂದರೆ ಆಗದೆ).
- **`git fetch` ಎಲ್ಲಿ ಸ್ಟೋರ್ ಆಗುತ್ತದೆ?**  
  - ಇದು ನಿಮ್ಮ working folder ಅಥವಾ ಲೋಕಲ್ `main` ಬ್ರಾಂಚ್‌ಗೆ **ಸೇರಿಸುವುದಿಲ್ಲ**.  
  - ಬದಲಾಗಿ, `.git` ಫೋಲ್ಡರ್ ಒಳಗಿರುವ **`origin/main`** (remote-tracking branch) ನಲ್ಲಿ ಡೌನ್‌ಲೋಡ್ ಮಾಡಿ ಸ್ಟೋರ್ ಮಾಡುತ್ತದೆ.
- ಡೌನ್‌ಲೋಡ್ ಆದ **ಹೊಸ** ಬದಲಾವಣೆಗಳನ್ನು ಮಾತ್ರ ನೋಡಲು:
  ```bash
  git log main..origin/main --oneline   # GitHub ನಲ್ಲಿರುವ ಹೊಸ commit ಗಳ ಪಟ್ಟಿ ಮಾತ್ರ
  git diff main origin/main             # ಲೋಕಲ್ main ಮತ್ತು origin/main ನಡುವಿನ ಲೈನ್-ಬೈ-ಲೈನ್ ವ್ಯತ್ಯಾಸ
  ```

---

#### Step 4: `git merge origin/main` (Fetch ಮಾಡಿದ್ದನ್ನು ಲೋಕಲ್‌ಗೆ ಸೇರಿಸಲು)
```bash
git switch main
git merge origin/main
```
- **ಯಾವಾಗ ಬಳಸಬೇಕು?** ನೀವು `git fetch` ಮಾಡಿ `origin/main` ನಲ್ಲಿ ಏನು ಬದಲಾಗಿದೆ ಅಂತ ನೋಡಿದ ಮೇಲೆ, **"ಸರಿ ಇದೆ, ಈಗ ನನ್ನ ಲೋಕಲ್ `main` ಗೆ ಸೇರಿಸು"** ಅಂತ ಹೇಳಲು ಬಳಸುತ್ತೇವೆ.

---

#### Step 5: `git pull` (Fetch + Merge ಒಂದೇ ಸಲಕ್ಕೆ!)
```bash
git pull
```
- **ಯಾವಾಗ ಬಳಸಬೇಕು?** GitHub ನಿಂದ ಹೊಸ ಬದಲಾವಣೆಗಳನ್ನು ನೇರವಾಗಿ ನಿಮ್ಮ ಲೋಕಲ್ ಬ್ರಾಂಚ್‌ಗೆ ತರಬೇಕೆಂದಾಗ.
- **ನೆನಪಿಡಲು ಸುಲಭ:**
  ```text
  git pull  =  git fetch  +  git merge origin/main
  ```

---

#### ಒಂದೇ ನೋಟದಲ್ಲಿ (Quick Memory Rule):
- **ನಿಮ್ಮ ಕೆಲಸ GitHub ಗೆ ಕಳಿಸಲು:** `git push`
- **GitHub ನಿಂದ ಸೇಫ್ ಆಗಿ ಡೌನ್‌ಲೋಡ್ ಮಾಡಿ ಮೊದಲು ನೋಡಲು:** `git fetch` (ಸ್ಟೋರ್ ಆಗುವುದು `origin/main` ನಲ್ಲಿ) → ಆಮೇಲೆ ಸೇರಿಸಲು `git merge origin/main`
- **GitHub ನಿಂದ ನೇರವಾಗಿ ಅಪ್‌ಡೇಟ್ ತರಲು:** `git pull`

------------------------------------------------------------------------------------------------
## git pull (GitHub ನಿಂದ ಹೊಸ ಬದಲಾವಣೆಗಳನ್ನು ತರುವುದು)
```bash
git pull
```
*(ಅಥವಾ ನಿರ್ದಿಷ್ಟ ಬ್ರಾಂಚ್‌ಗೆ: `git pull origin main`)*

- **ಏನು ಮಾಡುತ್ತದೆ?** GitHub (remote) ನಲ್ಲಿ ಇರುವ ಹೊಸ commit ಗಳನ್ನು ಡೌನ್‌ಲೋಡ್ ಮಾಡಿ, **ತಕ್ಷಣ ನಿಮ್ಮ ಈಗಿನ ಲೋಕಲ್ ಬ್ರಾಂಚ್‌ಗೆ ಸೇರಿಸುತ್ತದೆ**.
- **ಸರಳ ಸೂತ್ರ (Formula):**
  ```text
  git pull  =  git fetch  +  git merge
  ```
- **ಯಾವಾಗ ಬಳಸಬೇಕು?**
  - ನಿಮ್ಮ ಟೀಮ್‌ನವರು ಅಥವಾ ನೀವು ಬೇರೆ ಕಂಪ್ಯೂಟರ್‌ನಿಂದ GitHub ಗೆ ಹೊಸ ಕೋಡ್ `push` ಮಾಡಿದ್ದಾಗ, ನಿಮ್ಮ ಲ್ಯಾಪ್‌ಟಾಪ್ ಅನ್ನು ಅಪ್‌ಡೇಟ್ ಮಾಡಿಕೊಳ್ಳಲು.
  - ಹೊಸ ಕೆಲಸ ಶುರು ಮಾಡುವ ಮುನ್ನ `git pull` ಮಾಡುವುದು ಒಳ್ಳೆಯ ಅಭ್ಯಾಸ (ಇದರಿಂದ ನಿಮ್ಮ ಹತ್ತಿರ ಯಾವಾಗಲೂ ಲೇಟೆಸ್ಟ್ ಕೋಡ್ ಇರುತ್ತದೆ).
- **ನೆನಪಿಡಿ:**
  - ನಿಮ್ಮ ಲೋಕಲ್‌ನಲ್ಲಿ `commit` ಮಾಡದೆ ಹಾಗೇ ಇರುವ ಬದಲಾವಣೆಗಳಿದ್ದರೆ, ಕೆಲವೊಮ್ಮೆ `git pull` ತಡೆಯಬಹುದು—ಆಗ ಮೊದಲು `git commit` ಅಥವಾ `git stash` ಮಾಡಿ ಆಮೇಲೆ `git pull` ಮಾಡಿ.
  - ಎರಡೂ ಕಡೆ ಒಂದೇ ಲೈನ್ ಬದಲಾಗಿದ್ದರೆ **Merge Conflict** ಬರಬಹುದು (ಸರಿಪಡಿಸಿ `git add` → `git commit` ಮಾಡಿದರೆ ಮುಗಿಯಿತು).

------------------------------------------------------------------------------------------------

## Git Fork vs Git Clone (ವ್ಯತ್ಯಾಸ ಮತ್ತು ಯಾವಾಗ ಬಳಸಬೇಕು?)

### 1. Fork ಅಂದ್ರೆ ಏನು? (GitHub ನಲ್ಲಿ ಕಾಪಿ)
- ಬೇರೆಯವರ GitHub Repository ಅನ್ನು **ನಿಮ್ಮದೇ GitHub ಅಕೌಂಟ್‌ಗೆ ಕಾಪಿ** ಮಾಡಿಕೊಳ್ಳುವುದೇ **Fork**.
- *(ಗಮನಿಸಿ: `git fork` ಅಂತ Git ಕಮಾಂಡ್ ಇಲ್ಲ—ಇದು GitHub ವೆಬ್‌ಸೈಟ್‌ನ **Fork** ಬಟನ್ ಅಥವಾ `gh repo fork` ಕಮಾಂಡ್.)*
- **ಯಾವಾಗ ಬಳಸಬೇಕು?**
  - ಬೇರೆಯವರ Open-Source ಪ್ರಾಜೆಕ್ಟ್‌ನಲ್ಲಿ ಬದಲಾವಣೆ ಮಾಡಿ **Pull Request (PR)** ಕಳಿಸಬೇಕೆಂದಾಗ:
    - ನೀವು ಬೇರೆಯವರ (stranger) repo ಅನ್ನು ನೇರವಾಗಿ `git clone` ಮಾಡಿದರೂ, ಅದಕ್ಕೆ `git push` ಮಾಡಲು **ಸಾಧ್ಯವಿಲ್ಲ**—ಯಾಕೆಂದರೆ ನಿಮ್ಮ Git **ನಿಮ್ಮ GitHub ಅಕೌಂಟ್** ಗೆ ಕನೆಕ್ಟ್ ಆಗಿರುತ್ತೆ, ಅವರ repo ಗೆ ನಿಮಗೆ write ಪರ್ಮಿಷನ್ ಇರುವುದಿಲ್ಲ.
    - ನೇರವಾಗಿ `git push` ಮಾಡಲು ಹೋದರೆ GitHub ತಡೆದು ಹೀಗೆ ಎರರ್ ತೋರಿಸುತ್ತದೆ:
      ```text
      remote: Permission to <owner>/<repo>.git denied to <your-username>.
      fatal: unable to access 'https://github.com/<owner>/<repo>.git/': The requested URL returned error: 403
      ```
    - ಅದಕ್ಕಾಗಿಯೇ ಮೊದಲು **Fork** ಮಾಡಿ ನಿಮ್ಮ ಅಕೌಂಟ್‌ಗೆ ತಗೊಂಡು, ಅಲ್ಲಿಗೆ `git push` ಮಾಡಿ, ಆಮೇಲೆ ಅವರಿಗೆ **Pull Request (PR)** ಕಳಿಸುತ್ತೇವೆ!
  - ಬೇರೆಯವರ ಪ್ರಾಜೆಕ್ಟ್ ಅನ್ನು ತೆಗೆದುಕೊಂಡು ನಿಮ್ಮದೇ ಹೊಸ ಐಡಿಯಾ ಮೇಲೆ ಕೆಲಸ ಮಾಡಬೇಕೆಂದಾಗ.

---

### 2. Clone ಅಂದ್ರೆ ಏನು? (ಕಂಪ್ಯೂಟರ್‌ಗೆ ಡೌನ್‌ಲೋಡ್)
```bash
git clone <GitHub-repo-URL>
```
- GitHub ನಲ್ಲಿರುವ Repository ಅನ್ನು **ನಿಮ್ಮ ಕಂಪ್ಯೂಟರ್ (Local) ಗೆ ಡೌನ್‌ಲೋಡ್** ಮಾಡಿಕೊಳ್ಳುವುದೇ **Clone**.
- **ಯಾವಾಗ ಬಳಸಬೇಕು?**
  - ನಿಮ್ಮದೇ GitHub repo ಅಥವಾ ಟೀಮ್ repo ನಲ್ಲಿ ಕೆಲಸ ಶುರು ಮಾಡಲು ಲ್ಯಾಪ್‌ಟಾಪ್‌ಗೆ ತರಬೇಕೆಂದಾಗ.
  - ನೀವು **Fork** ಮಾಡಿದ repo ಅನ್ನು ಎಡಿಟ್ ಮಾಡಲು ಕಂಪ್ಯೂಟರ್‌ಗೆ ತರಬೇಕೆಂದಾಗ.

---

### 3. ಒಂದೇ ನೋಟದಲ್ಲಿ ವ್ಯತ್ಯಾಸ (Quick Memory Rule)

| ವಿಷಯ | **Fork** | **Clone** |
| :--- | :--- | :--- |
| **ಎಲ್ಲಿಂದ ಎಲ್ಲಿಗೆ?** | ಬೇರೆಯವರ GitHub → **ನಿಮ್ಮ GitHub** | GitHub → **ನಿಮ್ಮ ಕಂಪ್ಯೂಟರ್ (Laptop)** |
| **ಎಲ್ಲಿ ನಡೆಯುತ್ತೆ?** | Cloud ನಲ್ಲಿ (GitHub ಒಳಗೆ) | Local ನಲ್ಲಿ (ನಿಮ್ಮ ಟರ್ಮಿನಲ್) |
| **ನಿಮ್ಮದೇ repo ಗೆ ಬೇಕಾ?** | ಬೇಡ (ನೇರವಾಗಿ `clone` ಸಾಕು) | ಹೌದು (ಲ್ಯಾಪ್‌ಟಾಪ್‌ಗೆ ತರಲು ಬೇಕು) |

---

### 4. ರಿಯಲ್ ಪ್ರಾಜೆಕ್ಟ್‌ನಲ್ಲಿ ಹೇಗೆ ಬಳಸುತ್ತಾರೆ? (ಉದಾಹರಣೆ)
ಬೇರೆಯವರ ಪ್ರಾಜೆಕ್ಟ್‌ಗೆ ಕಾಂಟ್ರಿಬ್ಯೂಟ್ ಮಾಡಬೇಕೆಂದರೆ:
1. ಮೊದಲು ಅವರ repo ಅನ್ನು **Fork** ಮಾಡಿ (ನಿಮ್ಮ GitHub ಗೆ ಕಾಪಿ ಬರುತ್ತೆ).
2. ನಿಮ್ಮ GitHub ಇಂದ **`git clone <your-fork-URL>`** ಮಾಡಿ ಕಂಪ್ಯೂಟರ್‌ಗೆ ತಗೊಳ್ಳಿ.
3. ಕೋಡ್ ಎಡಿಟ್ ಮಾಡಿ `git add` → `git commit` → `git push` ಮಾಡಿ.
4. ಕೊನೆಗೆ GitHub ನಲ್ಲಿ ಅವರಿಗೆ **Pull Request (PR)** ಕಳಿಸಿ!
5. ನೀವು Pull Request ಕಳಿಸಿದ ಮೇಲೆ, ಆ repo ಮಾಲೀಕರು (owner) ನಿಮ್ಮ ಕೋಡ್ ಅನ್ನು ರಿವ್ಯೂ ಮಾಡಿ, ಸರಿ ಇದ್ದರೆ ತಮ್ಮ `main` ಬ್ರಾಂಚ್ ಜೊತೆ **Merge** ಮಾಡುತ್ತಾರೆ.