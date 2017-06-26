## Working Together Via Github

* This is a group activity.  Please organize into pairs.  If there is an odd person, one group may have 3 people.
* (designate one person to be person1, person2, (and person 3 if you have 3 in your team) in the instructions below)

## Making a new repo (with an existing repo)

* Each member of each team should create a new repo locally.  
  * To avoid naming conflicts later, make sure you are all using a different folder name. 
* In this new repo each member will create a text file.  
* Place the text below into a file (depending on who you are). 
* add and commit the file to your master branch
* Go to github.com and create a new repo but **DO NOT** make initialize with a readme
* This will provide a page that will give you instructions on how to either create a repo or put an existing repo into github.
* Click the https button in the first box
* follow the instructions on how to push an existing repo into github but executing the commands shown

### Text to be placed:
#### Person1
```
twinkle twinkle little star
how I wonder what you are
up upon the word so high
```

#### Person2
```
the itsy bitsy spider
crawled up the waterspout
down came the rain to wash the spider out
```

#### Person3
```
the wheels on the bus go round and round
round and round
round and round
```
## Submit an issue
One feature in github is the issue tracker.  An issue tracker is a system that allows someone to submit a ticket about a problem or feature request.  Submit the following issues (separately)
* First letter should be capitalized in each line
* Submit an issue into your partner's issue tracker to request the 4th line of the song (see below for 4th line text)

For teams with 2 people, just submit to each other's issue trackers
For teams with 3 people
person1 submits to person2's repo
person2 submits to person3's repo
person3 submits to person1's repo

## Fixing an issue in your own repo
* Pick one of the two issues to fix in your own repo
* Create a branch named after the issue number you are fixing in your local repo   (for example issue1-fixcaps)
* Go into that branch and make the fix
* Add and commit
* push to your repo into this new branch.
```git push origin iss1-fixcaps```
* When you go back to github you should now see that there is a new branch in your repo (and a button to create a compare and pull request)
* Issue the pull request
* merge into repo
 
## Forking a repo
In github you can create a fork of someone else's repo.  This essentially mean you are making a duplicate of someone else's repo into your own account.

* Fork the repo you submitted issues to
* clone your fork of the repo locally
  * go into a folder that isn't under revision control (for example the Desktop)
    * this step is important, do not put repos into each other!
  * type: ```git clone <your forked repo's url>```
    * the forked repo's url can be found by copying it from the clone or download button in the repo
* create a branch named after the issue number (iss14 for example) fix whatever needs fixing in your partner's repo (ie you are trying to solve the problem in your partner's song, not your own, so it has to match their issue number)
* checkout that branch
* add the text
* push to your repo
* create a pull request into your partner's repo


### Fourth line:

#### Person1's song
```
like a diamond in the sky
```

#### Person2's song
```
then came the sun that dried up all the rain
```
#### Person3's song
```
the wheels on the bus go round and round
```

* partner then accepts pull request and merges in changes