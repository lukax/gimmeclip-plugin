# gimmeclip · 0.5.0

Plan short videos with Claude: three concrete shot ideas for a short vertical clip, or a Hook, Body and CTA script for a talking-head video, as text. When you like a plan, get a link that opens it in gimmeclip Studio, where you adjust it and make the video yourself.

## Example prompts

- Give me three shot ideas for a 6-second clip of a paper boat sailing down a rainy street.
- Write a 45-second talking-head script about cutting dead air in short videos.
- Plan an opening shot for my coffee shop's reel, then give me a Studio link for the one I pick.

## Skill

| Skill | What it does |
| --- | --- |
| `gimmeclip-plan` | Shot ideas and scripts as text, and a Studio link for the chosen plan. |

## What it runs and sends

- The plugin adds one remote MCP server, `https://gimmeclip.com/mcp/claude`, run by gimmeclip. It has no hooks or scripts, installs no packages and reads no keys or files from your machine. Its tools return text and links; they make no images, video or audio.
- Each call sends gimmeclip your idea or script topic and the options you gave. Nothing else from the conversation is sent.
- Other models write the text. Shot ideas are written by Llama 3.3 70B by Meta on Cloudflare Workers AI, and scripts by GPT-4o mini by OpenAI through OpenRouter. They get your idea or topic, not your conversation.
- Shot ideas are free. A script uses one of the day's free AI requests, then $0.02 of credits; Claude tells you the price and asks before writing one, and a retried request is never charged twice.
- See the [privacy policy](https://gimmeclip.com/privacy/).

## Install from GitHub

In Claude Code:

```
/plugin marketplace add lukax/gimmeclip-plugin
/plugin install gimmeclip@gimmeclip
```

For other agents, see [gimmeclip-skills](https://github.com/lukax/gimmeclip-skills).

## Support

Use the [contact page](https://gimmeclip.com/contact/) or open a [GitHub issue](https://github.com/lukax/gimmeclip-plugin/issues). MIT license.
