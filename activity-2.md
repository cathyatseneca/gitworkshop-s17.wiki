This activity will essentially look at how we did everything we did in activity 1 via the github interface using git commands locally.  When we write code we aren't going to do this inside the github editor... it doesn't suit our needs. Thus, it is essential that we understand how the same ideas we looked at (repo creation, commits, branch, merge etc.) can be applied to a repo we create locally. 

## What you will need:
* A text editor (atom on the macs is a good one)
* A terminal (on the macs, use magnifying glass at top right of menu and type terminal)
* if you are using your own machine, you want git bash and some text editor

## Create a new git repo 

* Make a folder (put it in a place you can easily cd into from the terminal)
* Open the terminal and cd your way into that folder
* Put the folder under revision control by using the command:
```git init```
* Execute the command:
```ls -a```
* Notice you now have a  **.git** hidden folder.  This folder is our repository... our data base. DO NOT modify the contents of your .git folder, ignore the fact that it is there
* Type the command:
```git status```
and you shuld see:
```
On branch master

Initial commit

nothing to commit (create/copy files and use "git add" to track)
```

## Commiting a new file
* Using your text editor create a file containing
```
ABCDEFG
HIJK
QRS
```
* save it into the folder you made
* type the command:
```git status```
  * and you should see:
```
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	alphabet.txt

nothing added to commit but untracked files present (use "git add" to track)

```
* The above means that git is aware that you have an alphabet.txt file in your folder but that the file is not being tracked at all by the git database.
* To put into the database (ie into version control) you need to execute two commands:
```
git add alphabet.txt
git commit -m "some commit message"
```


## Modify the file
* edit your file by
* insert the following line after "HIJK"
```
LMNOP
```
* save the file
* type git status
## Lets look at the history
* click on the file in code tab
* click the history button (top right)
* notice there are two commits each has a 7 digit hex code associated.
* This 7 digit hexcode is actually the beginning of a much longer hex code that uniquely identifies each commit.  These are hash codes.
* notice you can look at the state of each file in each commit
* notice you can see what was changed from the previous commit in the history
* ```+``` and green indicate additions
* ```-``` and pink indicate deletions

## Branches
* A key idea that makes git unique is the ease with which you can make and merge branches
* A branch is made when you want to add something but you aren't totally sure if you want to keep it
* By default when you create a repo in git, you create a branch named master
** You do not have to keep this branch name...there isn't anything special about it
* notice at the top left there is a dropdown with the word ```master``` in it.  This is the branch you are looking at.
* more accurately it is the most recent commit within that particular branch
* To create a branch inside github click the dropdown and type a name for your new branch (suggest: alpha1)
* You can click between the two branches by using the dropdown button
* Make sure you are on your new branch (ie NOT master)
* Edit the file by typing: 
```Now I know my ABC's``` to the bottom of the file
* Commit this file (the default setting should be committing file to new branch

## Look at the history
* At this point take a quick look at the history
* in the master branch there will be one commit less than the other branch

## Look at Network graph
* In the insight tab, click graphs
* choose network graph
* The network graph is a visual representation of your branches

## Merge, Compare and pull request
* Go back into your code tab
* At this point you should have a bar with a green button at top that says "compare and pull request"
* This is because github realizes you have something in a branch that is different from master and is asking if you want to create a request to review and and accept the changes
* Hit this button
* Now, this button does not actually merge the files into master...it creates a pull request.  In otherwords it creates a request to ask if you want to merge it back together.
  * You can also make your own pull request even without that button, just go to pull request tab and hit new pull request
  * Notice the two buttons at the top.  One is labelled base.  The other compare.
  * Base is where you want the changes to go...which branch do you merge to
  * Compare is the changes you want to pull into the Base ... which  branchdo the changes come from
* In the pull request tab, you will now see merge pull request button
* Click this button to pull the changes in your second branch back to master
  * Confirm the merge
  * DO NOT DELETE THE BRANCH

## Branching, merging, and conflicts
* Be in the master branch
* Create a third branch (suggest: alpha2)
* In the **master** version commit (after the line ```QRS```:
```
TUV
```
* In the **alpha1** version commit:
```
Next time won't you sing with me
```
to the last line
* In the **alpha2** version commit (after the line ```QRS```):
```
WX
```
* Now lets go to the pull request tab and start a new pull request
* Use master as the base
* for compare switch between your two branches.... you will notice that alpha1 is followed by green checkmark and the text ```able to merge```.  If you switch to alpha2 it is followed by red X and the text ```can't automatically merge```
* Essentially this is github saying that it knows how to put together master and alpha1.  It can figure this out on its own.  However not master and alpha2 that it needs help with.
* Create a pull request to master from alpha1
* Create a pull request to master from alpha2 (yes even though it can't be done automatically)
* Lets merge in the easy one first, go to the pull request that can be automatically merged and merge it.
* In the other pull request hit the ```Resolve conflict``` button
* When you do this, you will open an editor that has what you wrote plus a number of conflict markers like the following:
```<<<<<<< alpha2````
* These conflict markers mark the places where git got confused.  It basically can't figure out what do...
  * do you want to keep the version in alpha2 and erase version in master?
  * do you want to keep the version in master and erase version in alph2?  
  * do you want to keep both?
  * do you want to switch the order?
* Your job is to figure out which parts of each version you keep and the ordering of the text.
* Edit the file so that it is correct and remove all the lines containing the conflict markers.  Hit mark as resolved button
* hit the commit merge button
* finish the pull request now that it can be automatically merged

## Summary

Here are the ideas and terms we looked at:

* repository
* commit
* branch
* merge
* conflict
* pull request
* history
* uniquely identifying hash codes
