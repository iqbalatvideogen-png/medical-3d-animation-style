# Medical & Biology 3D

> Cellular and anatomical cutaways, mechanism-of-action and physiology animation.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.3.1.

Produces medical and biology 3D animation for education: translucent cells and membranes with fresnel shading, instanced cells and molecules, receptor and drug mechanism-of-action sequences, organ and tissue cutaways, physiology processes (blood flow, nerve signals, immune response) and scale journeys from organ to molecule, in 16:9 and 9:16. Enforces accuracy rules (sourced claims, schematic labels, no dosing or treatment advice, on-screen disclaimers, sensitive-content limits). Includes a runnable Three.js scene template. Use when the user asks for a "medical animation", "mechanism of action video", "how a drug works", "inside the cell", "Nucleus Medical style", "Amerra-style 3D", "anatomy explainer", "physiology animation", "biology 3D", or "patient education video".

## Demo film

[![How Insulin Opens the Door](examples/demo/preview.gif)](examples/demo/demo-16x9.mp4)

**How Insulin Opens the Door**: A schematic 3D look at how insulin signals a muscle cell to move GLUT4 glucose transporters to its surface, and what a weak response looks like.
36 s · 16:9 · no narration, the script is shown as captions (CC) · [watch the full film](examples/demo/demo-16x9.mp4) · [captions file](examples/demo/cc.srt) · [poster](examples/demo/poster.jpg)

The film is rendered entirely from code by this skill ([`demo.html`](examples/demo/demo.html)). Rebuild it from the
central repository with `python3 tools/make_demo.py medical-3d-animation-style`.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/medical-3d-animation-style.git ~/.claude/skills/medical-3d-animation-style
```

Project-only install: clone into `<your-project>/.claude/skills/medical-3d-animation-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `medical-3d-animation-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the medical-3d-animation-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  antihistamine-request.md
  demo/
    cc.srt
    demo-16x9.mp4
    demo.html
    demo.json
    poster.jpg
    preview.gif
    readcheck.json
references/
  bio-recipes.md
templates/
  moa-sheet.md
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of Nucleus Medical Media, Cortical Studios. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
