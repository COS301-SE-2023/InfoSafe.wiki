## GitHub Structure
Our repository structure is that of a monorepo, a single repository project. Within this single repository however we have to separate directories for the Backend and Frontend as well as a directory for Documentation.

### Frontend
This directory contains the directories for the components and styling for the frontend.

### Backend
This directory contains the program application as well as the directories for models, controllers, services and repositories.

## GitHub Organization
### Development
As stated in the [Branching Structure Page](https://github.com/COS301-SE-2023/InfoSafe/wiki/Workflow-and-Branching-Strategy), the organization of the work is described briefly. For a more in depth understanding please follow the link to the wiki page.

* Main - The main branch of the repository. No development ever takes place here. This branch is only used for the final working product and for the product we will showcase on demo days. The dev branch will be merged into main for these purposes.

* Dev - This is the main working branch of the repository. No development take place here either. Feature branches are created of this branch and then merged back into the dev branch upon completion and everything is working.

* Feature Branches - These branches are created for development purposes. A team member will create a branch off of the dev branch in order to implement a feature.


## GitHub Management
### Issues
In our project we make use of issues to keep track of everything that needs to be done. We try to breakdown tasks to be quite granular so information or aspects of the project are not lost. 

When issues are created, a description of what needs to be done is also noted so that it can very clearly be seen what is being worked on and what aspect of that project part is being done. Issues are also given labels so increase the description and understanding of what is happening. Members of the team can create issues and assign themselves or other members to an issue.

### Issue Status
Issues pass through a few phases or statuses in order to be completed, namely Todo, In Progress, Needs Testing, In Review and Done.

* Todo - When they are initially created they are in the todo state. This means the issue has been created but work has not started yet.

* In Progress - This status indicates that work has started on the issue and that the assignee is currently involved with it.

* Needs Testing - This status is mostly for development issues that have been implement but require unit tests or integration tests before they can move further.

* In Review - This status indicates that the assignee is satisfied with the work they have completed and would like it to be reviewed by another team so that it can be closed.

* Done - This means the issue has been resolved and all work associated to that issue is completed.
