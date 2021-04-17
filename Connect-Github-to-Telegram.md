# Connect Github to Telegram using TelegramBridge service
## Steps

First of all I created a new channel for our team in Telegram.
I used this [TelegramBridge](https://github.com/GokulDas027/TelegramBridge) service in order to connect our Github to Telegram. In its github repo description, has been said that first of all we must create a BOT in Telegram. I created a bot and got its ID from Telegram API getupdates. (when you create a bot in Telegram, it gives a token that you must use in next steps).

You must replace your BOT_TOKEN with `<YourBOTToken>` in the below line to get id of your channel (or group or private chat):

`https://api.telegram.org/bot<YourBOTToken>/getUpdates`

Then from Settings/Secrets in our github repository, I created two keys are called:

**chat: <chat_id>**

**token: <bot_token>**

Then I went to "Actions" section in our github repositoryer and created a new workflow and pasted lines of [this file]

(https://github.com/GokulDas027/TelegramBridge/blob/master/main.yaml) into `yml` file.

Notice that you must add your telegram bot to your channel (or group) and promote him to admin.

