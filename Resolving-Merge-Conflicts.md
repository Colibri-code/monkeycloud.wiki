When we are actively working on multiple features for a project, there will be times when a feature branch cannot be merged cleanly into the `develop` branch.  When this happens, resolve the conflicts on the feature branch so that it can be merged cleanly into `develop`.

1. Check out the feature branch:
   `git checkout feature/123-short-description`
2. Rebase the feature branch:
   `git rebase develop`
3. Resolve the merge conflicts.  Sorry, this part is inherently difficult!
   1. Use a merge tool or directly edit the files with conflict markers.
   2. Stage the changes:  `git add ...`
   3. Continue the rebase:  `git rebase --continue`
   4. Repeat as needed.
4. If you have already created a pull request, then close it.
   If you have already pushed your branch to the remote (usually GitHub), then remove it.
   1. Alternatively, create a new branch:  `git checkout -b feature/123-short-description-updated`
   2. See [Do not rebase commits that you pushed to a remote repository](https://github.com/Colibri-code/monkeycloud/wiki/Git-Branching,-Merging-and-Rebasing#do-not-rebase-commits-that-you-pushed-to-a-remote-repository).
5. Push your rewritten or new branch to the remote:
   `git push -u origin`
6. If you are ready, then create a new pull request.
   Add a comment referencing the old one:  for example, "This replaces PR #124".

## Notes

Resolving merge conflicts is difficult and error-prone.  Consider re-doing the work from scratch instead of resolving the conflicts, especially if you are working with Features.

### Ours/Mine vs Theirs

If you choose to rebase with one of the options `-X ours` or `-X theirs`, remember that:
- `ours` or "Mine" will use changes from the `develop` branch
- `theirs` will use changes from the feature branch.

---

An alternative workflow is to resolve the conflicts when merging into `develop`.  This may be appropriate if a junior developer is working on the feature branch and a senior developer is reviewing and merging.  Otherwise, we prefer to resolve conflicts on the feature branch because it keeps the git history a lot cleaner.

---

Another alternative is to merge instead of rebase:  `git merge develop`.  This has several advantages and disadvantages.

### Advantages to rebasing

- Resolve conflicts one commit at a time.

### Advantages to merging

- Do not rewrite history.
- Fewer abandoned pull requests.

---

For complicated conflicts, consider using a proper merge tool.

- [Vim](http://www.vim.org/) with diff mode and the [fugitive](https://github.com/tpope/vim-fugitive) plugin
- [Beyond Compare](https://www.scootersoftware.com/)

With [`git mergetool`](https://git-scm.com/docs/git-mergetool) you can automatically open your preferred tool on all files that have conflicts.