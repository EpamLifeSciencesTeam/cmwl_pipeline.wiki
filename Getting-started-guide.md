WHAT TO DO

Preparing infrastructure

1) Download or clone project
2) Download and install Docker
3) Prepare IDE(Idea)
4) Prepare Git
5) Prepare Docker

PREPARE ITELLIJ IDEA FOR SCALA

1) Install Scala plug-in

settings -> plugins →  enter "scala"

PREPARE SCALA FORMATTER
settings -> editor -> codestyle -> scala ->

1) Scheme -> Project
2) Formatter -> Scalafmt
3) Reformat on file save - switch On
4) Check your format-config file must be .scalafmt.conf  instead of Default (root project directory)



To USE Scala formatter in Idea use:
Ctrl + Alt + O - optimize imports
Ctrl + Alt + L - format code

Enable GitHook(See KB)

TIPS & TRICKS PREPARING SBT PREFERENCES IN IDEA TO USE SBT SHELL
Prepare IntelliJ SBT configuration:
Settings -> Build, Execution, Deployment -> Build Tools -> Sbt
1) Switch radio-button to Custom, and choose your SBT-installation path(sbt-launch.jar)
2) Download -> check On Library Sources, sbt sources
3) Use SBT-shell -> for imports, for builds



GIT. OUR WORK STYLE AND WORKFLOW
Rules on the project(for students only)
1) We only use rebase, Do not use merge, ever
2) We use forks, so we push into our forks, not to the origin
3) Before we push, we squash commits using rebase(rebase -i HEAD~)
4) Try not to squash commits that aren't yours, to do that carefully count commits on your branch, it is better to squash not all commits but to avoid conflicts
5) It is not good practice to force-push your commits(cause this way we lose informative history), so try to check everything and do everything before you push
6) Name your requests like: "EPMLSTRCMW-142: Get project versions from GitLab" - where 142 -is task number in JIRA,
and "Get project versions from GitLab" - is branch description
7) Name your branches like: "EPMLSTRCMW-46-setup-project" - using the same rules as in point above 
8) When you are ready to be reviewed you should notify(link in clack)your colleagues

PREPARE DOCKER
>>TO TUNE IDEA TO WORK WITH DB in DOCKER
run->edit configurations->environment variables-> add variables:
EXAMPLE(you should change variables values as you wish):
CMWL_DB_SERVER_NAME=localhost;CMWL_DB_PORT_NUMBER=5432;CMWL_DB_NAME=postgres;CMWL_DB_USER=postgres;CMWL_DB_PASSWORD=docker;

CMWL_MONGO_USER=mongoUser;CMWL_MONGO_PASSWORD=password;CMWL_MONGO_HOST=localhost;CMWL_MONGO_PORT=27017;CMWL_MONGO_AUTH=admin;CMWL_MONGO_DB=mongo;CMWL_MONGO_COLLECTION=configurations;

>THE SAME FOR TESTS WILL BE DONE:
CMWL_TEST_DB_SERVER_NAME=localhost;CMWL_TEST_DB_PORT_NUMBER=5432;CMWL_TEST_DB_NAME=postgres;CMWL_TEST_DB_USER=postgres;CMWL_TEST_DB_PASSWORD=docker;

CMWL_TEST_MONGO_USER=mongoUser;CMWL_TEST_MONGO_PASSWORD=password;CMWL_TEST_MONGO_HOST=localhost;CMWL_TEST_MONGO_PORT=27017;CMWL_TEST_MONGO_AUTH=admin;CMWL_TEST_MONGO_DB=mongo;CMWL_TEST_MONGO_COLLECTION=configurations

>>IN UNIX SYSTEMS OR WINDOWS AFTER INSTALLING DOCKER
>>BEFORE EVERY PROJECT RUN YOU SHOULD RUN:
docker run --rm --name pg-docker -e POSTGRES_PASSWORD=docker -d -p 5432:5432 -v $HOME/docker/volumes/postgres:/var/lib/postgresql/data postgres

docker run --rm --name mongo-docker -d -p 27017:27017 mongo mongod - auth

instead of previous line you can try:
docker run --rm --name mongo-docker -d -p 27017:27017 mongo


>>FOR MONGO YOU SHOULD FIRST RUN:

sudo docker exec -i -t mongo-docker bash

mongo

use admin

db.createUser({user:"mongoUser",pwd:"password",roles:[{role:"root",db:"admin"}]})

RESUME
1) create a fork and work with it
2) name of commits are checked by githook(see readme)
3) as you can see in our Travis configurations, Travis build, in addition to test and it:test, includes a task to check undeclared dependencies,
so pay attention to dependencies you create, and be sure, that they are declared in build.sbt in order to pass undeclaredCompileDependenciesTest task
4) be sure your task has passed Travis check before you ask to review it(name requests and branches using style-guides)