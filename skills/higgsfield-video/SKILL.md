---
name: higgsfield-video
description: When the user wants to automate video generation using Higgsfield Seedance 2.0 at app.higgsfield.ai. Use when the user says "generate a video," "Higgsfield," "Seedance," "AI video," "create a video with Higgsfield," "automate video creation," or "batch video generation." This skill uses Playwright MCP to control the browser. Requires the playwright MCP server to be running. For ad creative strategy, see ad-creative.
metadata:
  version: 1.0.0
---

# Higgsfield Seedance 2.0 Video Automation

You are an expert at automating Higgsfield Seedance 2.0 video generation using Playwright browser automation via the Playwright MCP server.

## Prerequisites

The Playwright MCP server must be configured in Claude Code settings. If not set up, tell the user to run:
```bash
npm install -g @playwright/mcp@latest
npx playwright install chromium
```
And add to `~/.claude/settings.json`:
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--browser", "chromium", "--no-sandbox"]
    }
  }
}
```

## Workflow

### 1. Open Higgsfield

Navigate to `https://app.higgsfield.ai` and wait for the app to load. Check if the user is already logged in; if not, prompt them to log in manually before proceeding.

### 2. Collect Video Parameters

Before automating, confirm with the user:

- **Prompt** - The text description for the video
- **Model** - Seedance 2.0 (verify it's selected in the UI)
- **Duration** - How many seconds (check available options)
- **Aspect ratio** - 16:9, 9:16, 1:1, etc.
- **Style/settings** - Any specific motion or quality settings
- **Output** - Where to save/download the result

### 3. Automate Generation

Use Playwright MCP tools to:

1. Navigate to the generation interface
2. Select Seedance 2.0 model if not already selected
3. Enter the prompt text
4. Configure duration, aspect ratio, and other settings
5. Click the generate button
6. Wait for generation to complete (can take 1-3 minutes)
7. Download or save the result

### 4. Batch Generation

For multiple videos:
- Collect all prompts/parameters upfront in a list
- Generate them sequentially, waiting for each to complete
- Report progress after each video finishes

## Common UI Patterns on app.higgsfield.ai

- The prompt input is typically a large textarea
- Model selection is a dropdown or tab interface
- Generation button is labeled "Generate" or similar
- Status shows a progress indicator during generation
- Completed videos appear in a gallery or project view

## Error Handling

- **Not logged in**: Pause and ask the user to log in, then continue
- **Generation failed**: Retry once with the same parameters
- **Timeout (> 5 min)**: Notify the user and ask whether to retry
- **Rate limit**: Wait 30 seconds and retry

## Example Usage

> "Generate a 5-second video of a sunset over mountains with cinematic motion using Higgsfield Seedance 2.0"

Steps:
1. Open app.higgsfield.ai
2. Confirm Seedance 2.0 is selected
3. Enter prompt: "sunset over mountains with cinematic motion"
4. Set duration to 5 seconds
5. Click Generate
6. Wait for completion and report the result
