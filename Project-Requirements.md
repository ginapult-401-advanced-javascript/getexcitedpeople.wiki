## Core Requirements

* Use any, all, most, or none of what you learned ... 
    * Make sure it works great
    * Make sure it's covered in tests
    * Make sure it has no UI -- this should be a back-end project only
    * Your may build a back-end for your final project (upon instructor approval)

**At your disposal**

* Express Web Server with EJS
* Express Custom API Server
* Authentication, Authorization, RBAC
* Remote APIs
* SQL
* Mongo
* Socket.io
* ... or teach yourself something totally new this week!
 

## Workflow

* To manage Tasks ...
  * Agile / Kanban Workflow
  * Project Management System
    * [Trello](https://trello.com/b/2GAur1IN/open-shelf-a-book-wiki?menu=filter&filter=label:Lab%2014)
    * [Github Projects](https://help.github.com/articles/about-project-boards/)
    * [Jira](https://www.atlassian.com/software/jira)
    * [Azure Boards](https://azure.microsoft.com/en-us/services/devops/boards/)
    
* To Manage and Deploy Code
  * SCM: Use the strict [Git Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
  * Deployment: 
    * Local dev/feature branches
      * One Branch Per Feature
    * Staging (Pre-Production) Branch
    * Master (Production) Branch
  * Developers work locally in feature branches
  * Check-in and merge PRs against `stage` 
  * Deploy `stage` to a pre-production server (Heroku, AWS, or Azure)
  * Once verified, PR stage against master and deploy to production server
  * Protect master from direct check-ins
  * Only Leads (TAs) can merge from Stage to Master
  * Testing: Hook in Travis for live code testing
  * Automation: Automate your deployment from Stage and Master to your service of choice.


## Presentation

* Prepare a Powerpoint Style "deck" to present your project
* Slide 1: Team Name and Logo
* Slide 2: Summary of the project
* One slide for each team member. 
  * Picture, 2-3 bullet points about you
  * Introduce yourself, touch on your role in the team, and present your personal pitch.
* Slide: Describe your problem domain in more bullet points
* Slide: Sell your solution
* Move to a stellar demo of the working application
* Show Your Tests
* Slide: Detail your workflow and process
* Slide: Highlight your wins
* Slide: Highlight areas for growth
* Questions and Answers

Why a deck? It's a helpful tool to keep you on time and on focus. Also, you will spend a lot of time in dev jobs speaking in front of a deck, so this is good practice for that. Know what's on screen behind you and prepare to speak in what appears to be an 'ad-hoc' fashion in front of it.
