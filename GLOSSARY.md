# tern-worktrees

Git worktrees shown as Tern tabs, for the user and for agents, without Orca.

## Language

### Worktrees

*   **Worktree root**: The directory where the plugin makes linked worktrees, one folder for each repository. [Work with omp and ovnfs](Work-with-omp-and-ovnfs) gives how `tern-wt` finds it. A checkout is not in the worktree root: ovnfs mounts it in its own folder, by default `~/checkouts`. *Avoid*: Workspace, worktree dir
*   **Managed worktree**: A worktree that `tern-wt` makes, lists and tears down: a linked worktree at `<root>/<repo>/<slug>`, or a checkout named `<repo>-<slug>` that ovnfs opened on the main checkout. The CLI docs also call it tern-managed. JSON gives it the owner `tern` and the `kind` `linked` or `checkout`. Toasts and pickers call the two types a worktree. *Avoid*: Tern worktree, own worktree
*   **Linked worktree**: A git worktree that `git worktree add` or `omp worktree add` makes, with its refs and settings in the git folder of the main checkout. `create` makes this type when the ovnfs binary is not found or the options file sets `checkout` to `linked`, and Relocate always makes it. *Avoid*: Plain worktree
*   **Checkout**: A copy-on-write copy of a folder that ovnfs opens and mounts, with a git folder of its own in the state folder of ovnfs. A checkout is a managed worktree only in the form that **Managed worktree** gives. The main checkout is a different term: the working tree of the repository that is not a linked worktree and not a checkout. *Avoid*: ovnfs worktree, copy-on-write worktree
*   **omp-owned worktree**: A worktree in the omp worktree root that is not a managed worktree, for example a pull request checkout on the branch `pr-<n>` or a `/wt` session worktree of omp. `tern-wt` opens it where it is and does not tear it down. *Avoid*: Foreign worktree, omp worktree
*   **Pool worktree**: The detached linked worktree at `<worktree root>/.pool/<repo>` that `warm` keeps ready, so that the next `create` moves it to the new path. It holds no branch, and no command shows it. *Avoid*: Spare worktree, cache worktree
*   **Clone mode**: The omp setting `worktree.clone`. When it is true and `create` makes a linked worktree, `create` makes it with `omp worktree add`, as a copy-on-write clone of the main checkout with its ignored files. *Avoid*: Copy mode, fast checkout
*   **Worktree tab**: A Tern tab with its panes in a managed worktree. *Avoid*: Branch tab
*   **Repository session**: The one Tern session that holds the tabs of one repository: its main checkout and its worktree tabs. *Avoid*: Project session, workspace
*   **Worktree row**: A row in the Tern command palette that opens the worktree tab of one branch or pull request. *Avoid*: Palette entry, worktree command
*   **Worktree variables**: The environment variables `TERN_WT_PATH`, `TERN_WT_MAIN` and `TERN_WT_BRANCH` of a shell that starts in a worktree in the worktree root or in a managed checkout. *Avoid*: Worktree env, `TERN_WT_ROOT`
*   **Worktree segment**: The part of the Plugin segments widget of the Tern widget bar that shows the branch, and the number of changed files, of the worktree of the pane with the focus. *Avoid*: Status badge, branch indicator
*   **Worktree widget**: The `Worktree` widget that the plugin adds to the widgets of the Tern widget bar. It shows what the worktree segment shows. *Avoid*: Branch widget, worktree status
*   **Worktree index**: The list of each worktree in the worktree root and each managed checkout, with its main checkout, branch, number of changed files, owner and type. The plugin keeps it in Tern for the worktree variables, the segment and the widget. *Avoid*: Worktree cache, worktree map
*   **Relocate**: To move the worktree of a branch into the worktree root from a directory that is not in the root. When the worktree must be made again, the ignored files that are hard to rebuild come along. *Avoid*: Adopt, migrate, import
*   **Hard-to-rebuild file**: A file that a delete of the worktree loses for good: an ignored file that is not build, install or tool output (the [Options file](Options-file) gives that list), or a file in a submodule folder that is not initialized. At teardown, a copy with the bytes of the file at the same path in the main checkout does not count. *Avoid*: Secret file, precious file
*   **Work to lose**: The changes, the new files that git does not track, the submodule commits that no remote branch holds, and the hard-to-rebuild files that a delete of a worktree destroys. At teardown, a new file does not count when its name or a folder in its path starts with a dot, but a nested repository does. For a checkout, also the commits and the stash entries that only the checkout holds. *Avoid*: Dirty files, losses

### Teardown

*   **Teardown**: The removal of a managed worktree and, as the teardown policy says, of its branch. The toast after a teardown says `deleted worktree`. That is the text the user sees, not a name for the step. *Avoid*: Cleanup, delete, close
*   **Teardown policy**: The rule that tells a teardown what to do with the branch: keep it, delete it when merged, or delete it. For a checkout, it applies to the branch of that name in the main checkout, and deletes it only when the HEAD commit of the checkout holds its tip. *Avoid*: Delete mode, cleanup policy
*   **Dry run**: A `remove --dry-run`: each refusal check of a teardown, with no write and no network. The plugin closes the tab after it, then tears down. *Avoid*: Preview, check-only remove
*   **Trash folder**: The folder `<worktree root>/.trash`. A teardown moves a linked worktree into it, and a background run deletes it there. *Avoid*: Recycle bin, graveyard
*   **Force delete**: A teardown that discards the work to lose in the worktree. It moves no commit and no file into the main checkout, and does not close a tab that runs a program. *Avoid*: Force remove, hard delete

### Repositories and settings

*   **Clone root**: The directory that holds the clones of GitHub repositories, one folder for each owner. *Avoid*: Projects dir, code root
*   **Name with owner**: The form `<owner>/<name>` that identifies a GitHub repository, for example in `clone` and `new-repo`. *Avoid*: Full name, repo path
*   **Options file**: The file of user settings for the plugin, `config.json`. The [Options file](Options-file) page gives its keys. *Avoid*: Config, settings file
*   **Setup commands**: The shell commands that the `setup` key of the options file lists for one repository. They run in the worktree tab of each new worktree, where the user sees them and can stop them. *Avoid*: Setup hook, post-create script, setup script
*   **Repo picker**: The list from which the user selects a repository: one open in a session, one on GitHub, or a new one. *Avoid*: Project picker
*   **Branch picker**: The list of the branches and pull requests of one repository, with the first rows `New branch…`, `From issue…`, `Other repo…` and `Refresh list`. *Avoid*: Worktree picker
*   **Issue branch**: The branch that `create --issue` makes or reuses for one GitHub issue, `fix/<number>-<words>` or `feat/<number>-<words>`. *Avoid*: Ticket branch, issue worktree

### Tests

*   **Template repository**: A git repository that the test run builds once and each test copies, for example `plain` or `origin`. *Avoid*: Fixture repo, golden repo
*   **Scenario test**: A test that calls `main` in the test process on a copy of a template repository, with real git and in-process fakes of the other tools. *Avoid*: Integration test, end-to-end test
*   **Contract test**: A row of `test/contract.blackbox.test.ts`, which starts `bin/tern-wt` as a process and checks the exit code, the JSON line and the error envelope of one command. *Avoid*: Black-box case, smoke test
