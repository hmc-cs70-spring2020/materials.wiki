## Before you start: Setting up your Git Config
_Written by Daniel Johnson_

In order to make the most of git, you should take the time to set a few configuration options.

First, you should tell git who you are, so that it can associate your changes with your GitHub account. To do this, run

    git config --global user.name "John Doe"
    git config --global user.email jdoe@cs.hmc.edu

substituting your own name and CS email.

Next, you should set up your editor. By default, git will use vim when it needs to get input from you (such as for commit messages). If you would prefer a different editor, run

    git config --global core.editor <editor-command>

For example, if you want to use Visual Studio Code as your editor, you can run

    git config --global core.editor code

There are a lot of other configuration options that you can set, but most of them will not be useful for us. To see a list of your options, run

    git config --list

## Github's use cycle
_Written by Spencer Michaels_

_Note: the following details how to use Git from the command line. If you're interested in learning how to use Git from VisualStudio Code, visit [this page](https://github.com/hmc-cs70-fall2019/Materials/wiki/Using-Git-with-VSCode) instead._

#### 0. Cloning
The master copy of a repository is stored on GitHub itself. When you clone a project for the first time, you put a copy of the repository on your local computer; this is only done once. To clone, run

    git clone [URL]

where [URL] is the clone URL found on the repository's page as shown in the red box below. This URL can be conveniently copied using the clipboard button to its right.

![](https://i.imgur.com/tJcHyjM.png)

After cloning, Git will have created a new folder with the same name as the repository. At this point, if you run `git status` from within this folder to see the status of the local repository, you'll notice the following message.

    On branch master
    Your branch is up-to-date with 'origin/master'.
    nothing to commit, working directory clean

* The first line is related to branches, which aren't relevant to what we're doing at the moment. Branches are a way to simultaneously develop different versions of your code, then merge the versions later, for instance if you want to implement new features without affecting your original (stable) code immediately, only merging when you've fully implemented those features.
* The second line tells us that our local copy is in sync with 'origin/master', the master (main) branch at the origin (on GitHub).
* The last line tells us that we haven't made any changes.

#### 1. Editing

Change, add, or remove files within the local folder. Suppose you edit the file `README.md` so that it differs from its original state right after the repository was cloned. Then, if you run `git status` now, you might see

    On branch master
    Your branch is up-to-date with 'origin/master'.
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   README.md

    no changes added to commit (use "git add" and/or "git commit -a")

The above is a bit complicated, but the most important part is the `Changes not staged for commit` section. This simply tells us that README.md has been modified, and furthermore that this modification has not been snapshotted and packaged as a `commit`.

#### 2. Adding

`Commits` are snapshots of your work; you control what they contain. As you modify files, you can use `git add [FILE]` to add the the file to your pending snapshot, which acts like a sort of queue. (You can also use `git add .` to add everything in the current directory, or more generally `git add [DIRECTORY]`). Note that the file will be added to the commit _in its state at the time of adding_, so if you change a file after adding it to your commit,
you'll need to add it again (which overwrites the last add).

Suppose that we run `git add README.md`. Running `git status`, we then see

    On branch master
    Your branch is up-to-date with 'origin/master'.
    Changes to be committed:
      (use "git reset HEAD <file>..." to unstage)

        modified:   README.md

Note that it now says `Changes to be committed`, under which `README.md` is listed. This means that our changes to `README.md` have been queued into the snapshot (commit) you're currently accumulating.

#### 3. Committing

Once you're satisfied with the changes you've made and you've added them to your current commit, run `git commit` to package them, finalizing the snapshot. (_Only_ the files you've added will become part of the snapshot!) If ever you want to return to an earlier state, you can jump back to earlier commits, so it's a good idea to commit before adding a new feature and just after verifying that one you've added works. When you `git commit`, an editor (usually Vim) will open, saying

    [Commit message.]
    # Please enter the commit message for your changes. Lines starting
    # with '#' will be ignored, and an empty message aborts the commit.
    # On branch master
    # Your branch is up-to-date with 'origin/master'.
    #
    # Changes to be committed:
    #       modified:   README.md
    #

On the blank line above this text, it's advisable to write a short description of the changes you've made in this commit (where I've written `[Commit message.]`. After saving the file, Git will show

    [master e6aa802] Commit message.
     1 file changed, 1 insertion(+)

* The portion in brackets means we've committed to branch `master`, and our commit ID is `e6aa802`. (The ID is a hash that has long and short versions, in this case the displayed hash is the short version.) If we ever want to revert to the state of a previous commit, we can use this ID to refer to it.
* The text after the brackets is our commit message.
* The last line tells us what changes were made in this commit. (`Insertions` means "lines inserted".)

`git status` will now say

    On branch master
    Your branch is ahead of 'origin/master' by 1 commit.
      (use "git push" to publish your local commits)
    nothing to commit, working directory clean

The second line is the relevant one: it means that we have one commit locally that the origin repository (on Github) doesn't have.

#### 4. Pushing

After committing, all of your changes are snapshotted, but are still only on your local computer. If you run `git push`, Git will ask you to log in, and afterward will submit all of your new commits to be stored on GitHub. Be warned, any changes not already committed will NOT be stored!

#### 5. Pulling

If someone else updates the repository on Git, your local copy will be out of date relative to it (and you won't be able to push your changes as a result). To bring your local repository into sync with the remote repository, run `git pull`. Your local repository will be _merged with_ (not overwritten by!) the remote branch. There are a few additional steps you need to take if you have locally changed files in the repository. If you try to pull while you have local changes, Git will complain that it cannot merge with the remote branch because you have unstaged changes. When this happens, you will need to first commit whatever local changes you have. Once you have done that, you can pull, and Git will try to merge with the remote branch. However, if you have changed a line (or lines) in a file that were also changed on the remote repository, you will get what is known as a _merge conflict_. Git will prompt you to resolve this merge conflict manually by picking and choosing which lines to keep.

### Viewing git documentation
_Written by Daniel Johnson_

If you want to know about the options that a given git command takes, you can run

    git help <command>

to get more information about it. For example, running

    git help config

gives

    NAME
           git-commit - Record changes to the repository

    SYNOPSIS
           git commit [-a | --interactive | --patch] [-s] [-v] [-u<mode>] [--amend]
                      [--dry-run] [(-c | -C | --fixup | --squash) <commit>]
                      [-F <file> | -m <msg>] [--reset-author] [--allow-empty]
                      [--allow-empty-message] [--no-verify] [-e] [--author=<author>]
                      [--date=<date>] [--cleanup=<mode>] [--[no-]status]
                      [-i | -o] [-S[<key-id>]] [--] [<file>...]

    DESCRIPTION
           Stores the current contents of the index in a new commit along with a log message from the user describing the changes.

           The content to be added can be specified in several ways:

            1. by using git add to incrementally "add" changes to the index before using the commit command (Note: even modified files must be "added");

            2. by using git rm to remove files from the working tree and the index, again before using the commit command;

            3. by listing files as arguments to the commit command, in which case the commit will ignore changes staged in the index, and instead record the current
               content of the listed files (which must already be known to Git);
    ...

## Writing in Markdown
Here's a helpful guide for how to write Markdown, which is used in GitHub readmes, issues, and comments:

[Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

GitHub also has some special additions:

[GitHub Flavored Markdown](https://help.github.com/articles/github-flavored-markdown/)