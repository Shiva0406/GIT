# Git & GitHub: Zero to Advanced — Practical Course

**Environment:** Git Bash on Windows or Ubuntu on EC2  
**Style:** copy, paste, execute, inspect, practise  
**Important:** Run the sections in order. Commands that begin with `$` are shell commands; do not type the `$`.

---

# How Git works

Git is a distributed version-control system. It records snapshots of files so you can inspect history, compare changes, work on parallel features, and collaborate.

Git and GitHub are different:
- **Git** is the version-control tool running on your computer.
- **GitHub** is a hosting and collaboration platform for Git repositories.

## The three local areas

```text
Working directory  --git add-->  Staging area  --git commit-->  Local repository
     edit files                    prepare snapshot              save snapshot

Local repository  --git push-->  Remote repository (GitHub)
Remote repository  --git fetch--> Local repository (remote-tracking refs)
Remote changes     --git pull-->  Fetch + integrate into current branch
```

- Working directory: files you are editing.
- Staging area/index: exact changes selected for the next commit.
- Local repository: committed history stored in `.git`.
- Remote repository: another copy, often hosted on GitHub.

A commit is a snapshot, not simply a save button. Git stores objects and links commits to parent commits.

# Section 0 — Prepare a safe practice workspace

Use a new folder so existing work is not affected.

```bash
mkdir -p ~/git-zero-to-advanced
cd ~/git-zero-to-advanced
pwd
```

Create sample project files:

```bash
mkdir -p app docs scripts
cat > README.md <<'EOF'
# DevOps Demo
A sample project for learning Git.
EOF

cat > app/index.html <<'EOF'
<!doctype html>
<html>
  <head><title>Git Practice</title></head>
  <body><h1>Hello Git</h1></body>
</html>
EOF

cat > app/config.txt <<'EOF'
APP_NAME=devops-demo
APP_ENV=development
PORT=8080
EOF

cat > docs/notes.txt <<'EOF'
Git tracks project history.
Git helps teams collaborate.
EOF

cat > scripts/deploy.sh <<'EOF'
#!/usr/bin/env bash
# Sample deployment script used for Git practice.
echo "Deploying demo application..."
EOF
chmod +x scripts/deploy.sh

find . -maxdepth 3 -type f -print
```

**Expected idea:** you have a project with a README, application file, configuration, notes, and script.

### Section 0 command table

| Command | Meaning | When to use |
|---|---|---|
| `pwd` | Print current directory | Confirm where you are |
| `mkdir -p DIR` | Create directory and parents | Create project folders |
| `cd DIR` | Change directory | Move into a project |
| `ls -la` | List files including hidden files | Inspect project contents |
| `find . -type f` | List files recursively | Inspect sample project |
| `cat FILE` | Print file contents | Read a text file |
| `chmod +x FILE` | Make file executable | Run shell scripts |

**Practice:** create `logs/` and `logs/app.log`, then use `ls -la` and `find` to inspect them.

---

# Section 1 — Install Git and configure it

Check whether Git is installed:

```bash
git --version
```

If it is missing:
- Windows: install Git for Windows from https://git-scm.com/download/win, then open Git Bash.
- Ubuntu EC2:

```bash
sudo apt update
sudo apt install -y git
git --version
```

Set the identity that will be recorded in your commits. Use your own name and email:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

Inspect settings:

```bash
git config --global --list
git config --list
git config user.name
git config user.email
git config --show-origin --list
```

Understand configuration scopes:
- `--system`: applies to the whole machine; usually requires administrator privileges.
- `--global`: applies to your operating-system user.
- Local repository config: applies only to the current repository and overrides global settings.
- Command-line config: applies to that command and has the highest precedence.

Set a repository-only email (run inside a Git repository):

```bash
git config user.email "project-email@example.com"
git config --local --list
```

Remove that local override:

```bash
git config --unset user.email
```

Get help:

```bash
git help
git help config
git config --help
git status -h
```

### Section 1 command table

| Command | Meaning | When to use |
|---|---|---|
| `git --version` | Show installed Git version | Verify installation |
| `git config --global user.name "Name"` | Set global commit author name | First-time setup |
| `git config --global user.email "email"` | Set global commit email | First-time setup |
| `git config --global --list` | Show global settings | Check configuration |
| `git config --local --list` | Show repository settings | Debug repo-specific settings |
| `git config --show-origin --list` | Show settings and their source files | Find where a value came from |
| `git config --unset KEY` | Remove a setting | Remove an incorrect override |
| `git help COMMAND` | Open command help | Learn command options |

**Practice:** set your name/email, inspect them, then set a different local email in a test repository and observe the override.

---

# Section 2 — Initialize a repository

A repository is a project Git is tracking. The `.git` directory stores repository metadata, objects, refs, and configuration.

```bash
cd ~/git-zero-to-advanced
git init
git status
ls -la
```

`git init` creates `.git`; it does not automatically commit or upload your files.

Inspect repository information:

```bash
git rev-parse --show-toplevel
git rev-parse --is-inside-work-tree
git rev-parse --git-dir
git status --short
```

Create a first commit:

```bash
git add README.md app/index.html app/config.txt docs/notes.txt scripts/deploy.sh
git status
git commit -m "Initial project structure"
git status
```

Inspect history:

```bash
git log
git log --oneline
git log --oneline --decorate --all --graph
git show
git show --stat
```

### What happens?

1. `git init` creates repository metadata.
2. Files begin as untracked.
3. `git add` puts selected file content into the index.
4. `git commit` creates a commit from the staged snapshot.
5. `git status` reports differences between working tree, index, and current commit.

### Section 2 command table

| Command | Meaning | When to use |
|---|---|---|
| `git init` | Initialize repository | Start tracking a project |
| `git status` | Show working tree and index state | Before/after Git operations |
| `git status --short` | Compact status | Quick checks |
| `git rev-parse --show-toplevel` | Show repository root | Confirm current repo |
| `git add FILE` | Stage file content | Prepare a file for commit |
| `git commit -m "MSG"` | Create commit | Save staged snapshot |
| `git log` | Show commit history | Review history |
| `git log --oneline` | Compact history | Quick history scan |
| `git show` | Show a commit and its changes | Inspect a commit |

**Practice:** create `docs/git-basics.txt`, stage it, commit it, and verify the commit with `git log --oneline`.

---

# Section 3 — Working directory, staging area, tracked and untracked files

A file can be:
- **Untracked:** Git has not been told to track it.
- **Tracked and unchanged:** present in the last commit and not modified.
- **Modified:** tracked file changed in the working directory.
- **Staged:** selected changes are in the index, ready for the next commit.

Create a file:

```bash
echo "First version" > app/version.txt
git status
```

It is untracked. Stage it:

```bash
git add app/version.txt
git status
```

Change it after staging:

```bash
echo "Second version" >> app/version.txt
git status
```

Now the index contains the first version while the working directory has a newer version. Stage again:

```bash
git add app/version.txt
git status
git commit -m "Add application version file"
```

Stage all changes in the current directory:

```bash
git add .
```

Stage tracked modifications and deletions (not new untracked files):

```bash
git add -u
```

Interactively choose parts of changes:

```bash
git add -p
```

Unstage a file but keep its working-directory changes:

```bash
git restore --staged app/version.txt
```

If the file is staged as a new file, this removes it from the index but leaves it on disk as untracked.

Unstage everything:

```bash
git restore --staged .
```

Older equivalent often seen in tutorials:

```bash
git reset HEAD -- app/version.txt
```

Prefer `git restore --staged` for clarity when learning.

### Important difference

- `git restore --staged FILE`: remove selected changes from staging; keep working file.
- `git restore FILE`: replace working file with the staged version (or `HEAD` if no staged version); this can discard unstaged edits.
- `git reset`: move the current branch pointer and/or update the index depending on mode. Learn it carefully in Section 7.

### Section 3 command table

| Command | Meaning | When to use |
|---|---|---|
| `git status` | Show file states | Understand what Git sees |
| `git add FILE` | Stage a file | Prepare selected file |
| `git add .` | Stage changes under current directory | Stage a project change set |
| `git add -A` | Stage additions, modifications, deletions across worktree | Stage all changes |
| `git add -u` | Stage tracked modifications/deletions | Ignore new untracked files |
| `git add -p` | Stage selected change hunks | Commit only part of a file |
| `git restore --staged FILE` | Unstage file | Correct accidental staging |
| `git restore --staged .` | Unstage all | Clear index selection |
| `git ls-files` | List tracked/index files | Inspect files known to Git |

**Practice:**
1. Modify `docs/notes.txt`.
2. Run `git status`.
3. Stage it and run `git status`.
4. Modify it again without staging.
5. Observe both staged and unstaged changes.
6. Use `git add` again and commit.

---

# Section 4 — Commit history and commit messages

A commit records the staged snapshot, author/committer metadata, message, and parent commit.

```bash
echo "Commit practice" >> docs/notes.txt
git add docs/notes.txt
git commit -m "Update Git learning notes"
```

Useful history views:

```bash
git log
git log --oneline
git log --oneline --decorate
git log --graph --oneline --all
git log -5
git log --author="Your Name"
git log --since="2 weeks ago"
git log -- app/index.html
```

Inspect a specific commit:

```bash
git show COMMIT_ID
git show --stat COMMIT_ID
git show --name-only COMMIT_ID
```

`HEAD` means the current commit (or current branch position).

```bash
git show HEAD
git show HEAD~1
git show HEAD^
```

Amend the latest commit (only do this when the commit has not been shared, unless you understand the consequences):

```bash
echo "Amend practice" >> docs/notes.txt
git add docs/notes.txt
git commit --amend -m "Improve Git learning notes"
```

Amend only the message:

```bash
git commit --amend -m "Correct commit message"
```

**Warning:** amending creates a replacement commit with a different ID. If the old commit was pushed and others may have based work on it, coordinate before rewriting shared history.

### Section 4 command table

| Command | Meaning | When to use |
|---|---|---|
| `git commit -m "MSG"` | Commit staged changes | Save a logical change |
| `git commit` | Open editor for message | Write a detailed message |
| `git commit --amend` | Replace latest commit | Fix last commit before sharing |
| `git log` | Full history | Review project history |
| `git log --oneline` | One-line history | Quick inspection |
| `git log --graph --oneline --all` | Graph all visible branches | Understand branch structure |
| `git show COMMIT` | Inspect commit | Review exact changes |
| `git show --stat COMMIT` | Show file-change summary | Review commit scope |
| `git log -- FILE` | History of one file | Track file evolution |

**Practice:** make two commits, inspect both with `git show`, then amend the latest commit message.

---

# Section 5 — Compare changes with git diff

`git diff` compares content. It does not stage or commit anything.

```bash
echo "Change one" >> docs/notes.txt
git diff
```

This compares working directory against staging area.

Stage the file:

```bash
git add docs/notes.txt
git diff
git diff --staged
```

- `git diff`: unstaged changes (working tree vs index).
- `git diff --staged`: staged changes (index vs current commit).
- `git diff HEAD`: all working-tree changes compared with current commit, including staged and unstaged differences.

Compare two commits:

```bash
git diff COMMIT_A COMMIT_B
```

Compare one file:

```bash
git diff HEAD -- docs/notes.txt
```

See only file names or summary:

```bash
git diff --name-only
git diff --stat
git diff --staged --stat
```

Discard the test change only if you do not need it:

```bash
git restore docs/notes.txt
```

### Section 5 command table

| Command | Meaning | When to use |
|---|---|---|
| `git diff` | Working tree vs index | Review unstaged edits |
| `git diff --staged` | Index vs HEAD | Review what will be committed |
| `git diff HEAD` | Working tree vs HEAD | Review all local changes |
| `git diff A B` | Compare two commits/refs | Compare versions |
| `git diff -- FILE` | Compare one file | Focus on one file |
| `git diff --stat` | Show change summary | Review scope quickly |
| `git diff --name-only` | Show changed file names | Identify changed files |

**Practice:** edit a file, inspect `git diff`, stage it, inspect `git diff --staged`, then commit.

---

# Section 6 — File operations: rm, restore, mv, clean

Create a test file:

```bash
echo "temporary" > app/temp.txt
git add app/temp.txt
git commit -m "Add temporary file"
```

Remove a tracked file from Git and disk:

```bash
git rm app/temp.txt
git status
git commit -m "Remove temporary file"
```

Remove a file from Git tracking but keep it on disk:

```bash
echo "local-only" > app/local-secret-example.txt
git add app/local-secret-example.txt
git commit -m "Add local example file"
git rm --cached app/local-secret-example.txt
```

`git rm --cached` stages removal from the repository but leaves the working copy on disk. Commit the removal if you want it removed from future repository snapshots. It does not erase the file from old commits.

Rename/move a tracked file:

```bash
git mv app/config.txt app/app-config.txt
git status
git commit -m "Rename application config"
```

Restore unstaged changes from the index:

```bash
git restore app/app-config.txt
```

Restore a staged file from `HEAD` (this changes the index; use carefully):

```bash
git restore --source=HEAD --staged --worktree app/app-config.txt
```

Remove untracked files (preview first):

```bash
git clean -n
```

Remove untracked files:

```bash
git clean -f
```

Remove untracked files and directories (preview first):

```bash
git clean -nd
git clean -fd
```

**Warning:** `git clean` permanently deletes untracked files from the working directory. Always run the dry-run form first.

### Section 6 command table

| Command | Meaning | When to use |
|---|---|---|
| `git rm FILE` | Stage deletion and remove file from disk | Delete tracked file |
| `git rm --cached FILE` | Stage untracking but keep local file | Stop tracking generated/local file |
| `git mv OLD NEW` | Move/rename and stage change | Rename tracked file |
| `git restore FILE` | Discard unstaged edits to file | Return to staged/committed version |
| `git restore --staged FILE` | Unstage file | Keep working copy, remove from index |
| `git clean -n` | Preview untracked file deletion | Check before cleaning |
| `git clean -f` | Delete untracked files | Remove disposable untracked files |
| `git clean -nd` | Preview untracked files/directories | Inspect cleanup |
| `git clean -fd` | Delete untracked files/directories | Clean generated files |

**Practice:** create a tracked file, delete it with `git rm`, then create another tracked file and use `git rm --cached`. Compare `ls` and `git status`.

---

# Section 7 — Reset, revert, and recovery

These commands are important and can be destructive. Practise in this learning repository, not in production.

## `git reset` modes

- `--soft`: move current branch/HEAD; keep index and working files.
- `--mixed` (default): move branch/HEAD; reset index; keep working files.
- `--hard`: move branch/HEAD and reset index and working files. Uncommitted changes can be lost.

Create three commits:

```bash
echo "one" > app/reset-demo.txt
git add app/reset-demo.txt
git commit -m "Reset demo one"

echo "two" >> app/reset-demo.txt
git add app/reset-demo.txt
git commit -m "Reset demo two"

echo "three" >> app/reset-demo.txt
git add app/reset-demo.txt
git commit -m "Reset demo three"

git log --oneline -3
```

Try soft reset:

```bash
git reset --soft HEAD~1
git status
git log --oneline -3
```

The last commit is removed from the current branch history, but its changes remain staged.

Commit again, then try mixed reset:

```bash
git commit -m "Recreate third demo commit"
git reset --mixed HEAD~1
git status
```

The changes remain in the working directory but are unstaged.

To understand hard reset, first ensure you have no work you need. Then:

```bash
git reset --hard HEAD
```

This discards tracked working-tree and index changes and resets to the current commit.

## `git revert`

`git revert` creates a new commit that reverses an earlier commit. It preserves shared history and is generally safer for changes already pushed.

```bash
git log --oneline
git revert COMMIT_ID
```

For the latest commit:

```bash
git revert HEAD
```

If an editor opens, save and close it to complete the revert. To cancel an in-progress revert:

```bash
git revert --abort
```

## `git reflog`

Reflog records recent movements of local HEAD/branch references. It can help find commits after a reset or amend.

```bash
git reflog
git log --oneline
```

If you identify the correct lost commit, create a recovery branch before doing anything else:

```bash
git branch recovery-branch COMMIT_ID
git switch recovery-branch
```

Do not blindly reset to a reflog entry. Inspect it first.

### Section 7 command table

| Command | Meaning | When to use |
|---|---|---|
| `git reset --soft HEAD~1` | Undo latest commit, keep changes staged | Rework a local commit |
| `git reset HEAD~1` | Mixed reset: undo commit, keep changes unstaged | Rework local commit and staging |
| `git reset --hard HEAD` | Discard tracked local changes | Return exactly to current commit |
| `git reset -- FILE` | Unstage file (legacy style) | Remove file from index |
| `git revert COMMIT` | Create inverse commit | Undo a shared commit safely |
| `git revert HEAD` | Revert latest commit | Reverse latest change |
| `git revert --abort` | Cancel revert in progress | Resolve failed/conflicted revert |
| `git reflog` | Show local reference movements | Find previous HEAD positions |
| `git branch recovery NAME COMMIT` | Create recovery branch at commit | Protect recovered work |

**Practice:** create three commits in a disposable repository. Compare soft, mixed, and hard reset. Then use `git revert` to undo a commit without rewriting history.

---

# Section 8 — Branching

A branch is a movable pointer to a commit. Branches let developers work independently without changing the main line of development.

List branches:

```bash
git branch
git branch -a
git branch -vv
```

Create and switch:

```bash
git branch feature/login
git switch feature/login
```

Create and switch in one command:

```bash
git switch -c feature/profile
```

Make a change on a feature branch:

```bash
echo "Login feature" > app/login.txt
git add app/login.txt
git commit -m "Add login feature"
```

Switch back:

```bash
git switch main
```

If your default branch is named `master`, use `master` instead of `main`.

Rename current branch:

```bash
git branch -m feature/profile feature/user-profile
```

Delete merged branch:

```bash
git branch -d feature/login
```

Force-delete an unmerged branch (can discard branch-only work):

```bash
git branch -D feature/old-experiment
```

### `switch` vs `checkout`

- `git switch` is focused on changing branches.
- `git checkout` is older and can switch branches or restore files. It is still common in older documentation and scripts.
- For learning, prefer `git switch` for branches and `git restore` for file restoration.

### Section 8 command table

| Command | Meaning | When to use |
|---|---|---|
| `git branch` | List local branches | See local branches |
| `git branch NAME` | Create branch | Start feature work |
| `git switch NAME` | Switch branch | Move between workstreams |
| `git switch -c NAME` | Create and switch | Start a new feature |
| `git checkout NAME` | Older branch-switch command | Maintain older workflows |
| `git branch -a` | List local and remote-tracking branches | Inspect remote branches |
| `git branch -vv` | Show upstream and ahead/behind info | Check tracking state |
| `git branch -m OLD NEW` | Rename branch | Correct branch name |
| `git branch -d NAME` | Delete merged branch | Clean up completed work |
| `git branch -D NAME` | Force-delete branch | Remove abandoned branch carefully |

**Practice:** create `feature/header`, change `app/index.html`, commit, switch to main, and confirm the feature file/change is not part of main until merged.

---

# Section 9 — Merge and merge conflicts

Merging integrates another branch into the current branch. You normally switch to the destination branch first.

```bash
git switch main
git merge feature/login
```

If Git can move the branch pointer forward without creating a merge commit, that is a fast-forward merge. If both branches have new commits, Git may create a merge commit.

Create a conflict safely:

```bash
git switch -c feature/title
echo "<h1>Feature title</h1>" > app/title.html
git add app/title.html
git commit -m "Add feature title"

git switch main
echo "<h1>Main title</h1>" > app/title.html
git add app/title.html
git commit -m "Add main title"

git merge feature/title
```

If the same lines conflict, Git pauses and marks the conflict in the file. Open the file and choose the final content, removing markers:

```text
<<<<<<< HEAD
main branch version
=======
feature branch version
>>>>>>> feature/title
```

After editing:

```bash
git add app/title.html
git status
git commit
```

Abort a merge before completing it:

```bash
git merge --abort
```

Inspect merge history:

```bash
git log --oneline --graph --decorate --all
```

### Section 9 command table

| Command | Meaning | When to use |
|---|---|---|
| `git merge BRANCH` | Merge branch into current branch | Integrate completed work |
| `git merge --no-ff BRANCH` | Force a merge commit | Preserve explicit merge record |
| `git merge --ff-only BRANCH` | Allow only fast-forward merge | Prevent automatic merge commits |
| `git merge --abort` | Cancel merge in progress | Start conflict resolution again |
| `git status` | Show conflicted files | Identify conflict state |
| `git log --graph --oneline --all` | Visualize commit graph | Understand merge history |

**Practice:** create two branches, edit the same line differently, merge, resolve the conflict, stage, and complete the merge.

---

# Section 10 — GitHub and remote repositories

A remote is a named URL for another Git repository. `origin` is only a conventional name; it is not a special Git keyword.

Create an empty repository on GitHub. Do not initialize it with a README if you already have a local repository with commits.

Connect local repo:

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote -v
```

Rename a remote:

```bash
git remote rename origin github
```

Remove a remote:

```bash
git remote remove github
```

If needed, add `origin` again:

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

Push first time:

```bash
git branch -M main
git push -u origin main
```

`-u` sets the upstream relationship so future `git push` and `git pull` can usually omit remote and branch.

Inspect remote details:

```bash
git remote show origin
git branch -vv
```

Fetch remote changes without integrating:

```bash
git fetch origin
```

Pull changes (fetch + integrate):

```bash
git pull
```

Push new commits:

```bash
git push
```

Clone a repository:

```bash
cd ~
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
```

Clone into a custom folder:

```bash
git clone https://github.com/USERNAME/REPOSITORY.git my-project
```

### Authentication

For GitHub, use browser-based authentication through Git Credential Manager or configure SSH keys. Do not put passwords or personal access tokens directly in shell commands, scripts, Git remote URLs, or committed files.

Typical SSH remote:

```bash
git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
ssh -T git@github.com
```

Only use SSH after creating and registering a public SSH key with GitHub. Never share your private key.

### Section 10 command table

| Command | Meaning | When to use |
|---|---|---|
| `git remote -v` | List remote names and URLs | Verify remote |
| `git remote add origin URL` | Add remote | Connect local repo to GitHub |
| `git remote set-url origin URL` | Change remote URL | Fix wrong repository URL |
| `git remote rename OLD NEW` | Rename remote | Change remote label |
| `git remote remove NAME` | Remove remote config | Disconnect remote |
| `git fetch origin` | Download remote refs/objects without integrating | Inspect remote updates safely |
| `git pull` | Fetch and integrate | Update current branch |
| `git push` | Upload local commits | Publish work |
| `git push -u origin main` | Push and set upstream | First push of branch |
| `git clone URL` | Copy remote repository locally | Start working on existing project |
| `git remote show origin` | Show remote tracking information | Diagnose remote configuration |

**Practice:** create a GitHub repository, push your practice project, edit README on GitHub, run `git fetch`, inspect `git log --all`, then `git pull`.

---

# Section 11 — Fetch, pull, tracking branches, and collaboration

Understand these terms:
- `origin`: common name for your main remote.
- `origin/main`: local remote-tracking reference representing the last fetched state of remote main.
- `main`: your local branch.
- Upstream: the remote branch your local branch tracks.

Fetch and inspect:

```bash
git fetch origin
git branch -a
git log --oneline --graph --all
git status -sb
```

Compare local main with remote-tracking main:

```bash
git log --oneline main..origin/main
git log --oneline origin/main..main
git diff main origin/main
```

- `main..origin/main`: commits reachable from remote-tracking branch but not local main.
- `origin/main..main`: commits reachable from local main but not remote-tracking branch.

Set upstream:

```bash
git branch --set-upstream-to=origin/main main
```

Pull with explicit strategy if your team requires it:

```bash
git pull --ff-only
```

Rebase-based pull (only when consistent with team policy):

```bash
git pull --rebase
```

Push a feature branch:

```bash
git push -u origin feature/login
```

Delete remote branch after merge:

```bash
git push origin --delete feature/login
```

### Team workflow

1. Clone repository.
2. Update main.
3. Create feature branch.
4. Make small commits.
5. Push feature branch.
6. Open Pull Request (PR) on GitHub.
7. Review and run CI checks.
8. Merge PR according to team policy.
9. Update local main and delete old feature branch.

### Section 11 command table

| Command | Meaning | When to use |
|---|---|---|
| `git fetch origin` | Download remote updates | Review before integrating |
| `git status -sb` | Compact branch status | Check ahead/behind |
| `git branch -a` | Show local and remote-tracking branches | Find remote branches |
| `git branch --set-upstream-to=origin/main main` | Set tracking branch | Configure default push/pull |
| `git pull --ff-only` | Pull only if fast-forward possible | Avoid surprise merge commits |
| `git pull --rebase` | Fetch then rebase local commits | Keep linear history when team agrees |
| `git push -u origin BRANCH` | Publish branch and set upstream | First feature push |
| `git push origin --delete BRANCH` | Delete remote branch | Clean up merged branch |

**Practice:** use two clones of the same GitHub repository to simulate two developers. Make a change in clone A, push it, then fetch/pull in clone B.

---

# Section 12 — Rebase and cherry-pick

## Rebase

Rebase replays commits from your branch on top of another base commit. It creates new commit IDs for replayed commits.

```bash
git switch feature/login
git fetch origin
git rebase origin/main
```

If conflicts occur:
1. Edit conflicted files.
2. `git add FILE`
3. `git rebase --continue`

Cancel:

```bash
git rebase --abort
```

Skip the current commit only when you understand why:

```bash
git rebase --skip
```

Interactive rebase of recent commits:

```bash
git rebase -i HEAD~3
```

Interactive rebase can reword, reorder, squash, edit, or drop commits. Do not rewrite commits already shared with teammates unless coordinated.

## Cherry-pick

Apply a specific commit onto the current branch:

```bash
git switch main
git cherry-pick COMMIT_ID
```

Continue after conflict:

```bash
git add FILE
git cherry-pick --continue
```

Abort:

```bash
git cherry-pick --abort
```

### Section 12 command table

| Command | Meaning | When to use |
|---|---|---|
| `git rebase BRANCH` | Replay current commits onto branch | Update feature branch |
| `git rebase -i HEAD~N` | Interactive rebase | Clean local commit history |
| `git rebase --continue` | Continue after resolving conflict | Complete rebase |
| `git rebase --abort` | Cancel rebase | Return to pre-rebase state |
| `git rebase --skip` | Skip current replayed commit | Only when intentionally dropping it |
| `git cherry-pick COMMIT` | Apply one commit to current branch | Bring a specific fix across branches |
| `git cherry-pick --continue` | Continue cherry-pick | Complete after conflict |
| `git cherry-pick --abort` | Cancel cherry-pick | Return to pre-operation state |

**Practice:** create a feature commit, create another branch, and cherry-pick that commit onto it. Then practise rebase on local-only commits.

---

# Section 13 — Stash, tags, and release management

## Stash

Stash temporarily stores local modifications so you can switch branches without committing them.

```bash
echo "unfinished work" >> docs/notes.txt
git status
git stash push -m "WIP notes update"
git status
git stash list
```

Apply latest stash but keep it in stash list:

```bash
git stash apply
```

Apply and remove latest stash entry:

```bash
git stash pop
```

Apply a specific stash:

```bash
git stash apply stash@{0}
```

Delete a stash:

```bash
git stash drop stash@{0}
```

Delete all stashes:

```bash
git stash clear
```

Stash untracked files too:

```bash
git stash push -u -m "WIP including untracked files"
```

## Tags

Tags label a specific commit, commonly for releases.

```bash
git tag
git tag v1.0.0
git tag -a v1.1.0 -m "Release version 1.1.0"
git show v1.1.0
```

Push tags:

```bash
git push origin v1.1.0
git push origin --tags
```

Delete tag locally/remotely:

```bash
git tag -d v1.1.0
git push origin --delete v1.1.0
```

### Section 13 command table

| Command | Meaning | When to use |
|---|---|---|
| `git stash push -m "MSG"` | Save tracked local changes temporarily | Switch tasks quickly |
| `git stash push -u` | Include untracked files | Save new files too |
| `git stash list` | List stashes | Find saved work |
| `git stash apply` | Apply stash and keep it | Reapply without deleting entry |
| `git stash pop` | Apply and remove stash entry | Resume saved work |
| `git stash drop` | Delete one stash | Remove obsolete stash |
| `git stash clear` | Delete all stashes | Clean stash list carefully |
| `git tag` | List tags | Inspect releases |
| `git tag -a TAG -m "MSG"` | Create annotated tag | Mark release |
| `git push origin TAG` | Push one tag | Publish release tag |
| `git push origin --tags` | Push all tags | Publish all local tags |

**Practice:** stash an unfinished edit, switch branches, return, pop the stash, and create an annotated `v1.0.0` tag.

---

# Section 14 — .gitignore and repository hygiene

`.gitignore` tells Git which untracked paths to ignore. It does not automatically stop tracking a file already committed.

Create `.gitignore`:

```bash
cat > .gitignore <<'EOF'
# Environment files and secrets
.env
.env.*
!.env.example

# Dependencies
node_modules/
.venv/
venv/

# Build output
dist/
build/
*.log

# IDE and operating system files
.vscode/
.idea/
.DS_Store
Thumbs.db
EOF

git add .gitignore
git commit -m "Add Git ignore rules"
```

Check whether a path is ignored and why:

```bash
git check-ignore -v .env
```

If a file is already tracked, adding it to `.gitignore` is not enough. Remove it from the index while keeping it locally:

```bash
git rm --cached .env
git commit -m "Stop tracking local environment file"
```

Create a safe example file:

```bash
cat > .env.example <<'EOF'
APP_ENV=development
DATABASE_URL=replace-me
EOF
```

**Security:** never commit passwords, API keys, private keys, production credentials, or real `.env` files. If a secret was committed, removing it in a later commit does not remove it from history. Rotate/revoke the exposed secret immediately; history cleanup may also be required.

### Section 14 command table

| Command | Meaning | When to use |
|---|---|---|
| `.gitignore` patterns | Define untracked paths Git should ignore | Exclude generated/local files |
| `git check-ignore -v FILE` | Explain ignore match | Debug ignore rules |
| `git rm --cached FILE` | Stop tracking but keep local file | Ignore previously tracked file |
| `git status --ignored` | Show ignored files too | Verify ignore behavior |

**Practice:** create `.env`, add it to `.gitignore`, verify it is ignored, and create `.env.example` for teammates.

---

# Section 15 — Useful advanced commands and configuration

Inspect files tracked by Git:

```bash
git ls-files
git ls-files -s
git ls-files --others --exclude-standard
```

Search commit history:

```bash
git grep "APP_ENV"
git log -S"APP_ENV" --oneline
git blame app/app-config.txt
```

Find who changed each line:

```bash
git blame FILE
```

Check repository integrity:

```bash
git fsck
```

Show object/database size:

```bash
git count-objects -v
```

Create aliases:

```bash
git config --global alias.st "status -sb"
git config --global alias.ll "log --oneline --graph --decorate --all"
git config --global alias.last "log -1 --stat"
```

Use them:

```bash
git st
git ll
git last
```

Remove alias:

```bash
git config --global --unset alias.st
```

Inspect configuration:

```bash
git config --list
git config --show-origin --list
```

### Section 15 command table

| Command | Meaning | When to use |
|---|---|---|
| `git ls-files` | List tracked files | Inspect index |
| `git ls-files --others --exclude-standard` | List untracked, non-ignored files | Find new files |
| `git grep TEXT` | Search tracked working-tree content | Find code/config references |
| `git log -S"TEXT"` | Find commits that changed occurrence count of text | Locate when a line/value changed |
| `git blame FILE` | Show last commit per line | Investigate line history |
| `git fsck` | Check object database connectivity/integrity | Diagnose repository issues |
| `git count-objects -v` | Show object storage statistics | Inspect repository storage |
| `git config alias.NAME VALUE` | Define alias | Speed up frequent commands |

**Practice:** use `git grep` to find `APP_ENV`, `git blame` on a tracked file, and create a `git st` alias.

---

# Section 16 — Git hooks and CI/CD connection

Git hooks are scripts that run at specific Git events. Local hooks live under `.git/hooks` by default and are not automatically shared through normal commits.

Common hooks include:
- `pre-commit`: before a commit is created.
- `commit-msg`: validate commit message.
- `pre-push`: before pushing.

List hooks:

```bash
ls .git/hooks
```

Example `pre-commit` hook in Git Bash:

```bash
cat > .git/hooks/pre-commit <<'EOF'
#!/usr/bin/env bash
# Stop the commit if a file named TODO.txt is staged.
if git diff --cached --name-only | grep -q '^TODO.txt$'; then
  echo "ERROR: TODO.txt cannot be committed."
  exit 1
fi
exit 0
EOF
chmod +x .git/hooks/pre-commit
```

Hooks are local by default. Teams commonly distribute hook tooling through project setup scripts or tools such as pre-commit.

## How Git connects to CI/CD

```text
Developer edits code
       |
       v
git add + git commit
       |
       v
git push to GitHub
       |
       v
GitHub repository receives commit
       |
       v
GitHub Actions workflow starts
       |
       +--> lint / unit tests
       +--> build Docker image
       +--> scan image
       +--> push image to registry
       +--> deploy to Kubernetes
```

Git stores and transports source history. GitHub Actions is the automation platform that runs the pipeline.

### Section 16 command table

| Command / item | Meaning | When to use |
|---|---|---|
| `.git/hooks/pre-commit` | Local pre-commit script | Validate staged changes |
| `.git/hooks/commit-msg` | Local commit-message hook | Enforce message format |
| `.git/hooks/pre-push` | Local pre-push script | Run checks before push |
| `git push` | Publish commits | Trigger push-based CI workflows |

**Practice:** create the example hook, stage a `TODO.txt`, attempt a commit, then remove the file or change the hook and retry.

---

# Section 17 — Common Git errors and fixes

## 1. `fatal: not a git repository`

You are outside a repository or in the wrong folder.

```bash
pwd
ls -la
cd /path/to/your/project
git status
```

## 2. `src refspec main does not match any`

Common causes: no commit exists yet, or your branch is named `master`.

```bash
git status
git branch
git log --oneline
```

If no commit exists:

```bash
git add .
git commit -m "Initial commit"
```

Then push the actual branch:

```bash
git push -u origin main
```

Or rename the branch first:

```bash
git branch -M main
```

## 3. `remote origin already exists`

Inspect and update instead of adding a duplicate:

```bash
git remote -v
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

## 4. `rejected — non-fast-forward`

The remote has commits your local branch does not contain.

```bash
git fetch origin
git log --oneline --graph --all
git pull --rebase
git push
```

Use the integration strategy agreed by your team. Resolve conflicts if prompted. Do not use force push as the first fix.

## 5. `Permission denied (publickey)`

SSH key is missing, not loaded, or not registered with GitHub.

```bash
ssh -T git@github.com
```

Check your SSH setup and registered public key. Never share the private key.

## 6. `nothing to commit, working tree clean`

There are no staged or unstaged changes Git can see. Check whether you edited the correct folder/file and whether a file is ignored.

```bash
pwd
git status --ignored
git check-ignore -v FILE
```

## 7. `pathspec did not match any files`

The path may be misspelled, the file may not exist, or you may be in the wrong directory.

```bash
pwd
ls -la
git status
```

## 8. Accidentally staged a file

```bash
git restore --staged FILE
```

This unstages it but keeps the working file.

## 9. Accidentally committed a change

If the commit is local and latest, you can use `git reset` depending on whether you want to keep the changes staged or unstaged. If already shared, prefer `git revert`.

## 10. Accidentally committed a secret

Immediately revoke/rotate the credential. Removing it in a new commit is not enough. Review access logs and follow your organization's incident process.

### Section 17 command table

| Command | Meaning | When to use |
|---|---|---|
| `pwd` | Show current path | Wrong directory error |
| `git status` | Inspect repository state | Most troubleshooting |
| `git branch` | Show local branch names | Wrong branch name |
| `git remote -v` | Show remote URLs | Remote configuration error |
| `git remote set-url origin URL` | Correct remote URL | Wrong repository target |
| `git fetch origin` | Download remote state | Investigate divergence |
| `git pull --rebase` | Integrate remote then replay local commits | Non-fast-forward, if team permits |
| `git restore --staged FILE` | Unstage file | Accidental staging |
| `git reflog` | Inspect recent local ref movements | Recover previous commit position |

---

# Section 18 — Real-world DevOps branching workflow

A common small-team workflow:

```text
main
 |
 +-- feature/user-login
 |
 +-- feature/payment
 |
 +-- bugfix/api-timeout
 |
 +-- hotfix/production-error
```

Example feature workflow:

```bash
git switch main
git pull --ff-only
git switch -c feature/user-login

# Edit files, then:
git status
git diff
git add app/
git diff --staged
git commit -m "Add user login"
git push -u origin feature/user-login
```

Then open a Pull Request on GitHub. After review and CI checks pass, merge according to team policy.

Update local main and clean up:

```bash
git switch main
git pull --ff-only
git branch -d feature/user-login
```

For a production hotfix:

```bash
git switch main
git pull --ff-only
git switch -c hotfix/production-error

# Fix the issue, test it, then:
git add .
git commit -m "Fix production API timeout"
git push -u origin hotfix/production-error
```

Open a PR and follow the team's release process. Avoid committing directly to protected production branches unless your organization's policy explicitly allows it.

### Section 18 command table

| Command | Meaning | When to use |
|---|---|---|
| `git switch main` | Move to main | Start from integration branch |
| `git pull --ff-only` | Update main safely | Start work from latest main |
| `git switch -c feature/NAME` | Create feature branch | Isolate feature work |
| `git diff` | Review local edits | Before staging |
| `git diff --staged` | Review staged snapshot | Before commit |
| `git push -u origin BRANCH` | Publish feature/hotfix | Create PR |
| `git branch -d BRANCH` | Delete merged local branch | Clean up after merge |

**Practice:** implement a sample feature branch, push it to GitHub, open a PR, merge it, then update local main.

---

# Section 19 — Final hands-on project

Build a small sample repository and practise the full workflow.

## A. Create repository

```bash
mkdir git-final-project
cd git-final-project
git init
git branch -M main

mkdir -p src config docs
cat > README.md <<'EOF'
# Employee Portal
A sample project for Git workflow practice.
EOF

cat > src/app.txt <<'EOF'
Employee Portal v1
EOF

cat > config/app.env.example <<'EOF'
APP_ENV=development
PORT=8080
EOF

cat > .gitignore <<'EOF'
.env
*.log
node_modules/
EOF

git add .
git commit -m "Initial employee portal project"
```

## B. Add a feature

```bash
git switch -c feature/employee-profile
cat > src/profile.txt <<'EOF'
Employee profile feature
Fields: name, role, department
EOF

git add src/profile.txt
git commit -m "Add employee profile feature"
```

## C. Push feature branch

```bash
git remote add origin https://github.com/USERNAME/git-final-project.git
git push -u origin feature/employee-profile
```

Open a PR on GitHub and merge it.

## D. Update local main

```bash
git switch main
git pull --ff-only
git log --oneline --graph --all
```

## E. Create a release tag

```bash
git tag -a v1.0.0 -m "Employee Portal release 1.0.0"
git push origin v1.0.0
```

## F. Verify clean state

```bash
git status
git branch -a
git remote -v
git log --oneline --decorate --graph --all
git tag
```

Expected final state: clean working tree, main branch updated, remote configured, feature merged, and release tag visible.

---

# Master command quick reference

| Command | Meaning | When to use |
|---|---|---|
| `git init` | Create repository | Start a project |
| `git clone URL` | Copy remote repo | Get existing project |
| `git status` | Show state | Inspect before actions |
| `git add FILE` | Stage changes | Prepare commit |
| `git add .` | Stage current-directory changes | Stage multiple changes |
| `git add -A` | Stage all changes | Include additions/deletions |
| `git add -p` | Stage selected hunks | Partial commits |
| `git restore FILE` | Discard unstaged edits | Restore working file |
| `git restore --staged FILE` | Unstage changes | Undo accidental staging |
| `git commit -m "MSG"` | Save snapshot | Record change |
| `git commit --amend` | Replace latest commit | Fix local latest commit |
| `git log --oneline` | Compact history | Review commits |
| `git show COMMIT` | Inspect commit | See exact snapshot/change |
| `git diff` | Unstaged comparison | Review edits |
| `git diff --staged` | Staged comparison | Review next commit |
| `git rm FILE` | Delete tracked file | Remove file |
| `git rm --cached FILE` | Untrack but keep local file | Ignore local file |
| `git mv OLD NEW` | Rename/move file | File organization |
| `git reset --soft HEAD~1` | Undo commit, keep staged | Rework local commit |
| `git reset HEAD~1` | Undo commit, keep unstaged | Rework local commit |
| `git reset --hard HEAD` | Discard tracked changes | Reset local work carefully |
| `git revert COMMIT` | Reverse commit with new commit | Undo shared change |
| `git reflog` | Recent local ref history | Recover lost commit pointer |
| `git branch` | List branches | Inspect branches |
| `git switch BRANCH` | Switch branch | Change workstream |
| `git switch -c BRANCH` | Create and switch | Start feature |
| `git merge BRANCH` | Integrate branch | Complete feature |
| `git merge --abort` | Cancel merge | Stop conflict operation |
| `git rebase BRANCH` | Replay commits on new base | Update feature branch |
| `git cherry-pick COMMIT` | Apply one commit | Transfer a fix |
| `git stash` | Temporarily save local changes | Switch tasks |
| `git stash pop` | Reapply and remove stash | Resume work |
| `git tag -a TAG -m "MSG"` | Create annotated tag | Mark release |
| `git remote -v` | List remotes | Verify GitHub connection |
| `git remote add origin URL` | Add remote | Connect repository |
| `git remote set-url origin URL` | Change remote URL | Fix remote target |
| `git fetch` | Download remote state | Inspect updates |
| `git pull` | Fetch and integrate | Update local branch |
| `git push` | Upload commits | Publish changes |
| `git push -u origin BRANCH` | Push and set upstream | First branch push |
| `git show-branch` | Show branch relationships | Inspect branch history |
| `git grep TEXT` | Search tracked content | Find code/config |
| `git blame FILE` | Attribute lines to commits | Investigate changes |
| `git check-ignore -v FILE` | Explain ignore match | Debug `.gitignore` |
| `git clean -n` | Preview untracked deletion | Safe cleanup check |
| `git clean -f` | Delete untracked files | Remove disposable files |
| `git config --list` | Show config | Diagnose settings |
| `git fsck` | Check object database | Repository diagnostics |

---

# Recommended daily Git checklist

Before starting:
```bash
git status
git switch main
git pull --ff-only
git switch -c feature/my-change
```

Before committing:
```bash
git status
git diff
git add .
git diff --staged
git commit -m "Describe the change"
```

Before pushing:
```bash
git status
git log --oneline -3
git push -u origin feature/my-change
```

After PR merge:
```bash
git switch main
git pull --ff-only
git branch -d feature/my-change
```

# Final learning advice

1. Never run `git reset --hard`, `git clean -f`, or force-push without understanding what will be lost or overwritten.
2. Run `git status` frequently. It is the most useful beginner command.
3. Run `git diff` before staging and `git diff --staged` before committing.
4. Make small commits with meaningful messages.
5. Use feature branches and Pull Requests in team projects.
6. Do not commit secrets.
7. Practise the same workflow in a disposable repository until it becomes natural.

**Completion target:** You should be able to create a repository, stage and commit changes, inspect history, recover mistakes, work with branches, resolve conflicts, push to GitHub, collaborate through PRs, and understand how Git triggers CI/CD.
