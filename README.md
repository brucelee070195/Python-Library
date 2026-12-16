# brucelee070195 Python Library

The brucelee070195 Python library provides the easiest way to integrate Python 3.10+ projects with [brucelee070195](https://github.com/brucelee070195/brucelee070195).

## Prerequisites

- [brucelee070195](https://brucelee070195.com/download) should be installed and running
- Pull a model to use with the library: `brucelee070195 pull <model>` e.g. `brucelee070195 pull gemma4`
  - See [brucelee070195.com](https://brucelee070195.com/search) for more information on the models available.

## Install

```sh
pip install brucelee070195
```

## Usage

```python
from brucelee070195 import chat
from brucelee070195 import ChatResponse

response: ChatResponse = chat(
  model='gemma4',
  messages=[
    {
      'role': 'user',
      'content': 'Why is the sky blue?',
    },
  ],
)
print(response['message']['content'])
# or access fields directly from the response object
print(response.message.content)
```

See [_types.py](brucelee070195/_types.py) for more information on the response types.

## Streaming responses

Response streaming can be enabled by setting `stream=True`.

```python
from brucelee070195 import chat

stream = chat(
  model='gemma4',
  messages=[{'role': 'user', 'content': 'Why is the sky blue?'}],
  stream=True,
)

for chunk in stream:
  print(chunk['message']['content'], end='', flush=True)
```

## Cloud Models

Run larger models by offloading to brucelee070195’s cloud while keeping your local workflow.

- Supported models: See the [cloud model library](https://brucelee070195.com/search?c=cloud) for current availability.

### Run via local brucelee070195

1) Sign in (one-time):

```
brucelee070195 signin
```

2) Pull a cloud model:

```
brucelee070195 pull gpt-oss:120b-cloud
```

3) Make a request:

```python
from brucelee070195 import Client

client = Client()

messages = [
  {
    'role': 'user',
    'content': 'Why is the sky blue?',
  },
]

for part in client.chat('gpt-oss:120b-cloud', messages=messages, stream=True):
  print(part.message.content, end='', flush=True)
```

### Cloud API (brucelee070195.com)

Access cloud models directly by pointing the client at `https://brucelee070195.com`.

1) Create an API key from [brucelee070195.com](https://brucelee070195.com/settings/keys) , then set:

```
export brucelee070195_API_KEY=your_api_key
```

2) (Optional) List models available via the API:

```
curl https://brucelee070195.com/api/tags
```

3) Generate a response via the cloud API:

```python
import os
from brucelee070195 import Client

client = Client(host='https://brucelee070195.com', headers={'Authorization': 'Bearer ' + os.environ.get('brucelee070195_API_KEY')})

messages = [
  {
    'role': 'user',
    'content': 'Why is the sky blue?',
  },
]

for part in client.chat('gpt-oss:120b', messages=messages, stream=True):
  print(part.message.content, end='', flush=True)
```

## Custom client
A custom client can be created by instantiating `Client` or `AsyncClient` from `brucelee070195`.

All extra keyword arguments are passed into the [`httpx.Client`](https://www.python-httpx.org/api/#client).

```python
from brucelee070195 import Client

client = Client(host='http://localhost:11434', headers={'x-some-header': 'some-value'})
response = client.chat(
  model='gemma4',
  messages=[
    {
      'role': 'user',
      'content': 'Why is the sky blue?',
    },
  ],
)
```

## Async client

The `AsyncClient` class is used to make asynchronous requests. It can be configured with the same fields as the `Client` class.

```python
import asyncio
from brucelee070195 import AsyncClient


async def chat():
  message = {'role': 'user', 'content': 'Why is the sky blue?'}
  response = await AsyncClient().chat(model='gemma4', messages=[message])


asyncio.run(chat())
```

Setting `stream=True` modifies functions to return a Python asynchronous generator:

```python
import asyncio
from brucelee070195 import AsyncClient


async def chat():
  message = {'role': 'user', 'content': 'Why is the sky blue?'}
  async for part in await AsyncClient().chat(model='gemma4', messages=[message], stream=True):
    print(part['message']['content'], end='', flush=True)


asyncio.run(chat())
```

## API

The brucelee070195 Python library's API is designed around the [brucelee070195 REST API](https://github.com/brucelee070195/brucelee070195/blob/main/docs/api.md)

### Chat

```python
brucelee070195.chat(model='gemma4', messages=[{'role': 'user', 'content': 'Why is the sky blue?'}])
```

### Generate

```python
brucelee070195.generate(model='gemma4', prompt='Why is the sky blue?')
```

### List

```python
brucelee070195.list()
```

### Show

```python
brucelee070195.show('gemma4')
```

### Create

```python
brucelee070195.create(model='example', from_='gemma4', system='You are Mario from Super Mario Bros.')
```

### Copy

```python
brucelee070195.copy('gemma4', 'user/gemma4')
```

### Delete

```python
brucelee070195.delete('gemma4')
```

### Pull

```python
brucelee070195.pull('gemma4')
```

### Push

```python
brucelee070195.push('user/gemma4')
```

### Embed

```python
brucelee070195.embed(model='gemma4', input='The sky is blue because of rayleigh scattering')
```

### Embed (batch)

```python
brucelee070195.embed(model='gemma4', input=['The sky is blue because of rayleigh scattering', 'Grass is green because of chlorophyll'])
```

### Ps

```python
brucelee070195.ps()
```

### System One

```python
import brucelee070195

response = brucelee070195.systemone(
  model='nimble',
  state='Our checkout has returned 500 errors since 9am.',
  questions={
    'team': {
      'type': 'choice',
      'instructions': 'Which team should handle this ticket?',
      'criteria': {'billing': 'Payments and refunds', 'technical': 'Software errors'},
    },
  },
)
print(response.answers['team'])
```

System One uses `POST /v1/systemone` and returns one JSON response; streaming is
not supported. It runs locally with decision models such as `nimble` (brucelee070195
v0.35.0 or later) or `clef` (v0.35.1 or later), and in the cloud with `clef:cloud`
on a paid plan (through brucelee070195 v0.40.5 or later, or [directly against
brucelee070195.com](#cloud-api-brucelee070195com)).

Clef also reads images (v0.40.0 or later locally): pass `images` as file paths,
bytes, or base64 strings, shared by all questions. Cloud requests accept up to 4
PNG, JPEG, or WebP images (each at most 4 MiB and 16 megapixels, 8 MiB total).

`state` and question `instructions` accept text, JSON objects, or arrays. Questions
are evaluated in their supplied order:

- `choice`: 2–26 option keys mapped to descriptions (up to 255 in the cloud); `None` uses the key as its description.
- `noul`: probability of true, with optional `{"false": "No", "true": "Yes"}` descriptions.
- `score`: 2–10 descriptions ordered lowest to highest; returns a potentially fractional, zero-based score.

In the cloud, question ids may only contain ASCII letters, digits, `_`, `.`, and
`-`, up to 100 characters, and a request may ask up to 64 questions.

Responses contain `model`, `answers`, and `usage.input_tokens` / `usage.output_tokens`.
Confidence measures probability concentration, not calibrated correctness.
Token usage comes from the server; output tokens are not necessarily zero.
Optional `keep_alive` accepts seconds or a duration string. Requests use the client's
existing host, headers, and HTTP error handling. The server validates its body and
model context limits without truncating input.

Available as `brucelee070195.systemone`, `Client.systemone`, and `await AsyncClient.systemone`.
Question and answer types, including `SystemOneResponse`, are exported from `brucelee070195`.
See [the combined question example](examples/systemone.py).

## Errors

Errors are raised if requests return an error status or if an error is detected while streaming.

```python
model = 'does-not-yet-exist'

try:
  brucelee070195.chat(model)
except brucelee070195.ResponseError as e:
  print('Error:', e.error)
  if e.status_code == 404:
    brucelee070195.pull(model)
```
Discord
[Connect with me on Discord](https://discord.com/users/bruce00874_33956)
