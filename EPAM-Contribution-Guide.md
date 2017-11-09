
# EPAM Contribution Guide
## How to start?
You have to:
1. Download code style files from project https://github.com/hibernate/hibernate-ide-codestyles and add style files to your IDE
2. Select a task
3. Create new branch for selected task. Name of the branch must contains issue id

##Branch policy
Rules of branch policy are :
1. create branch that linked with branch **hibernate:master**. The branch is "clean copy" and contains commits for preparing PR only. The clean-copy-branch must contains clear history. The clean-copy-branch must not contains merge commits. 
2. create branch that linked with clean-copy-branch. The branch is "draft". Name of the branch must contains suffix "dev". "Draft" branch can contains all that developer needs.
3. code changes is moved from draft-branch to clear-copy-branch by PR with squashing commits. In this way, clear-copy-branch must be protected from direct push

### creation of "clear-copy-branch"
1. git remote add upstream https://github.com/hibernate/hibernate-ogm.git
2. git checkout upstream/master
3. git checkout -b OGM-task number-task title


## Contribution guide from Hibernate OGM
Before contribution, please read [guide from Hibernate OGM team](http://hibernate.org/ogm/contribute/). 

## Commit formalization rules
1. Please, remove the dot after the JIRA issue from the commit message, We simply write OGM-385 (and not OGM-385.)

## useful links
1. https://www.youtube.com/watch?v=GgQzwDymLrc
2. https://www.youtube.com/watch?v=hzpXDHrT72E

## troubleshooting
1. the project not build by JDK 9. Use JDK 1.8