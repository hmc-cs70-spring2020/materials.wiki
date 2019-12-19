# Git and GitHub

GitHub is a wrapper to `git`, which is a *version control system*. Version control systems keep track of changes to files, and make it easier for people to collaborate on big projects. You'll only collaborate with one partner at a time in CS70, and you'll always work together, but you'll still be able to take advantage of some of the great things that come from using version control. 

## Repositories

Each of your assignments will be distributed as a *repository*, which is a collection of files that share things like their record of changes and list of people who can access them. Right now, you're looking at your repository for Homework 0. It contains a couple of files (`README.md` and `WrittenAnswers.md`). It also has several *Issues* that keep track of things that need to be done in the repository. 

## Cloning

To make changes to the files in a repository, you need to make a copy of the files on the computer that you're working on. That step is called *cloning* the repository. You will need to create a *clone* of your repository on every computer that you want to use to work on the assignment. 

You can get the right path for cloning a repository by navigating to it on GitHub, clicking the green "Clone or download" button, and copying the url that is displayed. Then on the command line, run:

```
git clone https://path.to.repo.git
```

(but with the url you copied instead of https://path.to.repo.git!)

## Committing

`git` keeps track of different versions of your files, but it won't remember a new version unless you tell it to. To tell it to store a new version, you use the `commit` command. When you commit, you should include a message that describes how this version is different from previous versions. For example, to commit changes to the file `cowsAreAwesome.md`, we could use the command: 

```
git commit -m "Adds emphasis on just how awesome Cows are" cowsAreAwesome.md
```


## Pushing

Even if you make changes to a file on your computer and tell `git` to save them, the copy of your files that's on GitHub still won't have changed. You have to tell `git` to share the changes with the copy of your repository that's stored online on GitHub. To do that, you can use the `push` command: 

```
git push
```

## Pulling

Since you can have copies of your repository on many different computers, it's possible that changes could get `push`ed to GitHub that you don't know about on your own copy. To check for changes that may have been `push`ed from another copy of the repository, you can use the `pull` command: 

```
git pull
```

## Merge Conflicts

If you make changes to a repository and someone else *also* makes changes, `git` will try to merge (combine) those changes. Sometimes, though, it won't be able to figure out how to combine them, and you'll end up with a *merge conflict*. The easiest way to avoid merge conflicts is to always `pull` before you start changing code and `push` when you finish a work session. If you do find yourself with a merge conflict, a prof or grutor will be happy to help you resolve it. 

## Rolling Back

Sometimes you save a new version of your code, then realize that you wish you'd kept an older version! If that happens, you can *roll back* to a previous version of your code. There are lots of options here, and we recommend that you check with a prof or grutor if you don't feel comfortable finding right one on your own. We're happy to help! 
