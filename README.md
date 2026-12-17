<h1 align="center">First Hour</h1>

<p align="center"><strong>Field notes from the first hour with a new AI developer tool.</strong></p>

<p align="center">
  <a href="./01-python-mcp-sdk/README.md">Read the first investigation</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="https://github.com/pchung39/first-hour-ai/issues/new">Suggest a test</a>
</p>

---

I’m Paul Chung. When I try a new AI tool, the most interesting part usually comes right after the demo works. That’s when I have to explain what just happened.

Each note starts with a task, follows one question I got stuck on, and ends with a check you can run yourself.

## 01 · Python MCP SDK

### [Claude gave me a forecast. Did it actually call my MCP server?](./01-python-mcp-sdk/README.md)

I connected a Python weather server to Claude Desktop. Then I asked for the forecast two ways. Both times, I got the weather. Only one request left a trace in my Python function.

[![In my test, both prompts returned forecasts. I observed a local tool call only when I explicitly asked for my weather server.](./01-python-mcp-sdk/images/mcp_comparison.png)](./01-python-mcp-sdk/README.md)

**The useful part is where you put the log line.** I put mine at the start of `get_forecast`, before the first network request. That let me answer “Did my function run?” even if the weather service was down.

[See the Python snippet and follow the log on macOS →](./01-python-mcp-sdk/README.md#how-i-checked)

## How it works

| Stage | What I do |
| --- | --- |
| **Before the hour** | Pick one task and decide what would count as success. |
| **During the hour** | Follow the official guide. Keep track of what made sense, where I hesitated and what I could actually verify. |
| **After the hour** | Revisit the most useful question, try a small experiment and share enough detail for you to repeat it. |

The time limit applies to the first attempt. I take as long as I need to check the explanation afterward.

## What should I try next?

I’m taking the same weather server into the **Claude Agent SDK** and **OpenAI Agents SDK**. If a forecast never comes back, where can I see whether the agent selected the tool, the tool failed, or the answer got lost along the way?

[Send me a quickstart that left you guessing.](https://github.com/pchung39/first-hour-ai/issues/new) Include the guide, what you tried and the moment you stopped being sure it was working.

---

Written by [Paul Chung](https://github.com/pchung39)
