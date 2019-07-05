Our BOT is adapted to receive a "reminder" messages, that way, the BOT processes the message and take the command. A simple usage of [Slack Reminder](https://get.slack.help/hc/en-us/articles/208423427-Definir-um-lembrete) is:
```
/remind channel-to-send-a-message "My Command" time
```
A simple example of usage is:
```
/remind #general "@jeremias update-canary 1s30 90 10" at 11:00pm
```