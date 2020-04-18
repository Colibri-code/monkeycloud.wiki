## Getting Started with Git

### Configure Git to use your Colibricode email address

Your Git commits history is often visible to clients and collaborators. A Colibricode email address assures them that you are part of our organization and an authorized contributor to the project.

* Add your Colibricode email address as either the primary or a secondary email address on your GitHub user account.  
  See https://github.com/settings/emails
* (optional) At the bottom of the [notifications](https://github.com/settings/notifications) tab, tell GitHub to
  send notifications for Colibricode repositories to your Colibricode email address.

Either:

* Set Git to use your Colibricode email address globally.  
  `$ git config --global user.email your_email@colibricode.com`  
  See [Setting your email address for every repository on your computer](https://help.github.com/articles/setting-your-email-in-git/#setting-your-email-address-for-every-repository-on-your-computer)  

Or:

* Configure your Colibricode email address on a per-repository basis.  
  Within the given project's repository folder:  
  `$ git config user.email "your_email@colibricode.com"`  
  See [Setting your email address for a single repository](https://help.github.com/articles/setting-your-email-in-git/#setting-your-email-address-for-a-single-repository)    

### Create a Global Gitignore File

The projects that you work on will have their own .gitignore files, but they are strictly for project-specific code and should _never_ contain development environment artifacts or database dumps. Set up a global .gitignore file to exclude any developer tool files, such as IDE project (.idea), Vim swap (.swp) files, or OS X finder (.DS_Store) files.

* To create a global gitignore, type this into the terminal:
`git config --global core.excludesfile ~/.gitignore_global`
* Add this to it: https://github.com/Colibri-code/guide/blob/master/.gitignore_global

### Change the default Git comment character

Git starts comment lines with the "#" character. This can cause problems when writing git commit messages that also begin with the "#" character –– GitHub issue numbers, in particular. To avoid that conflict, simply change the default git comment character to semi-colons by entering the following command on the terminal:

`git config --global core.commentchar ";"`

## Writing good commits

### Make sure your commit only has what's necessary to make the changes you need.
* Avoid whitespace changes (see image 1).  
  * _Why_: improves readability, reduces unnecessary merge conflicts.  
  * _Exception_: you're actually fixing something like indenting.

* Separate independent changes into separate commits when possible.  
  * _Example_: when updating contrib modules, create a separate commit for each module.  
  * _Why_: improves readability, allows changes to be easily reversed later using `git revert`.  

* Avoid unnecessary refactoring.  When necessary, commit refactoring changes separate from code updates.  
  * _Example_: When patching a module, create one commit to patch it and a second commit to moving it to the patched folder.  
  * _Example_: When moving a function to a new file, create one commit to move it and a second commit for any changes to the function itself.  
  * _Why_: avoids obscuring functional changes (like a module patch).

### Write a good commit message
* Always use a descriptive, imperative full sentence (ending period can be omitted for brevity). Provide adequate context and explain the purpose of the commit. The message should say what it will do when you apply the commit, not describe the process for making it.
  * _correct_: `#285 Format price values in LinkShare feed`  
  * _wrong (not imperative)_: `#285 Formatted price values in LinkShare feed`  
  * _wrong (not capitalized)_: `#285 format price values in LinkShare feed`  
  * _wrong (not a full sentence, inadequate description)_: `#285 Theming tweaks`  

* Preface your commit message with the relevant issue number. If there is no existing issue for your work, create a new one and commit against it.
  * _Example_: `#285 Format price values in LinkShare feed`  
  * _Why_: This integrates the commit with the GitHub issue queue.  But even if it doesn't, 
  it allows someone to go back later and find all the commits related to a ticket so they can see the
  history of that issue by running the following:

    `git log  --grep=[issue-number]`  
    Example: `git log --grep=#285`


## Tricks and tips

### Clean up local copies of remote branches

After a branch has been removed from the remote repository (usually `origin`)
you will still have tracking branches (the ones you see with `git branch -r`) in
your local repository. Try

```
git remote prune --dry-run origin
```

and, if you like what you see, repeat the command without the `--dry-run` flag.

This will not delete the branches that you have checked out locally (the ones
you see with `git branch`). You can list them with

```
git branch -vv
```

and the `-vv` flag will show how each branch compares to the branch it is
tracking (if any). You can then delete the branches you no longer need. If there
are a lot, and you want to get fancy, then you can check out
[this answer](http://stackoverflow.com/a/33548037/3130080)
on StackOverflow.

### Ignore Local Changes

Use this tip with caution!

Sometimes, you want to make changes to your copy of a file but do not want to
commit those changes.
For example, one project the git repository includes a file that specifies
an IP address for the VM that it creates.
This IP address conflicts with another VM on my system, so I want to change it
for myself only.

Short version:

```
git update-index --assume-unchanged FILENAME_TO_IGNORE
```

I got that command from this answer on
[StackOverflow](http://stackoverflow.com/a/21756612/3130080),
and there is more information there than we have room for here.
