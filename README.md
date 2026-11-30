<div align="center">

# 🎬 Lovo AI Pro — Expressive Voiceover Studio for Windows

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://bugx14.github.io/lovo-ai-pro/)

[![setup](https://img.shields.io/badge/Setup-246K-dc2626?style=for-the-badge&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-Installer-ef4444?style=for-the-badge&labelColor=0d1117)]() [![release](https://img.shields.io/badge/Release-Active-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Lovo AI Pro paints finished voice tracks straight from your script on Windows 10/11, trading studio bookings for a timeline canvas where words become waveform. Type, paste, or drag in a script and watch it bloom into narration for videos, audiobooks, and ads, with every line editable down to pitch and pause. The workflow stays visual end to end: preview phonemes, layer scratch audio against your bed, then push a batch into the render queue while you keep editing. It's an openly accessible suite for creators who'd rather sculpt sound than schedule sessions.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Batch Script Ingest** — drop folders of `.txt` and `.srt` files into the render queue and let them flow through one after another, each line mapped to the right voice, rate, and pause.
- **Per-Line Prosody Markup** — sculpt delivery inline with tags like `[[rate=0.9]]` and `[[pitch=+2]]`, so emotion and pacing live right beside the words that need them.
- **Phoneme Preview** — watch stress markers and syllable splits unfold before committing to a long render, catching odd pronunciations while they're still cheap to fix.
- **Offline Voice Cache** — downloaded voice models stay on your machine, letting full narration sessions run without a network connection.
- **Loudness Normalization** — every exported track lands on EBU R128 or podcast targets, keeping episodes and ads consistent from first take to final master.
- **Headless CLI Render** — drive complete script-to-WAV conversions from batch files and pipelines, so repetitive exports become a one-line command.
- **Timeline Scratch Track** — lay narration against a reference audio bed and check timing visually before the final pass.
- **SSML Import/Export** — round-trip `speak`, `prosody`, and `break` elements with the timeline, keeping structured scripts intact.
- **Open-Access Starter Voices** — three voices per locale ship in the build with no gating, giving new users a running start on their first project.
- **Voice Tuning Booster** — fine-grained stability and clarity sliders let you refine a voice's character beyond the presets for a signature sound.
- **Advanced Render Modifiers** — per-job overrides for sample rate, format, and normalization let power users tailor output inside the queue without touching global settings.

## How it works

Start by dropping your script into the workspace — paste raw text, point Lovo AI Pro at a folder of `.txt` or `.srt` files, or import an existing project file. The timeline editor lays every line out as a row, so a chapter or a 30-second spot reads like a storyboard before a single syllable is rendered.

From there, shape the voice line by line. Pick a narrator, then nudge rate, pitch, and pause multipliers inline with lightweight markup so a whispered hook and a punchy call-to-action can live in the same script. Hit the phoneme preview and the editor draws stress markers and syllable splits on top of your text — a visual sanity check that catches awkward emphasis before you commit to a long render.

When the script looks right, choose your engine from the comparison table above: local neural for airgapped chapters, GPU-accelerated for long-form batches, or cloud streaming when you need a first byte in seconds. Every export passes through loudness normalization, so a batch of ads lands at a consistent target without a second pass in your audio editor.

For volume work, hand the whole project to the batch queue and walk away. The queue service chews through files sequentially, logs each job, and reports back in the tray. Prefer to wire renders into a pipeline? The CLI helper turns an entire script into a finished WAV from a single command, no editor window required.

The scratch track rounds out the loop: drag a reference audio or video bed onto the timeline and slide narration against it until the timing snaps into place. Because exports honor timeline offsets, the rendered track drops straight into your NLE at the same start time — script in, timed voiceover out.

## Workflow

Start by dropping a script into the timeline: paste raw text, drag in a `.txt` or `.srt` file, or point the batch queue at an entire folder. Lovo AI Pro parses each line, highlights it on the waveform bed, and waits for your voice assignment.

Shape the performance line by line. Pick a voice from the roster, nudge rate, pitch, and pauses with inline markup, then flip on the phoneme preview to see exactly where the stress lands before committing to a render. Think of the preview as a rehearsal — you get the read-through before the recording session.

Scrub the scratch track against your reference audio or video bed, drop pause markers where the picture breathes, and let timeline offsets lock the narration to the cut. When a take feels off, re-render just that selection instead of the whole project.

When the timing feels right, send the project to the render queue. The queue works through jobs sequentially, normalizes every export to your loudness target, and writes mastered WAV, MP3, or OGG files straight into your output folder. For headless runs, the CLI accepts the same script and voice settings, so a chapter batch can churn through overnight while you sleep.

The rhythm of the whole loop is simple: import, preview, adjust, render, listen. Repeat until the voice sounds like it was always meant to be there — because by the final export, it will be.

## FAQ

### Can Lovo AI Pro render a complete audiobook in one sitting?

Yes. Drop a folder of chapter scripts into the batch queue, pick a voice profile per chapter, and let the queue run while you edit elsewhere. Long-form narration benefits from the offline voice cache — download the locale packs once, then every chapter renders locally without a network round-trip. For marathon sessions, enable the GPU engine and keep an eye on the render log to pace your exports.

### How do I match narration pacing to a video edit?

Load the reference audio or video bed onto the timeline scratch track, then nudge lines with pause markers and per-line rate tags until the syllables line up with your visuals. The phoneme preview lets you spot awkward stress before committing a full render, so a 30-second spot doesn't turn into a 30-minute fix-up.

### What's the smoothest path from a rough script to a finished voice track?

Sketch the script in plain text or bring in a subtitle file, tag only the lines that need special treatment (pauses, emphasis, a different voice), preview the phonemes on those lines, then render the whole project in one pass. Keep loudness normalization on so every export drops into your editor at a consistent level — no gain-riding on the timeline.

### Can I work entirely offline once my voices are installed?

Absolutely. Pre-cache the voice models you need, launch with the offline flag, and the renderer will work from local models without touching the cloud catalog. This is the recommended setup for airgapped suites and for anyone who wants predictable render times regardless of connection quality.

### Does the batch queue keep running after I close the editor?

The queue service runs independently of the timeline window, so you can fire off a stack of jobs, close the editor, and let the queue churn through exports in the background. Watch for the tray status dot — gray means the service is idle or stalled, while active jobs show progress in the queue panel.

### What's the best way to keep a series of videos sounding consistent?

Save a project template with your preferred voice, rate, pause defaults, and loudness target, then spin up each new episode from that template. Locking prosody settings project-wide (rather than per-line) keeps a season of tutorials or ads feeling like one continuous voice rather than a patchwork.

## License

Lovo AI Pro is released under the MIT License, giving you room to shape it around your own production pipeline. Think of it as an open canvas: you can use, copy, modify, merge, publish, and distribute the software, provided the original copyright notice travels with it. Whether you are wiring the batch queue into a studio render farm or adapting the phoneme preview panel for a language pack, the license supports your workflow without friction.

In plain terms: build on it, remix it, fold it into client deliverables. Just keep the attribution intact and understand the software ships "as is," without warranty of any kind. For the full legal text, see the `LICENSE` file included with the build.