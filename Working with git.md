# Working with git

With the project proposals finished, I expect that you will be starting your first forays into git and github.
However, for many of you git and the command line are things that are very new to you. Further, I have seen that some groups have been using git in very creative, but unintended ways.
That is why I go over some git related stuff to help you understand some of the  basics of using git.

## Git from the command line or using a git client

A variety of git clients exist (github client, sourcetree etc.) that give you a graphical interface to git. Further, most modern editors (VScode, Atom, Sublime etc.) often have git integrated into the program. While these may seem like great way to avoid using the command line, if you don't understand what the commands are doing to your repository, it will make things harder down the line.

If you haven't yet, you should definitely consider doing a git tutorial. Here is one that is from github which you run from your computer:

- https://github.com/jlord/git-it-electron

I haven't done this tutorial myself but it will help you install git and get started working with git on your computer and also how to use it in tandem with modern editors (they use atom).

Since some of you have already gotten started with committing and pushing stuff I will outline the basic workflow.
The git bash client in windows also uses Linux terminal commands I will list a few basics here. I still recommend you do a real tutorial to get started.

### First steps

Install the git client. The easiest way to do this is actually just to install github desktop. This will also install a git bash program which you can open and will open a linux-like command line. Same for Mac OS, where you can simply start the normal terminal once git is installed. You can also try to use the windows terminal if you really feel like it, but I wouldn't recommend it.

If you are a windows user and want to learn how it is using the linux bash terminal, you can try using the windows subsystem for linux (WSL) which you can install under Windows 10.

- https://docs.microsoft.com/en-us/windows/wsl/install-win10
- https://biogui.readthedocs.io/en/latest/build_wsl.html

But this requires some basic knowledge of linux just so you know what you are getting into.

### Open the Terminal and navigate to a folder

Once you open a terminal you will probably be in your home directory. To find out where you are, type `pwd` and press ENTER. This will give you information in which directory(folder) you are.

To navigate somewhere else you can use the `cd` (change directory) command. Everything written after a `#` is a comment and will not be executed. 

```bash
heyer~$ pwd # Where I am
/home/heyer
heyer~$ cd teaching/ ## Linux command to change to a directory on the command line
heyer~/teaching$ 
cd /home/heyer/Directory ## The ~ is synonymous to your home directory (only for linux)
```

Try to navigate somewhere else and use `pwd` to check where you are.

### Download your repository

Great now lets say you are in a folder where you want to Download your repository.

```bash
heyer~/teaching$ git clone https://github.com/datascience-mobi/project-05-group-01
Cloning into 'project-05-group-01'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), done.
Checking connectivity... done.
heyer~/teaching$ 
heyer~/teaching$ cd project-05-group-01/
heyer~/teaching/project-05-group-01$ 
```
In your terminal this may look a little different but we have now downloaded the repository of group one from github. The download link is always featured on the main page of your git repository under "clone or download". Using git clone always creates a new folder with the name of the repo.

Now check whats going on with it `git status`

```bash
heyer~/teaching/project-05-group-01$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working tree clean
heyer~/teaching/project-05-group-01$ 
```

So we are at the master branch with a clean working tree and nothing to do.
Lets take a look at the files here:

```bash
heyer~/teaching/project-05-group-01$ ls
README.md
heyer~/teaching/project-05-group-01$ 
```

With the `ls` command (list) will list all files and folders in the directory you are in.

### Making and committing changes

Now is the point where you start making changes and adding files. You can just normally do this with your editor of choice.

Let's say you changed the README.md file and added one new file in the directory. If we check the repo's status we will see changed files.

```bash
heyer~/teaching/project-05-group-01$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   README.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        Data_loading.R

no changes added to commit (use "git add" and/or "git commit -a")
heyer~/teaching/project-05-group-01$ 

```

So now we see that we haven working on the master branch, changed one file(README.md) and added one new file which is not being tracked by git yet.
Lets see what I changed in the README with `git diff`.

```bash
heyer~/teaching/project-05-group-01$ git diff
diff --git a/README.md b/README.md
index 631adba..cbb5796 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,4 @@
 # project-05-group-01
 group-01-project-5-1 created by GitHub Classroom
+
+Here are som Important changes I made to the README file.
heyer~/teaching/project-05-group-01$
```

The lines marked with  `+` are the ones I added. Had I removed anything these would be marked with a `-`.

Now lets stage these changes to prepare to commit them.

```bash
heyer~/teaching/project-05-group-01$ ls
Data_loading.R  README.md
heyer~/teaching/project-05-group-01$ 
heyer~/teaching/project-05-group-01$ git add Data_loading.R README.md 
heyer~/teaching/project-05-group-01$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   Data_loading.R
        modified:   README.md

heyer~/teaching/project-05-group-01$ 
```

Using `git add` I now have staged my changes to be committed to the repository locally. To commit the files run:

```bash
heyer~/teaching/project-05-group-01$ git commit -m "Updated README. Added data_loading R script."
[master dadbd68] Updated README. Added data_loading R script.
 2 files changed, 13 insertions(+)
 create mode 100644 Data_loading.R
heyer~/teaching/project-05-group-01$ 
heyer~/teaching/project-05-group-01$ git status
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)
nothing to commit, working tree clean
heyer~/teaching/project-05-group-01$ 
```

We are now one commit ahead of the remote repository. Taking a look at the commit history using `git log` shows us the last commits:

```bash
heyer~/teaching/project-05-group-01$ git log
commit dadbd68783fd2fb64ba244abd4fd35511c60731a
Author: Christian-Heyer <c.heyer@dkfz-heidelberg.de>
Date:   Mon May 27 16:56:15 2019 +0200

    Updated README. Added data_loading R script.

commit a8ebc84ca65ee72e5c7ac7a10fe9aeb77f5f868f
Author: ashwini-kr-sharma <46895034+ashwini-kr-sharma@users.noreply.github.com>
Date:   Tue Apr 9 18:38:36 2019 +0200

    Create README.md
heyer~/teaching/project-05-group-01$ 
```

If we now would do `git push` this will publish the changes to the github repository. I will not do it since it will add some dummy files to group one's repository.

In case you there are new changes on github you want to download you can use `git pull` to get these and add them. However, this may fail if you had made changes to your local repository causing a merge conflict. How to resolve these is a bit to much to go over now, but since most git tutorials cover this I strongly recommend you go over this in an interactive tutorial of your choice (or the one linked above).

I will soon add a chapter on branches here and working with branches. Also some useful links are also on the [Project Description Page](https://github.com/datascience-mobi/05-cancer-genomics). Especially the git flight rules can help you if you want to do something with git but don't know how.
