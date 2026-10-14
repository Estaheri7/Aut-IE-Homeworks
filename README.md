Erfan Salman Taheri (40231416)



#Q1

both `git merge` and `git rebase` are used to combine changes from different branches. The `merge` command combines the histories of two branches and usually creates a new merge commit when the branches have diverged. this keeps the original commits unchanged and makes it possible to see how the branches were developed separately.

For example, to merge a feature branch into `main`, we can use:

```bash
git switch main
git merge feature
```

`rebase` takes the commits from one branch and reapplies them on top of another branch. For example:

```bash
git switch feature
git rebase main
```

This places the feature branch's commits on top of the latest changes in `main`, creating a more linear history. However, since the commits are recreated, their hashes will change.

we use `merge` when working with a team and combining completed features into the main branch because it preserves the original history. we use `rebase` on my own local feature branch when I want to include recent changes from `main` while keeping the commit history clean. Rebasing shared commits is generally not recommended because rewriting their history can cause problems for other developers.

#Q2

in Git, a `hunk` is a group of changed lines shown in the output of `git diff`. It usually contains the modified lines along with some surrounding lines for context. If we modify different parts of a file, Git may display those changes as separate hunks.

Sometimes we only want to commit certain changes from a file rather than all of them. for example suppose I fixed a bug and also updated some documentation in `README.md`, but I want to commit only the bug fix.

First, I can review the changes using `git diff README.md`. Then I can run:

```bash
git add -p README.md
```

This command displays the hunks one by one and asks whether each should be staged. By pressing `y`, I can stage the current hunk, while `n` skips it. The `s` option can split a hunk into smaller parts when possible, and `e` allows manually editing the patch. I can also press `q` to stop the process.

After selecting the changes, I can use `git diff --staged` to check what will be included in the next commit, and then commit them:

```bash
git commit -m "fixed"
```

This approach is useful because it allows us to create smaller and more meaningful commits. Instead of mixing unrelated modifications, each commit can focus on one specific change. This makes reviewing the project history, finding problems, and reverting changes much easier.

#Q3

The `git bisect` command is used to find the commit that introduced a bug. It works using binary search, which means Git repeatedly selects a commit near the middle of a range instead of checking every commit one by one.

To use it, we first need to know one commit where the program works correctly and another where the bug exists. For example, suppose the login system of a website was working a few days ago, but it is broken in the current version.

We start the process and mark the current commit as bad:

```bash
git bisect start
git bisect bad
```

Then we specify an older commit that we know was working correctly:

```bash
git bisect good HaSh
```

Here, `HaSh` is an example of a good commit's hash. Git then checks out a commit between the good and bad versions. We test the application, and if the bug exists, we run `git bisect bad`. Otherwise, we run `git bisect good`.

Git continues selecting commits based on our answers until it identifies the first commit where the bug appeared. Once the search is finished, we use `git bisect reset` to return to our original branch or commit.

The main advantage of this method is that it saves time. For example, if there are 128 commits between the working and broken versions, we can usually identify the problematic commit in about 7 tests. This is especially helpful in larger projects where checking every commit manually would take too much time.

#Q4

i would first run `git status`. This shows which files have staged changes, which have unstaged modifications, and which files are untracked.

To inspect the modifications made after the last staging operation, I would use:

```bash
git diff README.md
```

This compares the working tree version of the file with the version in the staging area. To see the changes that are already staged and ready to be committed, I would use:

```bash
git diff --staged README.md
```

The difference is that the first command shows changes that have not been staged yet, while the second compares the staged version with the last commit.

If I now execute `git commit -m "Update README"`, only the changes that were previously staged will be included in the commit. The modifications made afterward will remain in the working tree because a normal commit without the `-a` option only records the contents of the staging area. The untracked files inside `tmp/` will not be committed either.

To prevent temporary files inside `tmp/` from being added to future commits, I would add the following line to the `.gitignore` file in the repository root:

```gitignore
tmp/
```

However, `.gitignore` only ignores files that Git is not already tracking. If some files inside `tmp/` had been tracked before, I would need to run `git rm -r --cached tmp/` and commit that removal to stop tracking them without deleting them from my computer.

In this particular scenario, all files inside `tmp/` are untracked, so adding the directory to `.gitignore` is enough.

#Q5

A merge conflict happens when Git cannot automatically combine changes from different branches. In this scenario, both developers started from the same commit and modified the same line in `README.md`, but each wrote different content. When merging `feature-description` into `main`, Git cannot decide which version should be kept.

However, this does not mean that every change made by two people to the same file causes a conflict. If they edit different, non-overlapping parts of the file, Git can usually merge those changes automatically.

imagine I am on the `main` branch and run:

```bash
git merge feature-description
```

If Git reports a conflict, I can use `git status` to identify the affected files. Another useful command is `git diff --name-only --diff-filter=U`, which lists files with unresolved conflicts.

When I open `README.md`, Git shows the conflicting versions using special markers. For example:

```text
<<<<<<< HEAD
Our application supports offline access.
=======
Our application supports cloud synchronization.
>>>>>>> feature-description
```

The text between `<<<<<<< HEAD` and `=======` belongs to the current branch, which is `main`. The text between `=======` and `>>>>>>> feature-description` belongs to the incoming branch.

Since both changes contain important information, I would manually combine them into something like:

```text
Our application supports offline access and cloud synchronization.
```

After editing the file, I need to remove all conflict markers. To check that none remain, I can use:

```bash
grep -nE '^(<<<<<<<|=======|>>>>>>>)' README.md
```

If there are no matching lines, the command produces no output. I can also run `git diff --check` to detect whitespace problems and accidentally introduced conflict markers.

After reviewing the final content, I would stage the resolved file and complete the merge:

```bash
git add README.md
git status
git commit -m "Merge feature-description into main"
```

This creates a merge commit containing the resolved version of the file.

If I realize that the merge should not happen yet, I can cancel the operation using `git merge --abort`. Since the working tree was clean before starting the merge, this command is suitable for returning the repository to its previous state.

#Q6

In the first scenario, I have modified the tracked file `notes.txt`, but the changes have not been staged, and I no longer want them. Since the staging area contains the same version as the latest commit, I can use:

```bash
git restore -- notes.txt
```

This restores `notes.txt` in the working tree to its staged version, which in this case is also the last committed version. The unwanted modifications are discarded, but the staging area, commit history, and other files remain unchanged. I should be careful because these uncommitted changes may not be recoverable afterward.

In the second scenario, I accidentally staged changes to `notes.txt`, but I want to keep my edits in the working tree. The appropriate command is:

```bash
git restore --staged notes.txt
```

This removes the changes from the staging area by restoring its version to the latest commit, but it does not modify the actual file in the working tree. Therefore, my edits are preserved, and I can continue working on them. The commit history also stays unchanged. The important difference from the first scenario is that here I only want to unstage the changes, not discard them.

In the third scenario, I have pushed an incorrect commit to the shared `main` branch, and my teammates have already received it. Since the commit is already shared, I would use `git revert` instead of removing the commit from history.

First, I would find the incorrect commit using `git log --oneline`. If its hash is `abc1234`, I can run:

```bash
git revert abc1234
git push origin main
```

The `revert` command creates a new commit that reverses the changes introduced by the incorrect commit. The original commit remains in the history, but its effects are undone. After the revert is successfully committed, the working tree and staging area remain clean, assuming there are no other pending changes.

Using `git reset` to remove the original commit and then performing a force push would not be a good choice because other developers have already pulled that commit. Rewriting the shared history could cause inconsistencies between their local repositories and the remote repository.

For this reason, `git revert` is the safer approach. It fixes the problem while preserving the complete commit history and allowing everyone to receive the correction normally.





# AI used
simply used AI to give structure to the README file and fix my english grammer mistakes.
