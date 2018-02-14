# EPAM Contribution Guide
## How to start?
You have to:
1. Download the code style files from the project https://github.com/hibernate/hibernate-ide-codestyles and add the style files to your IDE
2. Select a task
3. Create a new branch for the selected task. The name of the branch must contain an id of the issue

## Branch policy
The rules of the branch policy are:
1. Create a branch that is linked with the branch **hibernate:master**. The new branch is a "clean copy" branch and it can only contain the commits for preparing the PR. The clean-copy-branch must have clear history. The clean-copy-branch must not contain merged commits. 
2. Create a branch that is linked with the clean-copy-branch. This branch is the "draft" branch. The name of the branch must contain the suffix "dev". The "Draft" branch can contain any changes made by a developer.
3. Code changes are moved from the draft-branch to the clean-copy-branch by the PR by squashing the required commits. This way the clean-copy-branch is protected from the direct push.

### Creation of the "clean-copy-branch" and "draft" branch
1. git remote add upstream https://github.com/hibernate/hibernate-ogm.git
2. git fetch --all
3. git checkout upstream/master
4. git checkout -b OGM-task number-task title
5. git checkout -b OGM-task number-task title-dev


## Contribution guide from the Hibernate OGM
Before contribution, please read [the guide from Hibernate OGM team](http://hibernate.org/ogm/contribute/). 

## Commit formalization rules
1. Please, remove the dot after the JIRA issue from the commit message, eg. OGM-385 (and not OGM-385.)
2. Format corrections extract to separate commit

## Useful commands
1. Command for build given module : `mvn clean install -pl <module-name> -am`  

## Useful links
1. https://www.youtube.com/watch?v=GgQzwDymLrc
2. https://www.youtube.com/watch?v=hzpXDHrT72E
