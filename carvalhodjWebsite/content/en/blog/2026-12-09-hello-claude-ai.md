---
title: "Hello Claude AI"
description: "An introduction to AI development with Python and Claude"
tags: [ai, claude, python]
draft: false
---

Starting my studies on Artificial Intelligence (AI to its friends), I wanted to begin at the beginning, but from a programmer's angle. Using the chat helps a lot with one-off questions, but I wanted to dig deeper into what AI can do, such as using agents, building skills and so on.

In this first post, I'll cover the basics of getting a response from an AI API, in this case the one provided by Anthropic: Claude.

## First things first

Let's make sure every tool needed to run the code is installed.

### Python and libraries

I'll be using [uv](https://docs.astral.sh/uv/) to make the process easier, since it creates the virtual environment and installs the dependencies and the right Python version (these commands work on Linux and macOS). Create a directory to hold the code (in this example I'm using the `estudos-ia` directory).

```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
cd ~/estudos-ia
uv init --python 3.12
uv add anthropic claude-agent-sdk "mcp[cli]" chromadb rank-bm25 pypdf pydantic python-dotenv pytest
```

### Anthropic API key

We need an API key to make requests to the Anthropic API. Go to the [platform](https://platform.claude.com) and open `Keys -> API Keys`. Create the key and set whatever expiration you like. Save the key and put it in a file called `.env` at the root of the directory created for the code (the same one used to run `uv`). Keep in mind that you need API credits to use it.

> [!WARNING]
> Never commit your `.env`!

```{file=".env"}
ANTHROPIC_API_KEY=sk-ant-...
```

## Moving on

The following code serves two purposes, including the main one of this post. First, it tests whether Python, the libraries and the API key were installed and stored properly. Second, it is the `Hello World!` of our saga.

Don't worry, I'll go through it line by line explaining what each one does.

```python{linenos=table,file="hello.py"}
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic() 

resp = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=200,
    messages=[{"role": "user", "content": "Explain what an ISR is in one sentence."}],
)

print(resp.content[0].text)
print(resp.usage)
```

For this simple code we're using the `dotenv` library and the `anthropic` library. The first one reads the `.env` file at the root, making its contents available to the rest of the code without leaving anything hardcoded. The second one authenticates with the Anthropic API and gives us back the client.

On line `7`, we make the request to the AI API. In it, we set the model we want to use (in this case, `claude-sonnet-5-5`). It's important to choose the model carefully so you don't spend tokens unnecessarily.

> [!INFO] But what are **Tokens**?
> **Tokens** are nothing more than pieces of words. An LLM (Large Language Model) takes text as input and, from it, infers the next token in a loop, until it decides to stop.
>
> Other important things to keep in mind:
> - **Context window**: the limit of tokens the LLM processes in a request, which includes the system prompt, tool definitions, history and the response to be generated. Past the limit, the request is rejected. Applications like Claude Code try to manage this, for example by compacting or discarding data.
> - **Stateless**: the API keeps nothing between calls. Context is kept only because it is sent again with every request, which makes token usage grow over time.
> - **Non-determinism**: the model samples from the most likely tokens, so answers can differ for the same question. That's why it's best to validate the generated answers.

Back to the example code: `max_tokens` sets the maximum number of tokens in the response. If the response goes past that value, it gets cut off. `messages` is the message history, and each element in it is a structure containing `role` and `content`.

The `role` can be `user` or `assistant`, always starting with `user`. The first represents the user, and the second the AI. To keep feeding your message history, the responses given by the AI must be stored with the `assistant` role. The `content` is the prompt or the response.

Finally, on lines `13` and `14` we print the response and the token usage of the request. There are other things we can check in the response, such as the stop reason, which also helps debug possible problems.

If you can run the code and get the response and the usage, everything was set up correctly.

## Final thoughts

AI has brought a whole world of things to explore, so it's worth starting from the beginning to have a more solid foundation later on. Being able to use AI to help with your systems means more efficiency. I'll keep studying and updating the saga here.

Bye!
