# Git

Git is a version control system for tracking files changes and coordinating work with speed, storage & data integrity in mind.
Git employs a three-tiered architecture composed of a **Working Directory**, a **Staging Area**, and a **Repository** (aka HEAD).
Contrary to earlier client-server VCS architectures, Git is distributed and does not require ongoing sync with a central online entity.
It also is self-contained as each cloned repo contains the full versions history (in hidden `.git/` folder) as a sequence of update deltas (requiring minimal storage).

In Git all operations are atomic: either they succeed as whole, or they fail without any changes (from [GIT vs CVS](https://stackoverflow.com/a/824241/3559724)).

## Quick Tips

* Always commit after tidy, before refactoring
* Do not rebase commits other people may already be using
* Prefer `git mv` for renaming files in CLI (note that modern IDEs are capable of tracking plain renaming)
* A local repo (for personal projects) provides version control by itself without the need of any associated remote repos
* Use trailing (*dangling*) commas whenever possible at end of source code lines in order to reduce the number of lines marked as modified
* Commit messages should complete the sentence: "*if applied, this commit will …*", start with a capitalized present tense verb, and end without period
* [Conventional Commits](https://www.conventionalcommits.org) = specification for writing standardized commit messagese that help creating a clear & organized commit history
* [A Hacker's Guide to Git](https://wildlyinaccurate.com/a-hackers-guide-to-git)
* [Practical Git](https://practicalgit.com) (eg "Recover a deleted local branch")
* [Scott Chacon - Git Tips and Tricks](https://blog.gitbutler.com/git-tips-and-tricks) = also a FOSDEM 2024 talk (by GitHub cofounder)
* Troubleshooting
  * Rebase stuck on "must edit all merge conflicts" despite `git status` saying resolved? → `git diff --stat` mid-rebase before `--continue`; any output = unstaged edit, fix with `git add -A`

## Glossary

* *.gitattributes* = (binary/textual) merging and [line ending](https://stackoverflow.com/a/10855862/3559724) stragtegies per file type
* *.gitconfig* (User), *C:/Program Files/Git/etc/gitconfig* (System), *./git/config* (Local) = configuration sections
* *.gitignore* = optional, glob-style top-to-bottom file tracking (eg *file*, *dir/*, *dir/file*, *dir/dir/*, */absolute/*, `*` any char except `/`, `?` single char, `**` any dir depth, `!` include excluded, `[abc]` class)
* *.gitmodules* = optional, lists each submodule's path & URL (written by `git submodule add`, read by `git submodule init/update`)

* [Alias](https://githowto.com/aliases) = shorthand for longer command (defined in any config file under the *alias* section)
* **Branch** = movable reference to a single commit (ie that branch's **tip**); history is whatever is reachable by following that commit's ancestors
  * Creating a branch = creating a new pointer to current commit (several branches can point to same commit)
  * New commits/`reset` only move pointer; commits don't belong to a branch
  * **Remote-Tracking Branch** = local reference (not a real branch you can work on) to state of remote branch, ie readonly/immutable copy of last known state of remote branches (updated via `git fetch`/`git pull`)
    * Resides as refs in *refs/remotes/origin/**, where they can technically be modified (don't do that)
  * See [Branchig & Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
* **Cache** = another term for the staging area
* **Cherry picking** = applying specific commit(s) from one branch onto another without merging full branch history (eg applying a *main* fix to an older *release* branch)
  * Re-applies changes introduced by referenced commit(s) **as a commit(s)** (with new hash IDs) to current branch, creating a parallel commit history
  * Future merges usually work because changes are already present, but conflicts remain possible since Git treats original and cherry-picked commits as different commits
* **Cloning** = creating a local repository based on a remote repository, still associated to it (via push/pull commands)
  * **Shallow Cloning** = cloning only a limited portion of the commit history, which reduces the number of objects and improves performance
* **Commit** = fundamental building blocks of a Git repository recording a snapshot of a project at a specific point in time (saved in local repo DB in `.git/objects/`)
  * **Commit hash** = human-friendly identity/name of a commit (short version usually first 7 characters of the longer 40 characters version)
  * Each commit holds a reference to its parent commit (or multiple parents in the case of a merge commit), forming a chain that constitutes the history of the project
  * Commits no longer referenced anywhere (eg after a hard reset) are eventually garbage collected, even if they are still cited in the reflog
  * In CLI, commits can always be specified by hash or their various references (eg *HEAD*, a branch, a tag, a reflog entry)
* **Feature Branch Workflow** = create local *feature* branch from *main*, make many commits, push to remote, pull request, resolve feedback locally/together, resolve merge conflicts to *main*
* **Fetching** = re-synching from remote repository into local repository
* **Fork** = on platforms like GitHub, duplicates an existing repository/project along with its full history towards the user's own account
  * This is typically followed by a cloning (to work locally), pushing changes to (*origin*) remote, and ending with a pull request back to the original (*upstream*) repo
* **Gitflow** = a Git branching strategy/workflow suited for projects with larger releases cycles (rather abandoned in favor of **Trunk-based development**)
  * *main* aka *master* branch holds stable, production-ready releases
  * *develop* branches off *main* (at very start, ie immediately after initial commmit), living a parallel life ahead of it, always busy integrating & accumulating features
  * Feature branches branch off *develop* and are merged back into *develop* only, never directly to *main* (*develop* + features = basically Feature Branch Workflow)
  * A dedicated *release* branch is created from *develop* once enough features have accumulated in it, which can receive bug fixes or release-oriented changes
  * Once finalized, *release* is merged into both *main* (tagged) and *develop* (to integrate latest bugfixes & releases changes), then deleted
  * *hotfix* branches can be created off *main* for quick production patches, they are merged into both *main* and *develop* (or the current *release*)
* **HEAD** = a special reference (stored in the `.git/HEAD` file, ie one per worktree) to either a branch (via a symbolic reference eg `ref: refs/heads/main`, hence its last commit) or directly a specific commit (then said to be in a **detached HEAD** state)
  * **Detached HEAD** = when *HEAD* points to a commit
  * **Detached/Orphaned Commits** = commits made from a detached head belonging to no branch, become unreachable & eventually garbage collected once *HEAD* moves away (unless a branch/tag is created on them)
* **Hooks** = set of dedicated files (in *.git/hooks/*) that can be edited to perform some scripted treatments at some specific lifecycle events (eg *pre-commit*, *pre-push*, *pre-rebase*)
* **Index** = another term for the staging area
* **Merge** = combines changes from a given branch into current branch (usually main/master branch), with any conflicts pausing operation until user has manually resolved all of them
  * **Merge Commit** = a commit with two parents and joined development histories (the previous commit on current & latest commit on imported branch)
  * **Fast-Forward** (default when possible) = moves current branch pointer up to tip, without a merge commit (only possible if current is an non-divergent ancestor, eg after a rebase)
  * **Squash** = condenses all of a branch's changes into one new regular commit (no merge commit, individual commits not carried over), for a linear & compact history
* **Origin** = default name (and alias for a URL) given to remote repository from which a local repo was cloned (and will eventually be pushed)
  * Multiple other remotes can be added to a same (local) repo, each with a different name (eg `upstream`, `github`, `bitbucket`)
* **Pull Request** (GitHub/GitLab) = formal proposal to merge changes into a codebase between same or different (ie forked) repositories
* **Rebasing** = replay a branch's commits one by one (ie create new commits) onto a base branch for a more linear history
  * Typical use case = integrate latest *main/develop* changes into a *feature* branch spawned from it (ie "rebasing a feature branch onto main")
  * Internally a series of cherry-picks onto that base, with *HEAD* temporarily pointing to it as each commit is applied
  * Current = base branch (HEAD), Incoming = commit being replayed; `ours`/`theirs` flips vs `merge` (`ours`=base branch, `theirs`=own commit being replayed)
  * **Don't alter a commit message in case of conflict** (ie don't mention conflict/rebase): history should describe actual changes, not the mechanics used to integrate them
* **Repository** = a regular folder augmented into a self-contained version-controlled directory that tracks changes to (some/all of its) files over time
* **Reference** (or just **ref(s)**) = label/pointer to specific commits (ie aliases for commit hashes), saved as files (in the `.git/refs/` directory)
  * Branches (`refs/heads/<branch>`), Tags (`refs/tags/<tag>`), remote branches (`refs/remotes/<remote>`), even *HEAD* are all (types of) references
* **Reflog** (**reference log**) = history of all reference modifications (à la VG *saved states*), stored as one file per reference (in `.git/logs/`)
  * It is a safety net to recover lost commits/changes, at least for a little time until garbage collection permanently clears them
  * Reflog entries (aka lines) use the following format: `<after> <before> <author name & email> <timestamp with zone> <action>: <comment>`
  * The reflog is forward-only (it's a growing list/log, not a stack), but its entries may be pruned over time due to retention policies
* **Refspec** (**reference specification**) = mapping between local & remote references (eg for `fetch` & `push`, saved in that remote's section in `.git/config` in the `+<source>:<destination>` format)
* **Remote (repository)** = a (nonmandatory) repo hosted on a separate/centralized/shared server, required for some commands (cloning, fetching, pull, pushing)
  * It is essentially an alias for an URL, and is required to push changes from a local repo (also requires linking local to remote branches, see `git push -u …`)
* [Resetting](https://stackoverflow.com/a/50022436/3559724) = unstaging (*soft*) and uncommitting (*mixed*) and removing changes (*hard*)
* **Scope** = one of three levels where configuration parameters can be defined (System in *Program Files*, User in *~*, Local in  *.*)
* [Staging (area)](https://githowto.com/staging_and_committing) (aka **Index** or **Cache**) = logical space/list of files registered for next commit
  * Modified files are not automatically all registered; they have to be deliberately *staged* (thus enabling granular control over committed files)
* **Stashing** = temporarily saving changes that are not ready to be committed (eg work-in-progress) on the side to be resumed later (eg after some work on other branches)
* **Submodule** = repository nested inside another one, pinned to a specific commit (recorded in the parent repo, with its URL & path listed in *.gitmodules*)
* **Tag** = fixed/stable pointer to a specific commit in history (generally for a significant milestone/release; note that tags can have the same name as a branch)
  * **Lightweight Tag** = simple references to specific commits
  * **Annotated Tag** = full Git object with a name & metadata (message, creation date, tagger's info ie name/email/timestamp)
* **Trunk-Based Development** = branch workflow tailored for CI/CD, advocating short-lived feature branches with few small commits, and a clean always latest *main* (vouched for by CI pipeline)
  * Features get merged into main if they pass automated (build, unit tests, lint/static checks, component/API tests) & manual (code review) validation
* **Upstream** (GitHub/GitLab) = original repo from which a project was forked
* **Upstream Branch** = remote/origin branch that a local branch is currently tracking (ie for push/pull)
* **Working Tree** = directory holding the checked-out project files, where changes are made (note: may also contain untracked files)
  * `--work-tree`/`GIT_WORK_TREE` = option/env var spelling
* **Worktree** = working tree + its own per-worktree metadata (eg index, `HEAD`), attached to a repository whose objects & refs are shared
  * The original one is the *main worktree*; extra *linked worktrees* are managed via `git worktree add/list/remove`
  * Allows working on several branches in parallel without `git checkout` switching, with isolated changes per branch
  * A branch can only be checked out in one worktree at a time

## API/CLI

* On Windows, use double quotes (`"`) instead of single quotes (`'`), especially relevant when Git suggest a command fix (containing single quotes)
* `--` = in general, separates options from parameters (see <https://stackoverflow.com/a/22750480/3559724>) (ie end of options, everything after are parameters)
* `<commit>~(n=1)` = nth ancestor following only first parent links
* `<commit>^(n=1)` = nth parent of a commit, mainly relevant for merge commits
* `<reflog>@<n>` = the (zero-based) nth before latest reflog entry for a given branch (eg `master@{1}` or `HEAD@{-1}` or `@{1}` just for special default *HEAD*)

* `git <command> --help` = opens local HTML manual page (or `man git-<command>` on Unix)
* `git svn clone <URL>` = clone SVN repository
* `git rev-parse --show-object-format` = prints hash algorithm (*sha1* or *sha256* if Git 2.25+)

### Configuration (`git config`)

* `--edit` = open target config file in default editor (itself defined at User scope under *core.editor* parameter)
* `--l(ist)` = list aggregated config parameters
* `--<scope>` = *local* (repo, default when writing) > *global* (user) > *system* (machine)
* `<section>.<parameter> <value>` = directly set given parameter
  * `alias.<name> "<command>` = define an alias (eg `alias.hist = log --pretty=format:\"%h %ad | %s%d [%an]\" --graph --date=short`)
  * `core.askpass =` (as-is) = disables the OpenSSH credentials popup
  * `core.safecrlf warn` = makes files with mixed Linux/Windows line endings non-blocking
  * `credential.helper = manager(-core)` = remove this line to [avoid opening Credential Manager](https://stackoverflow.com/a/37185202/3559724)
  * `http.sslVerify false` = (ideally temporarily) disable SSL certificates
  * `init.defaultBranch <name>` = set default branch name (eg *main* to match GitHub instead of default git *master*)
  * `pull.rebase true` = makes `--rebase` default during `git pull`
  * `rebase.autoStash true` = makes `--autostash` default during `git pull`
  * `user.email "<email>"` = set user email
  * `user.name "<name>"` = set user name

### Info/Logging

* `git bisect` = uses binary search through commit history to identify the commit that introduced a bug or regression (ie checks out each commit & lets user evaluate)
  * `start` = start bisect session
  * `good/bad` = indicate if current commit was good or is now bad
  * `reset` = ends bisect session & returns repository to original commit/branch before it started
  * `run <./script.sh>` = automate bisect by running a script able to determine good/bad (using its exit code: *0* good|*1+* bad|*125* skip)
  * `skip` = marks current commit as untestable & continue bisect search
* `git blame` = displays one file with additional information per line (author, commit, last modification date, line number)
* `git diff` = shows differences between versions of files (`Page Up/Down` to scroll, `q` to exit)
  * *no argument* = working directory vs staged files
  * `<a>` = changes in a specific state (branch/commit/file) compared to working directory (eg `git diff HEAD` = all uncommitted changes, staged or not)
  * `<a> <b>` = changes between two git states (ie branches/commits/files, eg `git diff HEAD~1 HEAD`)
  * `--no-index <f1> <f2>` = changes between two arbitrary files
  * `--staged` = staged changes vs to be committed
  * `--stat` = summary of changes instead of full line-by-line diff
* `git log` = lists commits history in anti-chronological order (ie last first)
  * `<branch>` = lists commits history (parental ancestry) for that branch (*HEAD* by default, if a tag has same name use full branch namespace eg `refs/heads/<branch>`)
  * `<tag>` = lists commits history for that tag (if tag has same name as a branch, Git complains and displays tag commits history)
  * `-<n>` = n last commits
  * `--all` = includes all commits (not just the ancestors of currently checked-out)
  * `--author="<name>"`
  * `--date=<format>` = formats all dates (eg `short`, `iso`, `local`, `relative` eg "2 hours ago")
  * `--decorate` = show branch & tag names
  * `--format=<format>` = controls commit output format (where built-in `format` is *full|fuller|medium|oneline|reference|short*, with default *medium*)
    * `--format=format:\"<custom>\"` = custom format (eg `%ad` author date, `%an` author, `%cd` date, `%d` references if any, `%h` hash, `%s` comment, `%n` newline)
  * `--graph` = draws Ascii tree of commits
  * `--max-count=10` = limits output
  * `--oneline` = compact one-line-per-commit format (eg `git log --oneline master..develop` shows simple commits diff between two branches)
  * `--pretty=<format>` = alias for `--format=<format>`
  * `--since="5 minutes ago"` = after
  * `--until="5 minutes ago"` = before
  * Eg `git log --oneline --graph --all --decorate`
* `git reflog (show) <reference>` = display reflog of a reference (eg `git reflog HEAD`)
* `git rev-list <commit(s)> (--count)` = commit information (& count) in reverse chronological order
* `git show <commit>` = shows commit details, message & diff
  * `--stat` = shows a summary of changed files & insertions/deletions instead of full diff
  * `-- <path>` = shows only changes to specified file/path
* `git status` = information about the working tree state (staged changes, unstaged changes, untracked files)
  * `--ignored[=<mode>]` = also shows ignored files (`traditional` default, `matching` = ignore-pattern matches, `no` = none)
  * `--s(hort)` = compact 1 line per file (eg `!!` ignored, `??` = untracked) instead of verbose output
  * `--u(ntracked-files)[=<mode>]` = untracked files (`no`, `normal` = default if omitted, `all` = default for `-u`, expands untracked/ignored dirs, eg `-uall`)
  * Eg `git status --ignored -s -uall` = compact list of all modified, untracked & ignored files (expanding dirs)

## Local

* `git init` = sets up the current directory as a Git repository (`--bare` without WD, usually to setup a repo only updated via `push`)
* `git add` = stages files to be included in the next commit
  * `<directory/>` = stages files in a directory
  * `<file>( <file2> <file3>)` = stages one or more specific files (including  *case sensitive* and/or glob wildcarded paths)
  * `.` = stages all changes (ie new/untracked + modified + deleted files) from current (sub)directory downward
  * `-A` = stages all changes (ie new/untracked + modified + deleted files) in working tree (ie at root reposotiry level)
  * `-i` = stages interactively (via CLI)
  * `-p(atch) <file>` = stages interactively by hunks (ie chunks of changes), prompting to accept (`y`), skip (`n`), split (`s`) or edit (`e`) each one, enabling partial staging of a file
  * Note that it's possible to keep some files in the Git repo untracked/ignored if they're never added
* `git branch` = lists local branches (with current branch highlighted)
  * `-a(ll)` = lists both local & remote-tracking branches
  * `-c <branch>` = copies existing branch to new branch name (does not check it out, to create & switch use `git switch -c <branch>` or older `git checkout -b <branch>`)
  * `-d <branch>` = delete a local branch (safe delete, ie blocks git if branch contains commits that haven't been merged)
  * `-D <branch>` = delete a local branch (force delete, eg useful after a merge rebase where you're sure every commit was merged)
  * `-f <branch> <commit>` = repoints existing branch to a commit (can't target a branch checked out in any worktree; for current one use `git reset`)
  * `-m|-M (<old>) <new>` = rename a branch (current branch if *old* not provided)
  * `-r(remote)` = lists remote-tracking branches (ie local read-only pointers/references to state of branches on a remote, eg *origin/main*)
  * `-u <remote>/<branch>` (or `--set-upstream-to <remote>/<branch>`) = links local branch to remote branch (adds (max one, previous gets replaced) *branch* section in `.git/config`)
  * `-vv` = shows all local branches with extra infos
  * `<branch>` = creates a new branch
  * `<branch> <commit>` = creates a new branch pointing to a specific commit
* `git checkout` (or `git checkout HEAD`) = lists modified files
  * (ChatGPT3.5:) starting from Git version 2.23 (2019.08), recommendation is to use `git switch` or `git restore` instead of `git checkout` for clarity and consistency
  * `.` = replaces files in current directory with HEAD versions, discarding uncommitted changes in tracked files (**warning**: destructive)
  * `-` == `git checkout @{-1}` == `git switch -` = switches back to last previous branch/commit
  * `<file>` == `git restore <file>`
  * `<branch>` == `git switch <branch>`
  * `<commit>` = checks out specified commit (detaches *HEAD*, not on a branch anymore), works only if there are no unstaged changes or the commit is the last one
  * `-b <branch>` = creates a branch and checks it out
* `git cherry-pick <commit>` = replays changes introduced by specified commit onto current branch (as a new commit with a new hash)
  * `<commit>` = commit from any branch (even not merged) as long as it exists in local repo (`git fetch` first for remote ones); long or short hash (≥ 4 chars, ie unambiguous, 7 is usual) or any ref (eg `<branch>~2`)
  * `<commit1>..<commit2>` = range (excludes `<commit1>`)
  * `-x` = appends origin hash to the commit message
  * `--continue`/`--abort` = after/instead of resolving conflicts
* `git clean` = deletes untracked files (**warning**: destructive)
  * `-d` = also deletes untracked directories
  * `-f` = force, mandatory by default (`clean.requireForce`)
  * `-n` = dry run, previews without deleting
  * `-x` = also deletes gitignored files (eg `node_modules`, build output), `-X` deletes only those
  * `-fdx` = typical combo to reset working tree to a pristine checkout
* `git commit` = when a message is not provided, the default text editor is launched and its result fed as message
  * `-m "<message>"`
  * `-a` = stages all (already/previously) tracked files then commit in one go
  * `--amend` = modify latest/most recent commit for quick corrections (add files, change message), actually replacing old commit with a new hash (rewrites local history)
    * `-m <message>` = message only
    * `--no-edit` = add currently staged files (ie `git add <files>`) to previous commit without modifying existing message (prevents a text editor operning)
    * Run `git push --force-with-lease` after amending if commit was already pushed (since a new commit with a new hash wwas created, which cannot simply be appended as a descendant of last commit then fast-forwarded to)
* `git merge <branch>` = merges changes from given branch into current branch, creating a (merge) commit
  * `--abort/--continue` = cancels/resumes latest merge operation paused due to conflicts
  * `--ff` (default) = fast-forwards when possible (if current is an ancestor of the branch), otherwise creates a merge commit
  * `--ff-only` = fast-forwards when possible, otherwise aborts without merging (guarantees no merge commit)
  * `--no-squash` (default) = regular merge that commits the result, keeping the branch's commits in history (only useful to override `--squash`)
  * `--squash` = applies branch's combined changes (not its commits) to working tree & index without committing (then commit manually; branch not recorded as merged)
* `git mv <old> <new>` = renames/moves a tracked file (or directory) and stages change (equivalent to `mv` + `git add <old> <new>`)
  * Preferred over OS-level move, better detects rename (eg lower/uppercase only changes), records a single change, preserves `git log`/`git blame` history
* `git rebase` = reapplies a branch's commit on top of another base commit to create a cleaner linear commit history
  * `-i` = edit, reorder, squash, split, or remove commits interactively while replaying them onto a new base (eg `git rebase -i HEAD~2`), rewriting commit history before sharing it
* `git reset` = moves current branch's HEAD to a specific commit, optionally modyifying staging area & working directory to match it
  * `<file>` = unstages one or several files (opposite of `add`)
  * `(<commit>) --soft` = uncommits (changes are left staged)
  * `(<commit>) --mixed` = uncommits & unstages changes (left in the working tree)
  * `(<commit>) --hard` = uncommits & unstages & delete changes (**warning**: destructive)
  * `--soft HEAD~1` = cancels last commit (`HEAD~1` means commit one step before aka parent commit)
  * `--hard HEAD` = reverts all uncommitted changes
  * `--hard HEAD@{1}` = reverts repo to state before most recent changes (eg by a commit/branch switch/reset)
  * `--hard origin/<main>` = resets local repo (eg *main*) to origin's version (fetch it beforehand to get latest version)
* `git restore <file>` = restores a staged file (or directory) to its last staged state, or an unstaged one to its HEAD state (**warning**: destructive)
* `git restore <file> --staged` = unstages file (similar to `git reset <file>`)
* `git revert` = cancels a commit by creating a new one to remove changes
  * `HEAD` = cancels latest commit (only if there are no unstaged changes)
  * `<commit>` = cancels any specific (not necessarily latest) commit (only if there are no unstaged changes)
* `git rm <file>` = deletes a (tracked) file (both from Git & physically on disk) during next commit
* `git rm <file> --cached` = un-tracks a file during next commit
* `git rm <directory> --r` = deletes a a directory during next commit
* `git show <object>` = display information about a commit, tag, blob (file), tree (directory)
* `git stash` = shorthand for `git stash push` (see below)
  * `apply` = applies latest stash (without removing it from stash list)
  * `clear` = removes all stash entries
  * `drop` = removes a single stash entry (last by default)
  * `list` = lists all stashes
  * `pop` = applies latest stash (removes it from stash list)
  * `push` = shelves/sets aside current dirty changes (except untracked files) & checkouts current branch back to last commit (clean working tree)
    * `-a` = include ignored files
    * `-m` (`--message`) = includes a message
    * `-u` (`--include-untracked`) = include (new) untracked files
* `git submodule` = manages nested repositories
  * `add <URL> [<path>]` = adds a submodule (updates *.gitmodules* & stages it)
  * `foreach <command>` = runs a shell command in each submodule
  * `status` = shows checked-out commit of each submodule
  * `update` = checks out commit recorded by parent repo in each submodule
    * `--init` = initializes not-yet-initialized submodules first
    * `--recursive` = also handles nested submodules
    * `--remote` = uses latest commit of submodule's remote branch instead of recorded one
* `git switch` = switch to (or create) a specific branch or commit
  * `<branch>` = switches to branch (by moving HEAD to (latest commit of) that branch), or does nothing if already on that branch
  * `-` (with hyphen === `@{-1}`) = switch to previous branch (more precisely the previous location in *HEAD* reflog, non-destructive)
  * `-c <branch>` = create branch from current branch
  * `-c <branch> <from>` = create branch from given branch, tag or commit (any start-point, eg `git switch -c hotfix v1.0.0`)
  * `--detach` = detaches HEAD from current branch (content of *HEAD* file changes from a symbolic branch ref to a commit hash)
* `git tag` (same with `-l(ist)`) = lists all tags (repo-wide, no matter where you currently are)
  * `<tag>` = creates a **lightweight** tag (ie a version/release name eg `git tag v1.0.0`) at latest commit (ie pointer to current commit/HEAD) without extra metadata (eg message, author, date)
  * `-a <tag> -m "<message>"` = creates an **annotated** tag (stored as full Git object) with a (required) message, etc
  * `-d <tag>` = deletes tag
  * `-n` = lists tags with their messages (for lightweight tags, shows commit message instead)
  * `git push <remote> --tags` = push all local tags to remote
  * `git push <remote> <tag>` = push a specific local tags to remote (eg `git push origin v1.0.0`)

### Remote

* `git clone <url>` = creates a local copy of remote repo (with *origin* default name remote) including all branches & commits, and adds an (*upstream*) remote if *origin* is a forked repo (keeping track of the original)
* `git fetch` = downloads new objects/refs & updates remote‑tracking branches from a remote, without touching working tree or local branches (no files change)
  * `<remote>` = fetches remote (saved in the `.git/refs/remotes` folder, necessary after removing/re-adding a remote)
  * `--all` = fetches changes from all (configured) remote repositories, but does not merge/update local branches
  * `--prune` = fetches remote branches & removes their local copy that no longer exist remotely (local branches remain)
* `git remote` = lists all remote repos names associated with local repo
  * `-v` = lists all remote repositories names & URLs associated with local repo
  * `add <remote> <url>` = adds a remote repo to local repo (adds a *remote* section in `.git/config`)
  * `get-url <remote>` = see remote (eg *origin*) URL
  * `set-url <remote> <url>` = update the remote's URL (in the context of GitHub, the URL format `git@github.com:user/repo.git` is an SSH URL)
  * `remove <remote>` = removes remote repo (deletes *remote* & *branch* sections in `.git/config` & folder from `.git/refs/remotes`, note that even `origin` can be removed)
  * `prune <remote>` = removes local branches that no longer exist on the remote repo
  * `show <remote>` = detailed information about remote repo
* `git ls-remote <remote>` = list all remote references (including branches)
* `git pull` = `git fetch` + integrates fetched commits into current branch (`git merge` by default)
  * `<remote> <branch>` = pulls specified branch instead of tracked upstream
  * `--autostash` = stashes local changes before & reapplies after (avoids "local changes would be overwritten" error)
  * `--ff-only` = fails unless fast-forward is possible (never creates a merge commit)
  * `--rebase` = replays local commits (if any) on top of fetched ones instead of merging (linear history)
  * Config: `git config --global pull.rebase true` makes `--rebase` default, `rebase.autoStash true` makes `--autostash` default
* `git push` = pushes changes to remote branch linked with current branch
  * `<remote> <branch>` = pushes changes to a remote repo branch
  * `[-u | --set-upstream] <remote> <branch>` (eg `origin kokobranch`) = one-time link current local branch to a remote branch (create it if not exist), then pushes changes to it
  * `--force` = overwrite/push whatever is there
  * `--force-with-lease` = overwrite only if nothing changed since I last checked (ie nobody else pushed commits that I could inadvertendly erase, ie safety lock)

## Troubleshooting

* Authentication error: *could not create ssl/tls secure channel*
  * [Proven solution](https://support.captureone.com/hc/en-us/articles/360014239757) = fix by enabling TLS 1.2 (disabled by default on Windows 7)
    * Go to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols`
    * Right-click on **Protocols** folder, `New > Key`, and rename the freshly created folder to *TLS 1.2*
    * Create a new **Key** under that folder, name that subfolder *Client*
    * Create a new **DWORD (32-bit) Value** under that subfolder, set its **Name** to *DisabledByDefault* (**Data** must be 0)
    * (Optional:) restart computer if necessary

## Extensions

* **Git Credential Manager** (GCM) = provides 2FA capabilities to Git's simple 1FA authentication (mandatory for GitHub & co)
  * Stores logins in Windows Credential Store
  * Replaces the older [Git Credential Manager for Windows](https://github.com/Microsoft/Git-Credential-Manager-for-Windows)
* `git-filter-repo` = fast Git history rewriting tool (recommended replacement for `git filter-branch` & *BFG Repo-Cleaner*)
  * Safety rails: refuses to run outside a fresh clone (override with `--force`) & removes `origin` remote to prevent accidental pushes
  * Purges immediately by default: expires reflogs & runs `git gc --prune=now` (use `--dry-run` to preview, `--partial` to skip cleanup)
* `gitk` = commit history, branches and tags GUI visualizer
