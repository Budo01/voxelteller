# VoxelTeller

An open-source AI micro-storytelling and short-form video generation pipeline powered by **Claude** and the **OpenArt MCP** integration.

## Overview
VoxelTeller helps creators turn single-sentence story themes into paced scripts and 9:16 vertical Minecraft-style animated videos with native sound—without requiring manual 3D animation skills.

## Live Proof of Concept
Watch early generated 8-second stories on YouTube Shorts: [@main_source24](https://youtube.com/shorts/tUZHm0iDwU0?si=APQ_MX95dSKvzenC)

## Current Pipeline
1. **Trigger & Credit Check:** Claude queries the OpenArt MCP server to inspect available credits and select an audio-capable model (such as `vivix-w1`).
2. **Timestamped Scene Scripting:** Claude translates a short story hook into time-coded visual beats (`0-3s`, `3-6s`, `6-8s`) using original blocky 3D characters.
3. **Video Generation:** Claude triggers `openart_generate_video` to render a 9:16 vertical video clip with built-in audio, ready for final caption overlay.

## Repository Structure
- `prompts/in_this_town_mcp.md` — Base trigger prompt and agent workflow instructions
- `examples/openart_generate_video_payload.json` — Sample MCP tool request payload for `vivix-w1`

## Roadmap
- [ ] Release modular Claude prompt templates for multi-part story arcs
- [ ] Automate script-to-scene JSON formatting
- [ ] Add CLI tool for batch theme generation

## License
MIT
