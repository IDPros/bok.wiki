This wiki page will offer step-by-step instructions for how authors, reviewers, and editors will work together within GitHub on the BoK.

# Why GitHub?
First, why the focus on GitHub? There are a few reasons:

1. Not everyone can access the Google Drive space while at work, whereas it seems everyone can get to GitHub. 

2. Emailing MS Word documents does not scale and is not transparent.

3. GitHub allows for a very transparent comment-and-review cycle. 

4. GitHub allows for a relatively easy way to compare any changes made to previous versions of the content.

GitHub is by no means perfect. It introduces a whole new vocabulary to the revision process (branches? Forks? Pull requests?) and a new set of tools that people may not be using anywhere else. That said, it is a place to start... So, let's start!

**This documentation assumes that you have installed the [GitHub Desktop](https://desktop.github.com/) software and/or the [git CLI tools](https://help.github.com/en/articles/set-up-git) and that you have a GitHub account. For more on getting started with GitHub Desktop, see (https://help.github.com/en/desktop/getting-started-with-github-desktop).**

# Step By Step
At a high level, here are the steps:

## 1. The author 'forks' the bok master repository into their own private repository. (You must fork the master repository; you can not fork a branch by itself.)

Go to https://github.com/IDPros/bok and click on the “Fork” button in the upper right quadrant of your screen.
It will likely ask you “Where should we fork bok?” If it give you that option, select your own repository. When GitHub is done forking the repository into your account, everything will look the same as on https://github.com/IDPros/bok except it will show your accountname/bok.

## 2. The author then copies that to their local system (usually by cloning to their desktop).

After you have created the fork, click on the green button that says “Clone or download”. It’s the only colored button on the screen, so it’ll be difficult to miss. When you click on it, it will ask you whether to Open in Desktop (the app) or Download Zip. Since you’ve installed the app, select Open in Desktop, and it will send you to the app.

Cloning a repository requires that you put it in an otherwise empty folder on your computer. Make sure the local path is what you want and points to an empty folder.

## 3. The author creates a branch within their own local repository (e.g., bok-chap8).

In the Desktop, the top bar should show you the Current Repository (bok), the Current Branch (master) and an option to Fetch origin (Never fetched). Click on Current Branch and then “New Branch”. Create the branch with a name like “bok-chap8”. You will now have copies you can edit of everything that was first in the IDPros/bok master branch, and then in your own copy of master. 

## 4. The author creates their content (markdown is preferred, but other formats such as HTML or MS Word are acceptable; please do not use un-editable formats like PDF).

Edit what’s there, add new files, remove old files, whatever you feel necessary.

## 5. The author commits their changes and pushes them up to their private GitHub repository.

When you have finished for the moment (because you can do this step more than once, and probably should with every major change you make) go back to the GitHub Desktop, and you will see what files you have changed. In the lower left quadrant of the app, you’ll see a blue button “Commit to bok-chap8”. Make a note of what you’ve changed in the Description field, give it a short header, and click on the button. Your Desktop will change and show “No local changes” and give you another button, “Push origin”. Click on that to upload your changes back to the GitHub servers. 

## 6. On GitHub, the author opens a pull request from their branch back to the IDPros bok repository.

You will have a new button now in your fork of the bok that says “Compare & pull request”. 

Make any notes here you like about the changes you’re introducing, and click on “Create pull request”. After that, the ball is in my court (and that of the reviewers) to review and comment on your changes, and incorporate them back into the IDPros bok master.

## 7. The Principal Editor and other reviewers will see the PR and be able to offer comments and edits on the PR.

## 8. The author goes back and makes any additional changes that comes from the reviewer comments and resubmits the PR.

## 9. The Principal Editor will accept the PR into the IDPros bok master.

At the point the Principal Editor accepts the PR and handles any final copyediting, the content will enter the queue for the various formal review periods.
