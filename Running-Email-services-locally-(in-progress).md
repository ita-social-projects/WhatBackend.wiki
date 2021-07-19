# Running Email services locally
Required steps:
1. [Install software](#Install-software)
1. [Add .env files](#Add-.env-files)
1. [Start project](#Start-project)
---
## Install software
Our messaging services run on RabbitMQ message broker and thus following software is required to be installed:
* [RabbitMQ](https://www.rabbitmq.com/download.html)
RabbitMQ in its turn requires Erlang OTP to function
* [Erlang](https://www.erlang.org/downloads)

## Add .env files
This projects use [DotNetEnv](https://github.com/tonerdo/dotnet-env) library and reads environment variables from *.env* files.

In order to run them you need to create and place *.env* files with the following contents into corresponding folders.


1. Email Render Project:
 Location: `<RepositoryRootFolder>\WhatBackend.EmailRenderService\WhatBackend.EmailRenderService\`
 Contents:
```

# do not commit this file to VCS

# Naming rule: if the path to the secret is root/preRoot/secret, then you must write your secret value as root__preRoot__secret (2 underscores)

# dev remote rabitmq connection string

ConnectionStrings__RabbitMQ=host=kangaroo.rmq.cloudamqp.com;virtualHost=cfhrvrrt;username=cfhrvrrt;password=yYvcHUcFxTsHGm51j4GtpA3mFguNv065;prefetchcount=1
```

2. Email Sending Project: 
Location: `<RepositoryRootFolder>\WhatBackend.EmailSendingService\WhatBackend.EmailSendingService\`
 Contents:
```
# do not commit this file to VCS

# Naming rule: if the path to the secret is root/preRoot/secret, then you must write your secret value as root__preRoot__secret (2 underscores)

# dev local mySql connection string

ConnectionStrings__RabbitMQ=host=kangaroo.rmq.cloudamqp.com;virtualHost=cfhrvrrt;username=cfhrvrrt;password=yYvcHUcFxTsHGm51j4GtpA3mFguNv065

# dev local token

AuthOptions__KEY=mysupersecret_secretkey!123

SendersSettings__email=WHATNotification@gmail.com

SendersSettings__password=Password_21
```
You may replace SendersSettings__email and SendersSettings__password with a valid credentials of your email account with lowered security settings(SMTP requires this to be able to log in).

**NOTE:** *.env* files contain no filename, only extension.

## Start project
Make sure your local API and MySQL instances is up and running.

In this step run both 'EmailRenderService` and 'EnailSendingService'. 

Currently notification process is used only to notify user of account when:
1.New account is registred.
1.Account's role have been assigned.
1.Account's password is reset.
Try to use any of those commands using Swagger or Postman to ensure services are working correctly.