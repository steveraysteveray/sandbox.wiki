# QUDT Best Practices for Github

This is a brief cheat sheet for good practices as we use Github for QUDT.
There are essentially three stages:

1. [Making changes to file(s)](./GoodGitPractices#making-changes-to-file(s))
1. [Submitting a pull request for review](./GoodGitPractices#submitting-a-pull-request-for-review)
1. [Reviewing and merging](#lets-reference-another-page)


## Making changes to file(s)
1. Ensure you are up to date:
```
    git checkout master
    git pull
```

2. Create a new branch for your work. Please name your branch beginning with your initials, a hyphen, then 
   some topical name:
```
    git checkout -b srr-mynewbranch
```
3. Do all your changes and additions and testing on this branch (srr-mynewbranch in above example). This might last for days or more. 
4. Check that all the changed files are the ones you intended using the 'git status' command below.
```
    git status
```
5. If so, add them for tracking (you can also add individual files or files satisfying regular expressions):
```
    git add -A
```
6. Frequently commit, so that each change can be tracked and rolled back if needed.
```
    git commit -m 'Descriptive message about the change'
```
7. Bring in the latest changes in master before you push:
```
    git checkout master
    git pull
    git checkout srr-mynewbranch
    git merge master
```
8. Push your branch to the remote. The first time, you'll need to create the branch on the remote:
```
    git push --set-upstream origin srr-mynewbranch
```
   Later, when you are on your branch, you can just say
```
    git push
```
Blah blah
Another blah blah from testbranch

## Let's reference another page. 

[Go to top](#qudt-best-practices-for-github)
