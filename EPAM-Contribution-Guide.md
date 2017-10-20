
# EPAM Contribution Guide
## How to start?
You have to:
1. Download code style files from project https://github.com/hibernate/hibernate-ide-codestyles and add style files to your IDE
2. Select a task
3. Create new branch for selected task. Name of the branch must contains issue id

##How to create branch for task?
1. git remote add upstream https://github.com/hibernate/hibernate-ogm.git
2. git checkout upstream/master
3. git checkout -b OGM-<task number>-<task title>


## Contribution guide from Hibernate OGM
Before contribution, please read [guide from Hibernate OGM team](http://hibernate.org/ogm/contribute/). 

## Commit formalization rules
1. Please, remove the dot after the JIRA issue from the commit message, We simply write OGM-385 (and not OGM-385.)