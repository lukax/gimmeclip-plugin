# gimmeclip · 0.2.0

Turn public video links into files, watch links, captioned vertical clips and timestamped transcripts, or follow YouTube channels and clip their new videos. Works with YouTube, TikTok, Instagram, X, Reddit, Twitch, Kick and other sites with public videos. Private, paywalled and DRM-protected videos aren't supported.

## Example prompts

- Make a vertical captioned clip of the best moment in https://www.youtube.com/watch?v=VIDEO_ID
- Download seconds 5–12 of https://x.com/user/status/POST_ID as a GIF.
- Transcribe https://www.tiktok.com/@user/video/VIDEO_ID and give me the key points with timestamps.
- Follow https://www.youtube.com/@channel and suggest clips from its new videos.

## Skills

| Skill | What it does |
| --- | --- |
| `gimmeclip-moment` | Find a moment and create a captioned vertical or square clip. |
| `gimmeclip-download` | Export a video, excerpt, MP3 or GIF. |
| `gimmeclip-notes` | Transcribe speech and write timestamped notes. No captions required. |
| `gimmeclip-watch` | Follow channels and review new videos and proposed clips. |

## What it runs and sends

- The plugin adds one remote MCP server, `https://gimmeclip.com/mcp`, run by gimmeclip. It has no hooks or scripts, installs no packages and reads no keys or files from your machine.
- Each call sends gimmeclip the video link and the options you asked for, such as times, format, frame, caption language, an edit idea or what to look for. Nothing else from the conversation is sent.
- gimmeclip fetches the public video from its site and returns links on gimmeclip.com. Watch links, clips and transcripts are kept up to 30 days; download links stop working 15 minutes after their last request. Guest limits are counted per IP address, which is kept for two days. See the [privacy policy](https://gimmeclip.com/privacy/).
- To read a transcript, Claude fetches its text from the gimmeclip.com link the tool returns.

## Account (optional)

Guests share daily [limits](https://gimmeclip.com/docs/#limits). Following channels and the inbox need a free account. In Claude Code, add the account connector, then sign in from `/mcp`:

```sh
claude mcp add --transport http gimmeclip-account https://gimmeclip.com/mcp/account
```

## Install from GitHub

In Claude Code:

```
/plugin marketplace add lukax/gimmeclip-plugin
/plugin install gimmeclip@gimmeclip
```

For Codex, Gemini CLI and other agents, use [gimmeclip-skills](https://github.com/lukax/gimmeclip-skills).

## Support

Use the [contact page](https://gimmeclip.com/contact/) or open a [GitHub issue](https://github.com/lukax/gimmeclip-plugin/issues). MIT license.
