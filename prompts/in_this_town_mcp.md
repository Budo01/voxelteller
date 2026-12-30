# "In This Town" Micro-Story Workflow (Claude + OpenArt MCP)

This open-source workflow uses Claude as an autonomous director to check credit budgets, select video generation models, script micro-stories, and trigger **9:16 vertical video generation with native audio** via the **OpenArt MCP** integration.

## 1. Base Trigger Prompt
Used inside Claude with the OpenArt MCP integration enabled:

> Use OpenArt to create an "in this town" story video.

## 2. Automated Agent Workflow
When given the trigger prompt, Claude executes the following sequence via OpenArt MCP:
1. **Budget & Model Check:** Queries available OpenArt credits and selects an optimal audio-capable model (e.g., **Vivix W1** at 40 credits for an 8-second 720p vertical clip).
2. **Micro-Script & Visual Prompting:** Writes a punchy 1–2 sentence hook/twist script alongside a clean, copyright-safe visual prompt (original blocky 3D characters, no garbled AI on-screen text).
3. **Generation & Post-Processing:** Generates the 8-second video with sound, ready for manual caption overlay in CapCut or YouTube Shorts.

## 3. Example Output (Published Proof of Concept)
- **Script:** *"In this town, everyone's shadow arrives one day early. This morning, mine didn't show up."*
- **Specs:** 8 seconds | 9:16 vertical | 720p | Native sound via Vivix W1
- **Live Result:** [YouTube Shorts (@main_source24)](https://youtube.com/shorts/tUZHm0iDwU0?si=APQ_MX95dSKvzenC) — 350+ views on initial upload.
