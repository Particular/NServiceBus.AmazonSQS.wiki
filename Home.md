# Technical Decisions
Below is a list of significant technical decisions made in the development of this project.

## Message Headers
At first blush it may seem obvious to put the message headers in the SQS "message attributes". However, each SQS message can only contain 10 attributes. It seems entirely likely that there are lots of systems out there that use more than 10 headers on certain messages, so this approach isn't suitable.

Instead, headers are placed inside the message body.

## AWS Credentials
Use of the EnvironmentAWSCredentials class should be avoided altogether whilst this project is hosted in a public repo. The EnvironmentAWSCredentials class requires that AWS keys be placed in the app.config file, which is checked in to the repo. Naturally there is a risk that the keys will be pushed to the public repo and therefore compromised.