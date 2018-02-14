This repository contains code for the Python version of the [Microsoft Bot Builder SDK](https://github.com/Microsoft/botbuilder-dotnet).
The 4.x version of the SDK is being actively developed and should therefore be used for **EXPERIMENTATION PURPOSES ONLY**.
Production bots should continue to be developed using the [v3 SDK](https://github.com/Microsoft/BotBuilder/tree/master/CSharp). In addition to Python, Bot Builder supports creating bots in other popular programming languages like [JavaScript](https://github.com/Microsoft/botbuilder-js), [.NET](https://github.com/Microsoft/botbuilder-dotnet), and [Java](https://github.com/Microsoft/botbuilder-java).

## Getting Started

The v4 SDK consists of a series of [libraries](https://github.com/Microsoft/botbuilder-python/tree/master/libraries). To build them locally, see [Building the SDK](building-the-SDK).

- Install [Flask](http://flask.pocoo.org/)
- Install the [Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator)


### Create EchoBot
In the main.py file, import the following modules:

```python
import json
from flask import Flask, request, Response
from microsoft.botbuilder.schema import *
from microsoft.botframework.connector import ConnectorClient
from microsoft.botframework.connector.auth import MicrosoftTokenAuthentication

```
Next, add the following code to create the bot using the ConnectorClient:

```python
APP_ID = ''
APP_PW = ''

app = Flask(__name__)
app.connector = None
app.credentials = MicrosoftTokenAuthentication(APP_ID, APP_PW)


@app.route("/api/messages", methods=['Post'])
def messages():
    activity = json.loads(request.data)
    if app.connector is None:
        app.connector = ConnectorClient(app.credentials, base_url=activity['serviceUrl'])
    
    # If the activity type is a message, echo back what the user typed
    if activity['type'] == 'message':
        response_activity = Activity(
            type=ActivityTypes.message,
            channel_id=activity['channelId'],
            recipient=ChannelAccount(id=activity['from']['id'], name=activity['from']['name']),
            from_property=ChannelAccount(id=activity['recipient']['id'], name=activity['recipient']['name']),
            text='You said "%s"' % activity['text']
            )
        app.connector.conversations.send_to_conversation(activity['conversation']['id'], response_activity)
        return Response("{}", status=200, mimetype='application/json')
   # If the activity type is conversationUpdate, send a ConversationUpdate message
    elif activity['type'] == 'conversationUpdate':
        response_activity = Activity(
            type=ActivityTypes.message,
            channel_id=activity['channelId'],
            recipient=ChannelAccount(id=activity['from']['id'], name=activity['from']['name']),
            from_property=ChannelAccount(id=activity['recipient']['id'], name=activity['recipient']['name']),
            text='Conversation Update!'
            )
        app.connector.conversations.send_to_conversation(activity['conversation']['id'], response_activity)
        return Response("{}", status=202, mimetype='application/json')
    else:
        return Response("{}", status=202, mimetype='application/json')

```
Save main.py. To run the sample on Windows, enter the following into your command line:
```
set FLASK_APP=main.py
flask run
```
Note the localhost port number. You will need this information to interact with your bot.

To interact with your bot:
- Start the emulator, connect to your bot by using the localhost port number from the previous step. 
- Type "hello" in the emulator, and the bot will echo back "You said "hello"" to your message.
