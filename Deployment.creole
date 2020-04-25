Development Workflow:
# Define modifications to be done, unless trivial change
## Open JIRA issue ticket; note Issue number (#) for branch name below
## `git checkout -b CH-#` (if for some reason, changes were already made, use `git stash` before this checkout)
# Make changes. The following is the entire environment setup for coding.
## Ensure Database is running 
### (MongoDB - TODO: command)
## Ensure Web API is running 
### (Node - TODO: command)
## Run `npm test` to keep unit tests continuously running
## Run `npm e2e` before committing
## VS Code is used as the IDE
# Commit and Push to GIT
## `git add` (to all files to commit)
## `git commit -m "message"`
## `git rebase CH=# master`
## `git push`

Environments:

* Development - local machine, VS Code IDE 
** Data: json-server (seed data archived but to be ignored after git clone)
** Lifetime: local machine

*  Testing - on every commit, deploy code and perform unit and integration tests
** Data: reset data to testing/staging data (using script)
** Lifetime: temporary container (i.e. just to test whether can push to staging)

* Staging - on successfully-tested commits, deploy code automatically to permanent environment
** Data: same data as testing environment (using same script, thus ignoring possible changes made during testing).
*** Scripting note: This data should be significant, as staging environments usually contain fully-featured data.
** Lifetime: permanent (used for demos and QA)
** Requires Testing environment tests to succeed
** Notes:
*** Automatic deploy since only one code maintainer thus can still control when staging is available.  Once commits starting interfering with demo capabilities, consider separate manual-approval staging environment.

* Pre-Production - on branch name 'prod', deploy code and perform tests **after** migrating prod data downstream
** Data: copy of production data (to mimic results of production deployment better)
** Lifetime: temporary container (i.e. just to test the results of a production deploy)
** Notes:
*** Use 'prod' branch name in git. This is so that every commit does not interfere with production performance (since requires downstream production data migration)

* Production - on manual approval and successful Pre-Production tests, deploy code without tests
** Data: production data
** Lifetime: permanent
** Requires Pre-Production environment tests to succeed
** Notes:
*** No testing since already considered tested on Pre-Production.  Not redundantly testing to avoid performance issues in production.
*** At this stage, willing to accept potential problems with **new** data since pre-production data migration.  Quick manual approval reduces risk.  If becomes issue, workflow will need to change and production may have longer downtime.