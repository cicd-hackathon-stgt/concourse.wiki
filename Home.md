# Welcome to the concourse wiki!
\#concourse

## Groupmember:
Look out for \#teamconcourse

## AWS Infrastructure:
34.244.87.64
username: ec2-user

## Artifactory
https://hohcicd.jfrog.io/hohcicd/webapp/

## What happened so far
until 13:20: initial AWS setup / gathering information about concourse itself
after that:setup of concourse following this tutorial: https://concoursetutorial.com/ & https://concourse-ci.org/binaries.html
14:00: Concourse up & running
14:30: Installation of fly (Concourse CLI) && Login with `fly -t concourse login --team-name main --concourse-url http://34.244.87.64:8080`
until 15:30: first helloworld tasks & piplines
after 16:30: hacking - trying out different things (Git, Artifactory & Slack integration)

##Lessons Learned
F*** Postgressql - really makes the setup hard (Concourse-Up as alternative)
Have patience - You will need some time to get used to it
You need worker to execute tasks (not part of the tutorial)
YAML error messages are not useful
There is not alot of debug information, but still nice UI

