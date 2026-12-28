# Master Skill (`master-animated-shorts`)

Write, direct and build vertical animated shorts (40-65 s, up to 3 min) that turn one hidden mechanism, or an imagined "what if", into a tiny drama. Every short comes out in the same **locked look**: flat-paint characters with shaped heads and noodle limbs, in lit, detailed 3D worlds, filmed by a camera that never stops.

## What's inside

| Path | What it is |
|---|---|
| `SKILL.md` | The skill: story types, hooks, script voice, voiceover, the locked look, light, motion, overlap audit, camera, captions, sound, delivery and the final checklist |
| `brand.example.json` | The only part that is yours: channel, host character, voice, format, folders. The skill fills in `brand.json` on first use |
| `references/VISUAL_INDEX.md` | Visual & shader index covering all 15 reference sheets (facial expressions, lighting, seasons/trees, grass, sky/clouds, water/surf shaders) |
| `references/templates/` | Production brief (v4), set and environment template, Build Chain story template |
| `references/light-kit/` | Lighting code (`lightkit.tsx`), `LIGHT.md`, and before/after lighting sheets (`by_time_of_day.jpg`, `four_changes.jpg`) |
| `references/acting/` | 21-card face kit (`face_kit.jpg`, `film_faces.jpg`), acting rules (`ACTING.md`), motion study (`LOOK_MOTION.md`), and head tracker |
| `references/audit/` | Picture-based overlap audit, camera-in-set check, overlap check example |
| `references/nature/` | Grass, sky, clouds, trees & 5 seasonal palettes: code (`nature.ts`, `Lab.tsx`) and 9 reference stills |
| `references/source/` | Worked example ("The Lighthouse in Pyjamas"): ocean swell & surf shaders (`world.tsx`), coastal boat props, filled brief, checks, and `demo_sheet.jpg` |
| `references/camo-tree/` | Second worked example (`camo_tree_v1_sheet.jpg`): depth of field, POV shots, cutaways, nature, effects, plus optional ElevenLabs adapter |

## Install

1. Download or clone into your skills folder:
   - **Antigravity (project or global):** `.agents/skills/master-skill/SKILL.md`
   - **Claude Code:** `~/.claude/skills/master-skill/SKILL.md` (Windows: `%USERPROFILE%\.claude\skills\master-skill\SKILL.md`)
2. Restart or open a new session.
3. Ask for a short using **`master skill`** or **`master animated shorts`**, for example: *"Make a 60-second animated short about why ships have bulbous bows using master skill."*

## First run

On first use the skill asks you a few questions and saves your answers to `brand.json`:

- your channel or brand name and handle;
- whether you want a recurring host character, and if so their name, head shape, hero marker, costume and colours (built on the locked body plan);
- your text-to-speech provider, voice, accent and language, and whether your plan allows commercial use;
- resolution and frame rate (default 1080x1920, 30 fps);
- where projects and renders go.

Change an answer any time by editing `brand.json` or asking Claude to re-run the intake. Everything else (the look, light, motion, camera and captions) is locked and the same for every owner.

## What you need

- **Script and plan only:** just Claude Code. Every step up to the shot list and production brief works without anything else installed.
- **To build and render the video:**
  - Node.js 20 or later, and the example's dependencies (`npm install` in a copy of `references/source/`): Remotion 4, @remotion/three, react-three-fiber 9, three 0.180, React 19;
  - Python 3.10+ with `numpy`, `Pillow`, `opencv-python` and `faster-whisper` (sound, contact sheets, transcription, head tracking);
  - ffmpeg on the PATH;
  - a text-to-speech account (ElevenLabs works with the included adapter; others work by generating the take yourself);
  - a browser tool for Claude (used for the real-reference research each shot requires).
- **Optional:** an image-generation tool or texture library for photo texture plates, and an audio-analysis tool for checking sound effects.

## Keys and privacy

API keys never go in `brand.json` or in the skill. The voice adapter reads `ELEVENLABS_API_KEY` and `ELEVENLABS_VOICE_ID` from a `.env` file in your own project folder.

## Your responsibility

You are responsible for the rights to everything you publish: music, sound effects, texture images, the voice, and the facts and stories in your scripts. The skill's checklist reminds you to check each one.
