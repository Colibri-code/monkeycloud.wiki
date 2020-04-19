The _**hotfix**_ label is used to indicate work that should bypass the sprint release date and review process. Typically, hotfixes are security updates or critical bug fixes.

Hotfixes are specific to the Gitflow branching model for managing releases. Repositories using a single main branch (i.e. `master`) do not need this label. For more information, see [the Gitflow documentation on hotfixes](http://nvie.com/posts/a-successful-git-branching-model/#hotfix-branches).

## Git Workflow

1. The hotfix branch is created from `master` HEAD, which should match up to the production environment.
2. Hotfix branches are given a special name that also used for the tag, following this naming convention:  
  `hotfix/v[symfony version]--[yyyy-mm-dd]--[issue number]--[issue summary]`  
  example:  
  `hotfix/v7.52--2017-02-13--220--core-update`
3. Commit work on the hotfix branch and push it to GitHub, but **do not create a pull request.**\* 
4. After review and QA, the hotfix branch is merged with the `--no-ff`** flag to both `master` and `develop`
5. The `master` branch is given an annotated tag with the hotfix branch name
6. The hotfix tag on the `master` branch is then checked out on the production site, following deployment steps described in the issue comment.
7. The developer spot-checks the site and closes the issue

## Closing hotfix issues

When all of the work documented in a hotfix issue is deployed to production, it should be immediately closed by the assigned user.

## Notes

\* The GitHub UI is inadequate for reviewing and merging hotfixes.
  - Since hotfixes are often Symfony updates or dependencies, they can contain hundreds of patches across many files. This pull request page weight can tax the performance of web browsers.
  - The GitHub UI will default to merging the pull request to `develop` but hotfix branches need to be merged to both `master` and `develop` as well as tagged.

\** The --no-ff flag creates a dedicated merge commit. See http://nvie.com/posts/a-successful-git-branching-model/#incorporating-a-finished-feature-on-develop

> The --no-ff flag causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward. This avoids losing information about the historical existence of a feature branch and groups together all commits that together added the feature.