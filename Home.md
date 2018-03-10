# Welcome to the concourse wiki!
* \#concourse <br />
* Slack: \#team-concourse
* Web URL: http://34.244.87.64:8080

## Groupmember:
Look out for \#teamconcourse

## AWS Infrastructure:
34.244.87.64<br />
username: ec2-user

## Artifactory
https://hohcicd.jfrog.io/hohcicd/webapp/

## What happened so far
* until 13:20: initial AWS setup / gathering information about concourse itself<br />
* after that:setup of concourse following this tutorial: https://concourse-ci.org/binaries.html<br />
* 14:00: Concourse up & running<br />
* 14:30: Installation of fly (Concourse CLI) && Login with `fly -t concourse login --team-name main --concourse-url http://34.244.87.64:8080`<br />
* until 15:30: first helloworld tasks & piplines: https://concoursetutorial.com/<br />
* after 16:30: hacking - trying out different things (Git, Artifactory & Slack integration)<br />

## Lessons Learned
* Screw Postgressql - really makes the setup hard (Concourse-Up as alternative)<br />
* Have patience - You will need some time to get used to it<br />
* You need worker to execute tasks (not part of the tutorial)<br />
* YAML error messages are not useful<br />
* There is not alot of debug information, but still nice UI<br />
* Wrong Indents inside the yaml file are the major causes for errors (99%)

## More Links
* https://github.com/cloudfoundry-community/slack-notification-resource
* https://github.com/pivotalservices/artifactory-resource

