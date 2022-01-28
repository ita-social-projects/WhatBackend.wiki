# Setting up ngrok
1. Switch to the branch with Telegram bot (currently, it's [#566-TG-bot](https://github.com/ita-social-projects/WhatBackend/tree/%23566-TG-bot))
2. Sign up and download [ngrok](https://ngrok.com/)
3. Execute ngrok.exe
4. Copy your personal authtoken from the second paragraph of this guide: [Connect your account](https://dashboard.ngrok.com/get-started/setup)
5. Run the command `ngrok authtoken your_personal_authtoken` in ngrok console window
# Telegram bot start
1. Run the command `ngrok http https://localhost:44348 -host-header="localhost:44348" -region=eu` in ngrok console window
2. Place .env file in Telegram bot folder, where specify these variables:
```
ConnectionStrings__DefaultConnection
ConnectionStrings__RabbitMQ
ConnectionStrings__AzureBlobsAccessKey
BotSettings__Url
BotSettings__Key
BotSettings__Name
```
3. Copy domain name of forwarding node (_domain_name_.ngrok.io) and use this value for BotSettings__Url variable
4. Run the TelegramBotApi