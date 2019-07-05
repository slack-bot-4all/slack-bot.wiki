To better understand how a bot works inside the slack, learn more here [Slack-bot](https://api.slack.com/bot-users) .

Two of the features that the BOT comes from are the ***@rancher_bot restart-container*** and ***@rancher_bot logs-container***. When calling the bot by passing any of the features, the return will look something like this:

![restart_container](images/restart-container.png)

The bot will return you a list of containers running in your enviromment, which will be defined in the file **.env**. 
The application is dockerized in order to speed up the execution and facilitate its scalability, if need be.

Given the bot's operation in the slack, we raised an API to make your URI available to the slack, which is where the interpretations of the ***Actions*** registered to the bot will happen.
