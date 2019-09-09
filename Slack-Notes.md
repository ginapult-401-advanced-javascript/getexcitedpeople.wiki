### [Slack Spike](https://github.com/austinhedeen-401-advanced-javascript/slack-spike)

## Slack API Links

[An introduction to Slack apps](https://api.slack.com/start/overview)

[Planning your Slack app](https://api.slack.com/start/planning)

[Designing a great app experience](https://api.slack.com/start/designing)

[Building a Slack app](https://api.slack.com/start/building)

### Creating a Slack application
1. [Create a development workspace](https://slack.com/create)
2. [Create a Slack app](https://api.slack.com/apps/new)
3. [Configure the app](https://api.slack.com/apps)

### [Sending a message with the app](https://api.slack.com/messaging/sending)
1. Request the necessary permissions
    - App Dashboard -> OAuth & Permissions -> Scopes
    - Add permissions: `channels:read`, `chat:write:bot`
2. [Find a conversation](https://api.slack.com/messaging/retrieving#finding_conversation)
    - Make an API call to the `conversations.list` method:
      ```
      GET https://slack.com/api/conversations.list?token=YOUR_TOKEN_HERE
      Content-type: application/json
      ```
    - The response JSON will contain a `channels` array
    - Find a channel by `name` and note its `id` 
3. Publish a message
    - Make an API call to the `chat.postMessage` method:
      ```
      POST https://slack.com/api/chat.postMessage
      Content-type: application/json
      Authorization: Bearer YOUR_TOKEN_HERE
      {
        "channel": "YOUR_CHANNEL_ID",
        "text": "Hello, world"
      }
      ```
### Slack commands
Basic pattern is:

* A user in Slack types in the message box with the command, and submits it.
* A data payload is sent via an HTTP POST request to the URL configured for that command in your app.
* The app responds in some way.