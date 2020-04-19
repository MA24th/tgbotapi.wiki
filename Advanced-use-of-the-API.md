### Asynchronous delivery of messages
There exists an implementation of TBot which executes all `send_xyz` and the `get_me` functions asynchronously. This can speed up your bot __significantly__, but it has unwanted side effects if used without caution.
To enable this behavior, create an instance of AsyncTBot instead of TBot.
```python
tb = tgbotapi.AsyncTBot("TOKEN")
```
Now, every function that calls the Telegram API is executed in a separate thread. The functions are modified to return an AsyncTask instance (defined in utilities.py). Using AsyncTBot allows you to do the following:
```python
import tgbotapi

tb = tgbotapi.AsyncTBot("TOKEN")
task = tb.get_me() # Execute an API call
# Do some other operations...
a = 0
for a in range(100):
	a += 10

result = task.wait() # Get the result of the execution
```
*Note: if you execute send_xyz functions after each other without calling wait(), the order in which messages are delivered might be wrong.*

### Sending large text messages
Sometimes you must send messages that exceed 5000 characters. The Telegram API can not handle that many characters in one request, so we need to split the message in multiples. Here is how to do that using the API:
```python
from tgbotapi import util
large_text = open("large_text.txt", "rb").read()

# Split the text every 3000 characters.
# split_string returns a list with the split text.
splitted_text = util.split_string(large_text, 3000)
for text in splitted_text:
	tb.send_message(chat_id, text)
```
### Controlling the amount of Threads used by TBot
The TBot constructor takes the following optional arguments:

 - threaded: True/False (default True). A flag to indicate whether
   TBot should execute message handlers on its polling Thread.

### The listener mechanism
As an alternative to the message handlers, one can also register a function as a listener to TBot. Example:
```python
def handle_messages(messages):
	for message in messages:
		# Do something with the message
		bot.reply_to(message, 'Hi')

bot.set_update_listener(handle_messages)
bot.polling()
```

### Using webhooks
When using webhooks telegram sends one Update per call, for processing it you should call process_new_messages([update.message]) when you receive it.

There are some examples using webhooks in the *examples/webhook_examples* directory.

### Logging

You can use the tgbotapi module logger to log debug info about TBot. Use `tgbotapi.logger` to get the logger of the TBot module.
It is possible to add custom logging Handlers to the logger. Refer to the [Python logging module page](https://docs.python.org/2/library/logging.html) for more info.

```python
import logging
import tgbotapi as tbot

logger = tbot.logger
tbot.logger.setLevel(logging.DEBUG) # Outputs debug messages to console.
```

### Proxy

You can use a proxy for request. `apihelper.proxy` an object will use by call `requests` proxies argument.

```python
from tgbotapi import apihendler

apihendler.proxy = {'http':'http://10.10.1.10:3128'}
```

If you want to use socket5 proxy you need to install dependency `pip install requests[socks]` and make sure, that you have the latest version of `gunicorn`, `PySocks`, `tgbotapi`, `requests` and `urllib3`.

```python
apihendler.proxy = {'https':'socks5://userproxy:password@proxy_address:port'}
```


### How can I distinguish a User and a GroupChat in message.chat?
Telegram Bot API supports new type Chat for message.chat.

- Check the ```type``` attribute in ```Chat``` object:

```python
if message.chat.type == "private":
	# private chat message

if message.chat.type == "group":
	# group chat message

if message.chat.type == "supergroup":
	# supergroup chat message

if message.chat.type == "channel":
	# channel message
```

