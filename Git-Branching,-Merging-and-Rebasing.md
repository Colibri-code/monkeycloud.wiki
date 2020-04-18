## Git Flow Branching Strategy

Colibri code's workflow is based on the [Git Flow](http://nvie.com/posts/a-successful-git-branching-model/) methodology.


Repositories generally contain the following three types of branches:

### Master 
* Always represents a "production-ready state".  Never commit to master unless the code is ready to go live.
* Releases should be tagged. The recommended tag format is:  
```
v[drupal-version]--[yyyy-mm-dd]--[sprint code]-[optional release-description]
```
  for example:
```
v7.50--2016-10-14--S10
```
* Hotfix commits include the relevant issue number instead of the sprint code  
```
v7.51--2016-10-17--255-core-update
```


### Develop 
* Represents code that is intended to be part of the next release (but is still subject to change and may still need some testing).
* Don't deploy code from developing without checking with your team to make sure any commits on it are ready for production.

### Feature branches
* Contains code that is "in progress" and may not be ready for release when the next deployment happens.
* Use naming convention when branching: `feature/[issue#]-[short-summary]`
  * _Example_: `feature/51-removing-users`

### Pull Requests
* Submit a [pull request](/colibri-code/guide/wiki/Pull-Requests) when you are done and ready to merge code to master

## When to Merge vs. Rebase

### When getting a "rejection" error when you try to push
* Never run `git pull` in this scenario.  Always run `git pull --rebase` instead.
* This avoids useless, messy merge commits.
* If you already ran `git pull` while on the `feature/123-foo` branch, then you should be able to recover with `git rebase origin/feature/123-foo`.
* Read more: http://randyfay.com/node/103

### Do not rebase commits that you pushed to a remote repository
* For example, you may wish to push a feature branch up to demo on a staging server. After this demo, the code on this branch falls behind the develop branch. To get it up to speed, you may want to rebase the feature branch onto the more recent commits on the development branch. Before rebasing, delete the remote feature branch and make sure that no other developers have pulled this branch down locally, or else duplicate commit hashes may accidentally be created.
* Read more: http://git-scm.com/book/en/Git-Branching-Rebasing#The-Perils-of-Rebasing

### When working sharing code between develop and master
* Always merge, never rebase  
  * _Why_: you should never overwrite history in these two branches (which a rebase would require) because any other feature branches and any work that anyone else is doing on the project is based on them.