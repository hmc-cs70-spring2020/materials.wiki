# Git and GitHub

GitHub is a wrapper to `git`, which is a *version control system*. Version control systems keep track of changes to files, and make it easier for people to collaborate on big projects. You'll only collaborate with one partner at a time in CS70, and you'll always work together, but you'll still be able to take advantage of some of the great things that come from using version control. 

The first time you work with an assignment from GitHub, you will need to [install Git](https://git-scm.com/downloads).

## Repositories

Each of your assignments will be distributed as a *repository*, which is a collection of files that share things like their record of changes and the list of people who can access them. 

## Cloning

To make changes to the files in a repository, you need to make a copy of the files on the computer that you're working on. That step is called *cloning* the repository. <!--You will need to clone your repository for every homework, but you should do this only once on each computer that you use: the first time you are working on a homework assignment.-->
You will need to create a *clone* of your repository each time you use the Guest account in the CS department computer labs, since those computers delete local files after you log off. If you are using your own computer, you would clone the assignment repository once.

First, create a New File in VSCode, then open the Terminal on VSCode, as shown below:

![](https://github.com/hmc-cs70-spring2020/materials/blob/master/images/terminal.png)

Next, you will get the right path for cloning a repository by navigating to it on GitHub, clicking the green "Clone or download" button, and copying the URL that is displayed. 

![](https://github.com/hmc-cs70-spring2020/materials/blob/master/images/clone-url.png)

Then run the following on the terminal of VSCode editor:

```
git clone https://path.to.repo.git
```

(but with the url you copied instead of https://path.to.repo.git!)

![](https://github.com/hmc-cs70-spring2020/materials/blob/master/images/clone.png)

The clone will create a folder in your current directory. Open the folder in VS Code by using File->Open, finding the name of the directory, then choosing Open without selecting any files. 

Open the required file using VSCode to work on it and proceed to the next step.

## Staging

To ask `git` to start tracking a file, you will need to *stage* it. Git will track the staged file and ignore the rest of the files in the folder.

As soon as you make changes to the files from the cloned folder or create a new file in it, you will see the notification pop up on the left bar, as shown below.

![](https://github.com/CianteJones/VSCode-Instructions/raw/master/tabbar.png)

You will need to click on the pluses to stage the files.

![](https://github.com/CianteJones/VSCode-Instructions/blob/master/stage.png)

## Committing

`git` keeps track of different versions of your staged files, but it won't remember a new version unless you tell it to. To tell it to store a new version, you should first include a message that describes how this version is different from previous versions. 

![](https://github.com/CianteJones/VSCode-Instructions/raw/master/commit.png)

Then click on the right mark to commit the changes.

![](https://github.com/hmc-cs70-spring2020/materials/blob/master/images/commit.png)

## Pushing

Even if you make changes to a file on your computer and tell `git` to save them, the copy of your files that's on GitHub still won't have changed. You have to tell `git` to share the changes with the copy of your repository that's stored online on GitHub. To do that, you need to `push` the files in your machine to Github.

![](https://github.com/CianteJones/VSCode-Instructions/raw/master/push.png)

## Pulling

Since you can have copies of your repository on many different computers, it's possible that changes could get `push`ed to GitHub that you don't know about on your own copy. For that, you need to pull the copy from Github to your machine before you start working on it. It is similar to the push option above. In CS70, this step will most often be important if you've worked on an assignment on your partner's computer. 