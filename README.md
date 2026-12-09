# gimmeclip · 0.6.0

Your gimmeclip clip library in Claude. List the clips you've saved on gimmeclip.com, play one, export its MP4, and delete the ones you no longer need.

## Example prompts

- What clips do I have saved on gimmeclip, and which expire this week?
- Give me the download link for my clip "Morning routine".
- Delete my clips about the old product launch.

## Skill

| Skill | What it does |
| --- | --- |
| `gimmeclip-library` | Lists your clips, gives watch and download links, and deletes clips after you confirm. |

## What it runs and sends

- The plugin adds one remote MCP server, `https://gimmeclip.com/mcp/claude`, run by gimmeclip. You sign in to your gimmeclip account through Claude's connector sign-in. It has no hooks or scripts, installs no packages and reads no keys or files from your machine.
- Its three tools only read and manage clips you already made: `list_clips`, `get_clip` and `delete_clip`. They don't make new clips, fetch other websites or use AI models.
- Each call sends gimmeclip which clip you asked about. Nothing else from the conversation is sent.
- Watch links play your clip on gimmeclip.com, and download links export its MP4. Clips are kept for 30 days from when they were made. Deleting a clip can't be undone, so Claude asks you first.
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
