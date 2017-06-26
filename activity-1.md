# Learning about git terminology through github

In this first activity we will learn some basic git terminology by creating repo on github.

## What you will need:
* A web browser
* A github account

## Create a new git repo

* log into github
* click + sign at top right and select new repo
* choose a name for this repo  (suggestion: gitwsrepo)
* this repo can be public
* check the the "Initialize with a README" checkbox
* hit create button

## What you get with each repo

Once you have a repo in github, there are a number of things that come with the repo.  Notice the row of tabs at the top of the screen.  The first tab name code is essentially every file your repo tracks.  Currently there is a single README.md file.  The other tabs are:

* issues
* pull requests
* project
* wiki
* insights

(these have changed over time and may change again in future).  A repo in other words can help you organize a project, provide space for feedback, documentation, and some basic analytics.  For this first activity we will use only the code tab

## Commiting a new file
* Make sure you are in the code tab
* Hit the new file button
* give the file a name (suggestion: stars.txt)
* Edit the file by adding the following to it:
```
twinkle twinkle little star
how I wonder what you are
like a diamond in the sky
```
* hit the commit new file button (keep the default Commit directly to the master branch setting in the radio buttons)

This file is now known to git.  git is storing a version of this file

## Modify the file
* click link for the file you created in the last step 
* hit the pencil icon in top right to edit the file
* insert the following line after "how I wonder what you are"
```
up upon the world so high
```
* then click commit changes button

## Lets look at the history
* click on the file in code tab
* click the history button (top right)
* notice there are two commits each has a 7 digit hex code associated.
* each hex code is a unique representation of a particular commit
* notice you can look at the state of each file in each commit
* notice you can see what was changed from the previous commit in the history
* ```+``` and green indicate additions
* ```-``` and pink indicate deletions
