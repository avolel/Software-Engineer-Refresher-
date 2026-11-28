# Git: Deep Dive

You use Git every day, so this isn't about the basic commands. It's about understanding the model underneath, so that when something goes wrong, you reason about it instead of pasting an incantation from a forum or a chatbot and hoping. Assistants are happy to suggest `git reset --hard` or a force push. Knowing the model is how you tell when that's fine and when it's about to cost you a day of work. Once the mental model clicks, most "scary" Git situations stop being scary, because you realize you're moving pointers around a graph and almost nothing is ever truly lost.

## The object model: what Git actually stores

Git is a content-addressed store of four object types, and understanding them demystifies everything else:

- **Blob**: the contents of a file (just the bytes, no filename).
- **Tree**: a directory listing, mapping names to blobs and other trees. This is where filenames live.
- **Commit**: a snapshot pointer. It references one tree (the full state of the project at that moment), the parent commit or commits, plus the author, message, and timestamp.
- **Tag**: a named pointer to a commit, usually for releases.

Two consequences worth internalizing. First, **a commit is a full snapshot, not a diff.** Git shows you diffs by comparing snapshots, but it stores complete states (compressed and deduplicated, so this is cheaper than it sounds). Second, every object is identified by a hash of its content, which is why changing anything, even a commit message, produces a new hash. This content-addressing is why Git can detect corruption and why history rewriting changes hashes.

That hash has traditionally been SHA-1, and Git is in the middle of moving to **SHA-256**, because SHA-1 collisions have been practical since 2017. Git already supports SHA-256 repositories, and Git 3.0 plans to make it the default for new ones, along with making `main` the default branch name instead of `master`. Existing repos won't change on their own, and hosting support is still catching up, but expect to see 64-character hashes alongside the familiar 40-character ones.

A **branch is just a movable pointer to a commit.** That's the whole thing. Creating a branch writes a file containing one hash (40 characters for SHA-1, 64 for SHA-256); it's nearly free. `HEAD` is a pointer to the branch you're currently on. When you commit, the current branch pointer advances to the new commit. When you understand that branches are pointers and commits form a directed graph linked by parent references, the rest of Git follows logically.

## The three areas

Git has three states a change can be in, and confusion here causes most everyday friction:

- **Working directory**: your actual files on disk, where you edit.
- **Staging area (index)**: a snapshot you're building for the next commit. `git add` moves changes here. This intermediate step is what lets you commit some changes and not others.
- **Repository**: committed history. `git commit` takes the staging area and writes it as a new commit.

The staging area trips people up, but it's a feature: it lets you craft a clean, logical commit out of a messy working directory by adding only the relevant pieces.

## Merge vs rebase: the actual tradeoff

Both combine work from different branches; they differ in how they treat history.

**Merge** creates a new commit with two parents, joining the branches. It preserves history exactly as it happened, including the branchy, parallel reality. Honest but can get tangled with many branches.

**Rebase** replays your commits on top of a new base, as if you'd started your work from there. The result is a clean, linear history, but it **rewrites commits**, giving them new hashes, because their parent changed.

The one rule that prevents disasters: **never rebase commits you've already pushed and others have based work on.** Rewriting shared history means everyone else's history no longer matches, forcing painful recovery and ruining a teammate's afternoon. The safe heuristic: rebase your own local, unpushed work to keep it tidy; merge when integrating shared branches. A common clean workflow is to rebase your feature branch onto the latest main before opening a pull request, then merge the PR.

## Reset, revert, and restore: the trio people confuse

These do genuinely different things, and mixing them up is how work gets lost.

- **`git revert <commit>`** creates a *new* commit that undoes a previous one. It's **safe for shared history** because it adds rather than rewrites. This is how you undo something already pushed to a shared branch.
- **`git reset <commit>`** moves your current branch pointer backward to an earlier commit. Three modes that differ in what happens to the changes in between:
  - `--soft`: keeps those changes staged. Good for squashing recent commits into one.
  - `--mixed` (the default): keeps the changes in your working directory but unstaged.
  - `--hard`: **discards** the changes entirely. This is the one that actually destroys uncommitted work, so respect it.
- **`git restore`** and **`git switch`** are the newer commands that split apart what the overloaded `git checkout` used to do. `restore` discards changes to files or unstages them; `switch` changes branches. Prefer these for clarity, since the old `checkout` did too many unrelated things under one name.

## The safety net: nothing is really lost

The most reassuring thing to know: **`git reflog` records where HEAD has been**, even across resets, rebases, and "lost" commits. Did a hard reset eat your work? The reflog still has the commit hash you reset away from, and you can recover it with `git reset` or by creating a branch there. Botched a rebase? The reflog has the pre-rebase state. Commits become truly unrecoverable only after garbage collection runs on objects nothing points to, which takes weeks by default. This is why you can experiment fearlessly: as long as you committed at some point, the reflog is your time machine.

## The power tools worth mastering

### Interactive rebase

`git rebase -i` is the underused tool that turns messy work into clean history before you share it. It lets you, on a range of your own commits:

- **squash / fixup**: combine several commits into one, collapsing "wip," "fix typo," "actually fix it" into a single clean commit.
- **reword**: fix commit messages.
- **reorder** and **drop**: rearrange or delete commits.
- **edit**: pause at a commit to amend it.

Cleaning up your branch before a pull request is a courtesy to reviewers and to whoever reads `git log` in two years. A focused history where each commit is a coherent step is far easier to review and to bisect than a stream of work-in-progress noise.

### git bisect

`git bisect` finds the commit that introduced a bug by binary search through history. You mark a known-good commit and a known-bad one, and Git checks out the midpoint and asks you to test it. You say good or bad, it halves the range, and in log(n) steps it pinpoints the exact commit that broke things. On a project with thousands of commits, it finds the culprit in a dozen tests. It feels like magic the first time it saves you hours, and it can be fully automated by giving it a test script.

### cherry-pick and stash

- **`git cherry-pick <commit>`** copies a single commit onto your current branch. Useful for pulling one fix into a release branch without merging everything.
- **`git stash`** shelves your uncommitted changes so you can switch context, then reapply them later. Handy when you need to jump to another branch mid-task, though committing to a temporary branch is often cleaner.

### git worktree

**`git worktree add ../hotfix main`** checks out a second branch into a separate folder that shares the same repository. You can have a feature branch open in one folder and a hotfix in another, with no stashing and no rebuilds from switching back and forth. Worktrees got a lot more popular in 2025-2026 for another reason: they're the clean way to run more than one AI coding agent at once, each in its own worktree on its own branch, without them stepping on each other's files. Clean up with `git worktree remove` when you're done.

## Commit hygiene that actually helps

- **Small, focused commits.** Each commit should be one logical change that could stand alone. This makes review, revert, and bisect all work better.
- **Messages that explain why, not what.** The diff already shows what changed. The message should capture intent and context. "Fix stuff" helps no one. "Fix race condition in session cleanup that dropped active users under load" is a gift to whoever debugs this in six months. The convention of a concise summary line followed by a body explaining the reasoning pays off every time someone runs `git blame`.
- **Don't commit generated files, secrets, or huge binaries.** Use `.gitignore`. A leaked credential in history is painful to remove because it lives in every clone. Turn on secret scanning and push protection on your hosting platform, and treat any secret that ever reached a remote as compromised: rotate it, don't just delete the commit. Bots scan public repos for keys within minutes.
- **Sign your commits.** Git can sign with an SSH key you already have, which is far less hassle than GPG used to be, and the platforms show a "Verified" badge. It's becoming a common requirement on protected branches as supply chain attacks get more attention.
- **Be honest about where code came from.** If an assistant wrote a meaningful part of a commit, many teams now note it with a `Co-authored-by:` trailer or in the PR description. Whatever the label, you're the one who committed it, so you're the one who answers for it.

## Workflows, briefly

- **Trunk-based development**: everyone commits to (or merges quickly into) main, with short-lived branches and feature flags hiding incomplete work. Favors continuous integration and is the trend for high-velocity teams.
- **Git flow**: long-lived develop and release branches with a defined branching ceremony. Heavier, suited to scheduled releases and versioned software, often more process than a fast-moving web team needs.

- **Stacked pull requests**: break a big change into a chain of small PRs, each built on the one before, so reviewers get digestible pieces and you don't wait on each review to keep going. Tools like Graphite and the stacking support that GitHub has been rolling out make the rebasing manageable. It pairs well with trunk-based development.

Pick the lightest workflow that fits your release cadence. Most teams are better served by short-lived branches and frequent integration than by elaborate branching models, because long-lived branches drift and produce painful merges.

## Conflict resolution

A merge conflict means two changes touched the same lines and Git can't decide. It's not an error, just a request for your judgment. Read both sides, understand what each was trying to do, and craft the correct combined result rather than blindly picking one. Conflicts are smaller and rarer when branches are short-lived and you integrate often, which is another argument for not letting branches age.

## The mindset

Hold the model in your head: objects in a graph, branches as pointers, commits as snapshots, the reflog as a safety net. With that, you stop fearing Git. You rebase to clean up your own work, merge to integrate shared work, revert to undo public history, reset to rewind private history, and reach for bisect when a bug appeared somewhere in the last hundred commits. The commands stop being incantations and become operations on a structure you understand.
