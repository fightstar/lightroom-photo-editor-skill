# Lightroom Photo Editor

An Agent Skill that edits selected photographs directly in Adobe Lightroom Classic using the [Lightroom MCP server](https://github.com/Automaat/lightroom-mcp).

Describe the look you want, or let the agent choose an editing approach for each scene. The skill analyzes previews and existing Develop settings, groups compatible photos, applies tailored adjustments, and uses local masks where supported.

## Features

| Style | Best suited for |
| --- | --- |
| Bright Travel | Travel, lifestyle and environmental portraits |
| Natural Portrait | Close portraits and natural skin tones |
| Moody Landscape | Atmospheric landscapes |
| Moody Forest | Forests, trails and mist |
| Bright Mountain Panorama | Open mountain vistas |
| Waterfall / River Detail | Waterfalls, rivers and cascades |
| Reference Match | A look based on a supplied reference image |

Supports single photos, mixed selections and batch editing of compatible scenes. Instructions accept English, Russian and Ukrainian requests.

## Requirements

- Adobe Lightroom **Classic** running locally.
- [Lightroom MCP](https://github.com/Automaat/lightroom-mcp) installed, connected and configured with Develop write access. Follow its own installation instructions.
- An Agent Skills compatible AI assistant that can access the Lightroom MCP tools and inspect image previews. The workflow has been used with Codex on macOS. Other agents and operating systems have not been verified.
- A selection of photographs in Lightroom Classic.

This skill contains instructions only. It does not install Lightroom MCP or include Lightroom presets. Available adjustments and masks depend on your Lightroom and MCP versions.

## Installation

Install using the [skills CLI](https://skills.sh/docs/cli):

```bash
npx skills add fightstar/lightroom-photo-editor-skill --skill lightroom-photo-editor
```

Choose your agent when prompted. Add `-g` for a global installation.

## Quick start

Select the photos in Lightroom Classic and ask your agent to use the skill:

- "Edit all selected photos, choosing a style for each scene."
- "Edit these portraits with natural skin tones."
- "Give the forest photos a moody look."
- "Edit the selected mountain panoramas."
- "Match the colors and tones of the attached reference image."
- "Обработай все выделенные фотографии."

In Codex, explicitly invoke the skill using `$lightroom-photo-editor`.

## How it works

1. Discover the selected photos and freeze their IDs.
2. Analyze previews and existing settings.
3. Group compatible photographs and select an editing guide.
4. Edit representative photos and synchronize compatible global settings.
5. Apply relevant local corrections and masks.
6. Report completed adjustments and any tool failures.

## Editing behavior and limitations

**The skill changes Develop settings on the selected catalog entries directly.** It does not create virtual copies or run a post-edit visual review. Review the result in Lightroom yourself. Use a small selection or create your own copies beforehand if desired.

The skill preserves unrelated edits and avoids transferring crop, geometry, healing and position-dependent masks indiscriminately. It does not export photos, delete files, modify RAW files or disable MCP write safeguards. Some batch mask operations can be unavailable depending on the Lightroom version; the workflow falls back to supported individual operations.

The instructions do not request sending images to additional services. Your chosen agent and MCP integration have their own data handling policies.

## Customize

The main workflow lives in [SKILL.md](skills/lightroom-photo-editor/SKILL.md). Individual editing guides are in [references/](skills/lightroom-photo-editor/references/). Adjust a guide to change its artistic direction.

## Credits

Requires the independent open source [Automaat/lightroom-mcp](https://github.com/Automaat/lightroom-mcp) project. This skill is an independent community project and is not affiliated with Adobe.

## Version

Initial public release: v0.1.0.

## License

[MIT](LICENSE).
