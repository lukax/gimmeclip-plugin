# gimmeclip · 0.3.0

Find the best moments in public videos, read what they say, and get links that open each moment in gimmeclip's editor, ready to make a vertical or square captioned clip. Works with YouTube, TikTok, Instagram, X, Reddit, Twitch, Kick and other sites with public videos. Private, paywalled and DRM-protected videos aren't supported.

## Example prompts

- Find the best moment for a short in https://www.youtube.com/watch?v=VIDEO_ID and give me a link to clip it.
- Transcribe https://www.tiktok.com/@user/video/VIDEO_ID and give me the key points with timestamps.
- Give me a square clip link for 1:05–1:18 of https://x.com/user/status/POST_ID.
- What did https://www.youtube.com/@channel post last? Find its funniest moment.

## Skills

| Skill | What it does |
| --- | --- |
| `gimmeclip-moment` | Find a moment and give a link that opens it in gimmeclip's editor. |
| `gimmeclip-notes` | Transcribe speech and write timestamped notes. No captions required. |

## What it runs and sends

- The plugin adds one remote MCP server, `https://gimmeclip.com/mcp/claude`, run by gimmeclip. It has no hooks or scripts, installs no packages and reads no keys or files from your machine.
- Its tools answer with text and links: transcripts, moments, chapters, a channel's latest videos and editor links. They never return video or audio files or download links; you make the clip yourself in gimmeclip's editor.
- Each call sends gimmeclip the video link and the options you asked for, such as times, frame or what to look for. Nothing else from the conversation is sent.
- Other models do part of the work. gimmeclip transcribes speech with Whisper and labels other sounds with clef-omni, both on Cloudflare Workers AI, and picks moments and words chapters with GPT-4o mini by OpenAI through OpenRouter. They get the video's audio or transcript, not your conversation.
- Transcripts and moments are kept up to 30 days. Guest limits are counted per IP address, which is kept for two days. See the [privacy policy](https://gimmeclip.com/privacy/).

## Install from GitHub

In Claude Code:

```
/plugin marketplace add lukax/gimmeclip-plugin
/plugin install gimmeclip@gimmeclip
```

For other agents, see [gimmeclip-skills](https://github.com/lukax/gimmeclip-skills).

## Support

Use the [contact page](https://gimmeclip.com/contact/) or open a [GitHub issue](https://github.com/lukax/gimmeclip-plugin/issues). MIT license.
