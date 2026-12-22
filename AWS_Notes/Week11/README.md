# Week 11 — LINE Bot, Lambda and Elastic Beanstalk

**Class date:** 2026-11-17 (Tuesday)

[Previous week](../Week10/README.md) | [Course index](../README.md) | [Next week](../Week12/README.md)

## LINE Messaging API
A LINE bot receives events through a webhook. LINE sends an HTTPS POST request to the application when a user sends a message. The handler validates the signature, reads the event and returns or sends a reply using the Messaging API.

### Local Flask webhook
1. Create a Messaging API channel via LINE Developers and obtain the channel secret and access token.
2. Create a Python project and install Flask, the LINE SDK and dotenv.
3. Store credentials as environment variables; do not commit the .env file.
4. Build a webhook route and expose it temporarily using ngrok.
5. Set the HTTPS webhook URL in LINE and test with a text message.

```bash
uv init test-linebot --python 3.12
cd test-linebot
uv add flask line-bot-sdk python-dotenv
```

```python
import os
from flask import Flask, request, abort
from dotenv import load_dotenv
from linebot.v3 import WebhookHandler
from linebot.v3.exceptions import InvalidSignatureError
from linebot.v3.webhooks import MessageEvent, TextMessageContent
from linebot.v3.messaging import (
    Configuration, ApiClient, MessagingApi, ReplyMessageRequest, TextMessage
)

load_dotenv()
app = Flask(__name__)
handler = WebhookHandler(os.environ['LINE_CHANNEL_SECRET'])
config = Configuration(access_token=os.environ['LINE_CHANNEL_ACCESS_TOKEN'])

@app.post('/callback')
def callback():
    try:
        handler.handle(request.get_data(as_text=True),
                       request.headers.get('X-Line-Signature', ''))
    except InvalidSignatureError:
        abort(400)
    return 'OK'

@handler.add(MessageEvent, message=TextMessageContent)
def reply(event):
    with ApiClient(config) as client:
        MessagingApi(client).reply_message(ReplyMessageRequest(
            reply_token=event.reply_token,
            messages=[TextMessage(text='You said: ' + event.message.text)]
        ))

if __name__ == '__main__':
    app.run(port=5000)
```

Run `uv run python app.py` and `ngrok http 5000`. Use the assigned HTTPS URL followed by `/callback`. The class also discussed sending messages to Gemini API to generate an AI reply rather than simply echoing the text.

## AWS Lambda
Lambda runs a function in response to events. For a LINE webhook, an HTTPS endpoint such as API Gateway can invoke a Lambda function; the handler parses the request, validates the LINE signature and calls the Messaging API. The LINE SDK must be packaged in the deployment or a compatible Lambda layer. The teacher demonstrated testing an SDK layer and a webhook handler. Use environment variables or a secret store rather than embedding tokens.

## Elastic Beanstalk
Elastic Beanstalk is a managed application deployment service. It can provision infrastructure, load balancing, health monitoring and scaling according to the environment type. Compared with creating EC2 resources manually, developers can focus more on code deployment.

## Related final-exam practice
The later Linux final used port 8080 instead of the class example's 5000. The pictures below show the local Flask server and ngrok forwarding to the same port.

![LINE bot Flask server](../assets/final-line-flask.png)
![ngrok HTTPS forwarding](../assets/final-line-tunnel.png)

Reference: [LINE Developers](https://developers.line.biz/en/).
