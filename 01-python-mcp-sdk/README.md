# Claude gave me a forecast. Did it actually call my MCP server?

*First Hour · 01 · Python MCP SDK*  
By Paul Chung

I built a weather server in Python, connected it to Claude Desktop and asked for a forecast. A weather widget popped up with the answer.

I was ready to call it a success. Then I realized I had no idea whether my Python code had run.

## Getting started

I followed the [official Model Context Protocol (MCP) tutorial](https://modelcontextprotocol.io/docs/develop/build-server). It walks you through building a server that gives Claude two tools for retrieving National Weather Service data. One checks for alerts. The other, `get_forecast`, takes a latitude and longitude and returns a forecast.

I configured Claude Desktop to launch my server using `uv`. The `weather` connector appeared in the interface, and I could see it was enabled.

That answered one question. Claude could see my server. But what would I see if Claude actually called it?

## How I checked

I added two imports to `weather.py`.

```python
import sys
from datetime import datetime
```

Then I put a print statement at the top of `get_forecast`, before the first request to the weather service.

```python
print(
    f"[{datetime.now()}] get_forecast called "
    f"with latitude={latitude}, longitude={longitude}",
    file=sys.stderr,
    flush=True,
)
```

The important detail here is `file=sys.stderr`. My server uses standard output to exchange MCP messages with Claude Desktop. Sending the log line to standard error keeps it out of that conversation.

I quit and reopened Claude Desktop, then ran this in Terminal on my Mac to follow the [server’s log](https://modelcontextprotocol.io/docs/develop/build-server#troubleshooting).

```bash
tail -f ~/Library/Logs/Claude/mcp-server-weather.log
```

The filename comes from the name I gave the server in my configuration, `weather`.

## What I saw

With a general weather request, I got a forecast but didn’t see a matching call in the log. When I specifically asked Claude to use my local weather server, this line appeared.

```text
[2026-12-16 21:51:01.554679] get_forecast called with latitude=34.0522, longitude=-118.2437
```

![Both requests returned a forecast. I saw a local get_forecast call only when I explicitly requested my weather server.](./images/mcp_comparison.png)

That timestamp answered my original question. My Python function ran. Since I put the print statement before the network request, I’d see the same line even if the weather service failed a moment later.

## What I’d add to the tutorial

The guide already gives you weather questions to try. I’d add one more example alongside them.

> Use my local weather MCP server’s get_forecast tool to get the forecast for Los Angeles, California.

Then I’d show readers what to look for in the log. When you’re testing your first MCP server, seeing your own function run is the most satisfying part.
