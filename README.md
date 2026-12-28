# CorpsDAW

A personal step-sequencer-focused digital audio workstation for Windows, built for experimental and electronic music.

[Visit the project website](https://gentlemancorpse.github.io/CorpsDAW-Releases/)

[![CorpsDAW screenshot](assets/main.webp)](https://gentlemancorpse.github.io/CorpsDAW-Releases/)

## Features

CorpsDAW is designed around the step sequencer rather than a conventional piano roll or mixer.

- **Sequencing:** continuous timeline, independent track loops, per-step velocity, probability, pitch, octave, transpose and sample decay locks.
- **Sound sources:** multi-sample sampler with controlled repeats and slot locks, tempo-synchronised Loop Player, VST3 instruments and a built-in Drum Machine.
- **Drum Machine:** six independent sample channels with a shared kit and 12 named pattern slots, individual cycle lengths and playback directions, sample and rhythm Dice with locks, probability and per-step sound settings. Context-aware randomisation varies only active steps when a step-lock parameter is selected. Audition patterns independently, Shift-click to copy a pattern, and place full-length named blocks with miniature rhythm previews in the main timeline.
- **Generative tools:** pattern randomisation, chord generation, lockable transpose sequences in Note FX, global and per-bank VST parameter randomisation.
- **Editing:** MIDI note and chord step input, block editing, side-by-side factory and user pattern presets, and clip placement previews.
- **Arrangement:** style-based generator, track roles, groups and priorities, editable preview and auditioning. Drum Machine patterns can be arranged manually; automatic pattern-role selection is not part of this milestone.
- **Track controls & sound processing:** per-track volume, stereo pan and swing; up to three VST3 effects per track and four on the master, visible FX slot status indicators, parameter automation with bounded randomisation, and per-track sidechain amount.
- **Audio export and bounce:** offline or realtime stereo WAV master export with full arrangement, loop region or custom step range, adjustable start step, sample rate, bit depth and render tail. Bounce a single-track selection to WAV or a new muted Loop Player or Sampler track, with optional track FX, peak normalisation and loop warm-up.
- **Workflow:** plugin catalogue search including descriptions, track/master effect recommendations, coloured plugin windows, continuous per-instance parameter-bank learning from supported plugin gestures, custom themes, status-bar tooltips, autosave and crash recovery. E selects Edit mode, S selects Selection mode, W reopens the last plugin miniature, and pressing Stop twice triggers MIDI Panic.
- **Responsive interface:** compact transport, collapsible and horizontally scrollable device rack, adaptive clip previews, and a choice of plugin miniatures or compact vertical text docking.

## Development

**28 December 2026 — v0.8.9.0 to v0.9.0.0**

- **v0.9.0.0 — Drum Machine milestone:** named pattern slots, full-length timeline blocks with schematic six-row rhythm previews, live visual updates, pattern names retained when copying, and full names in the status bar.
- **v0.8.9.1 — Context-aware Drum Machine randomisation:** compact Samples, Sound, Random and Step Sequencer modules; independent Density/Amount settings, bounded random step locks on active steps, repeat motifs, and Dice All limited to loaded, unlocked channels. Volume replaces the separate Velocity control, with migration of existing values and locks.
- **v0.8.9.0 — Drum step locks:** per-step attack, decay, volume, pan, probability and pitch editing with draggable bars, plus Shift-click pattern copying including step locks.

**27 December 2026 — v0.8.3 to v0.8.8**

- **v0.8.4–v0.8.8 — Drum Machine foundations:** six sample channels, sample Dice and locks, 12 patterns, per-channel density, repeat, length and playback direction, full-length pattern blocks in the main timeline, and independent pattern auditioning. Ping-pong plays forward and backward including the endpoints; pattern duration follows the longest channel cycle.
- **v0.8.3 — Track performance & MIDI reliability:** per-track pan and swing knobs, compact volume/pan/swing controls, a two-column sidechain amount layout and safeguards for MIDI note-offs during plugin processing interruptions.

**27 December 2026 — v0.7.10 to v0.8.2**

- **v0.8.2 — Selection bounce & plugin discovery:** editable export step range, single-track bounce to WAV or a new muted Loop Player/Sampler track, configurable Bounced Loops folder, optional track FX, peak normalisation and loop warm-up; expanded plugin search including descriptions and Track/Master recommendations.
- **v0.8.1 — FX slot visibility:** all three track FX slots and four master FX slots are consistently visible, with indicators for loaded and bypassed effects and direct access to empty slots.
- **v0.8.0 — Master audio export:** offline and realtime stereo WAV rendering, optional realtime monitoring, 44.1/48/96 kHz, 16/24-bit PCM or 32-bit float, render tails, progress and cancellation.
- **v0.7.10 — Editing workflow & MIDI Panic:** direct factory/user pattern preset columns, E/S editing shortcuts, improved status-bar help, and double-Stop panic for stuck notes and audio tails.

**26 December 2026 — v0.7.7 to v0.7.9**

- **v0.7.9 — VST and automation workflow:** continuous parameter-bank learning even when the rack is not visible; Automation Randomizer in the instrument and track-effect VST racks, aligned with the parameter banks; improved button hover rendering during playback.
- **v0.7.8 — Note FX organisation:** Transpose Sequence moved from Pattern to Note FX, keeping generators separate from note-processing tools.
- **v0.7.7 — Responsive UI:** compact transport and skull-logo menu, reduced minimum window size, collapsible and scrollable rack modules, adaptive clip previews, refined VST controls, optional vertical text docking, and improved multi-monitor dialog positioning.

See the [development history](https://gentlemancorpse.github.io/CorpsDAW-Releases/#history) for a chronological overview of implemented milestones.

The feature overview and development history describe ongoing development. Some changes may not yet be included in the latest public download.

## Downloads

**CorpsDAW — Public preview for Windows (64-bit)**

Still in active development. Download the Windows x64 ZIP from the newest published release on GitHub (including pre-releases).

[Download CorpsDAW / View release notes](https://github.com/GentlemanCorpse/CorpsDAW-Releases/releases)

If a SHA-256 checksum is provided alongside the ZIP, you can use it to verify the download.

## About this repository

This repository is for public project information and releases. The CorpsDAW application source code is private.
