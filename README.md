# Vidova

<img src="assets/logo.png" alt="Vidova" width="96" align="right">

Vidova is an AI video editor that your agent drives. Ask for a product ad, podcast clips, a travel recap or a music video, and the agent cuts your footage on a real timeline, adds captions, music, motion graphics and effects, and renders the video in the cloud. You can open every project in the web editor at [editor.vidova.ai](https://editor.vidova.ai) and keep editing by hand.

This repository holds the Vidova MCP server configuration and the Vidova skills for Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Kiro and other agents.

## Install

**Claude Code**

```
/plugin marketplace add youneslaaroussi/vidova-skills
/plugin install vidova@vidova
```

**Skills only (any agent that reads Agent Skills)**

```
npx skills add youneslaaroussi/vidova-skills
```

**Gemini CLI**

```
gemini extensions install https://github.com/youneslaaroussi/vidova-skills
```

**Any other MCP client**

The setup for each client is at https://vidova.ai/docs/mcp.

## What it does

The plugin connects your agent to Vidova's MCP server at mcp.vidova.ai, and you sign in with a Vidova account. The agent works on the footage you provide. Your files and projects are stored in your Vidova account, and you can open each project in the web editor at https://editor.vidova.ai. Actions use credits from your plan. The skills are plain instructions: they run no scripts and send nothing to any other service.

## What the tools can do to your account

- **Delete:** delete a project, a film file or a custom component. Replace a project's whole film or a component's code. These tools are marked destructive, so the agent can ask you first.
- **Change access:** `create_upload_link` makes a link where anyone who has it can add files to one project for 24 hours, with no sign-in. `revoke_upload_link` closes it. `download_asset` and `read_render` give a temporary link to one file. Anyone with that link can download the file until it expires.
- **Pay:** renders and footage analysis spend credits from your Vidova plan. No tool buys credits, changes your plan or makes a payment.
- **Send:** no tool sends email or messages or posts to social media. `import_asset_url` downloads media from a link you give.

## People in your footage

Vidova edits only footage that you provide. It does not generate or change faces or voices, it does not add or remove people, and it does not make anyone say words they did not say. A cut only keeps or drops real stretches of your footage. Vidova finds where a person is in the frame only to place a caption, an effect or a crop. It does not identify who a person is. Use footage you have the right to use, and tell the people you film that you edit and share the video.

## Skills

| Skill | What it makes |
| --- | --- |
| `vidova` | Any edit: connects the server and runs the editing loop |
| `product-ad-video` | A 6 to 30 second product ad or UGC-style ad |
| `podcast-clips` | Captioned vertical clips from a podcast, interview or talk |
| `music-video` | A music video, visualizer or lyric video |
| `travel-recap-video` | A trip video with places on a map or in titles |
| `birthday-video` | A birthday reel or a montage of photos and wishes |
| `explainer-video` | A short animated explainer with your own voice or on-screen words |
| `motion-graphics` | Animated type, numbers and logos for a launch or promo |
| `sports-highlights` | Match highlights, player edits and training reels |
| `event-recap-video` | An event recap or aftermovie |
| `beat-sync-edit` | An edit cut hard to the beat of a song |
| `family-video` | A family montage, tribute, wedding or holiday video |

## Example prompts

- "Cut these clips into a 30-second product ad with music and captions."
- "Turn this podcast episode into five vertical clips with captions."
- "Make a beat-synced travel recap from my trip footage."

## Links

- Website: https://vidova.ai
- Privacy policy: https://vidova.ai/privacy
- Terms: https://vidova.ai/terms
- Support: contact@vidova.ai

## License

MIT. See [LICENSE](LICENSE).
