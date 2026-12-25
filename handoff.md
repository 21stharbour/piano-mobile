PROJECT HANDOFF & EXECUTION STATE

1. AGENT PROTOCOL (DO NOT DELETE)

For Claude (Architect & Milestone Auditor)

• Role: Define architecture, file structure and atomic numbered steps. No full implementation files unless asked.
• Rules:
  1. Keep this file under 300 lines.
  2. Break work into small, single-concern steps under Section 3.
  3. Name exact target files for every step so workers stay isolated.
  4. Audit from the GitHub repo piano-mobile, archive done items to Section 4, write the next milestone.

For OpenCode Foreman (foreman -> @scout / @worker)

• Role: Local overseer. Read this file, delegate, verify diffs, keep state.
• Rules:
  1. Scout first: @scout inspects files and dependencies before edits.
  2. Isolate workers: one step, exact paths, clear limits per @worker.
  3. Verify every step: git status, git diff, node --check on changed JS. Fix regressions first.
  4. Update state: tick steps ([x]), log files and blockers in Section 4.
  5. GitHub: repo piano-mobile is the shared source of truth. Commit and push after each verified step. Never commit audio, scores with unclear rights, tokens or keys.
  6. Stop at the end of the active milestone so Claude can audit.

2. PROJECT OVERVIEW

• Name: piano-mobile
• Goal: Phone web app that imports a score (MXL) and audio, auto-syncs them, and plays the sheet with note reveal and light camera/effects.
• Folder: /piano-mobile (new start, no code copied from older projects)
• Run: OpenCode in Termux; app served with python -m http.server 8000, opened in the phone browser.
• Stack: Vanilla HTML/CSS/JS ES modules, no build. OpenSheetMusicDisplay (SVG), JSZip for .mxl, Web Audio API, Web Worker. Libraries pinned and stored in vendor/.

Constraints

• Portrait first (360-430 px wide), landscape also works. Touch targets 44 px or more.
• Never one single HTML file. One job per JS file; keep each under about 300 lines.
• README.md lists every file and what it does.
• Dark blue theme.
• Sheet movement is smooth and continuous, no jumping note to note, no jitter.
• No video export yet.

Sync decision: in-browser, no Python

• SyncToolbox and librosa need numba/llvmlite, which is painful on Android. So: no partitura, no librosa.
• Do it in JS inside a Worker: audio -> chroma + onset strength; MXL notes -> same features; DTW aligns them; then snap to real audio onsets.
• DTW must be multiscale or banded (phone memory). Start near 23 frames per second.
• If accuracy is poor on real songs, log it in Section 4. Claude then decides on a Python fallback.

Features

1. Import: MXL/MusicXML and audio file.
2. Trim: waveform preview, drag start/end, play the cut before sync.
3. Auto sync: builds the timemap, shows progress, can cancel.
4. Onset timeline: waveform + detected onsets + note marks; drag marks to fix; pinch zoom, undo, anchors that re-sync only between them.
5. Camera timeline: zoom and shake only. Keyframes/blocks with start, length, strength, easing.
6. Effects timeline: note glow only. Start, length, color, strength.
7. Look: background color or custom image, sheet color, notation color, glow color, reveal style (fade or appear) and fade time.
8. Project data: export/import timemap and settings as JSON.

Reveal rule (most important)

Every drawn music element must belong to a note or rest, and appears with it. Nothing gets left behind.

Element 	Revealed with
Notehead, stem, flag, dot, accidental, articulation, ledger line 	its own note
Beam, tuplet number 	first note in the group (grows note by note if possible)
Slur, tie, hairpin 	draws from start note to end note
Rest 	its own score time
Dynamics, text, pedal, fingering 	nearest note at same time
Barline, clef, key, time signature 	first note or rest of that measure
• Staff lines are always visible (assumption, user may change).
• A binder module must report every unbound SVG element. Target: 0 unbound.

Data shapes

{
  "version": 1,
  "trim": { "start": 0, "end": 0 },
  "timemap": [ { "noteId": "p1-m1-n1", "scoreBeat": 0, "time": 0, "anchor": false } ],
  "camera": [ { "type": "zoom", "start": 0, "length": 1, "amount": 1.2, "ease": "inOut" } ],
  "effects": [ { "type": "glow", "start": 0, "length": 1, "color": "#66aaff", "strength": 0.8 } ],
  "look": { "bg": "#0b1530", "sheet": "#111d40", "ink": "#e8efff", "reveal": "fade", "fadeMs": 150 }
}

All times are seconds from the trimmed start.

Layout (portrait)

[ tab bar: File | Look | Camera | Effects ]  <- panel floats over sheet
[                                          ]
[              sheet view                  ]
[                                          ]
[ play, time, timeline switcher            ]
[ active timeline: Onsets | Camera | FX    ]

File structure

index.html  README.md  handover.md  .gitignore
css/   base.css  layout.css  panels.css  timeline.css
js/    main.js  state.js
js/io/       importScore.js  importAudio.js  projectJson.js
js/score/    render.js  noteModel.js  bind.js
js/sync/     worker.js  audioFeatures.js  scoreFeatures.js  dtw.js  snap.js
js/play/     transport.js  reveal.js  scroll.js  camera.js  glow.js
js/ui/       tabs.js  trim.js  lookPanel.js
js/timeline/ core.js  onsets.js  cameraTrack.js  fxTrack.js
vendor/      pinned libraries
tests/       dtw.test.js  noteModel.test.js  sample files (self-made)

3. MILESTONE PLAN

Active: M1 - Scaffold, import, render | Status: PENDING

M1 - Scaffold, import, render

☐ 1.1 index.html, css/base.css, css/layout.css, .gitignore, README.md — portrait layout shell, theme variables.
☐ 1.2 vendor/ — add pinned OSMD and JSZip builds; note versions in README.md.
☐ 1.3 js/state.js, js/main.js — one state object with change events.
☐ 1.4 js/io/importScore.js — open .mxl, .musicxml, .xml; clear error on bad file.
☐ 1.5 js/score/render.js — one continuous horizontal line in SVG.
☐ 1.6 js/score/noteModel.js, tests/noteModel.test.js — note list with id, pitch, beat, length, hand; handle ties, chords, grace notes, repeats, tempo changes.
• Done when: a real MXL opens on the phone and renders; tests pass with node --test.

M2 - Reveal binding (do before sync polish)

☐ 2.1 js/score/bind.js — map every SVG element to a note id per the Reveal rule; report unbound.
☐ 2.2 js/play/reveal.js — show/hide by score time, fade or appear, correct after seeking back.
☐ 2.3 js/play/scroll.js, js/play/transport.js — smooth scroll; play with a fake steady tempo.
• Done when: 0 unbound on 3 test scores (beams, slurs, ties, tuplets, two hands).

M3 - Audio, trim, auto sync

☐ 3.1 js/io/importAudio.js, js/ui/trim.js — decode, waveform, cut handles, preview cut.
☐ 3.2 js/sync/audioFeatures.js, js/sync/scoreFeatures.js — chroma + onset features.
☐ 3.3 js/sync/dtw.js, tests/dtw.test.js — multiscale DTW, tested on known warps.
☐ 3.4 js/sync/snap.js, js/sync/worker.js — onset snap, progress, cancel.
☐ 3.5 js/play/transport.js — audio clock drives reveal and scroll.
• Done when: a 3-5 min piano song syncs on the phone without a crash. Log run time and worst drift.

M4 - Onset timeline

☐ 4.1 js/timeline/core.js, css/timeline.css — canvas, pan, pinch zoom, playhead.
☐ 4.2 js/timeline/onsets.js — onsets and note marks, drag, undo, anchors, re-sync between anchors.
☐ 4.3 js/io/projectJson.js — export/import with version check.
• Done when: a wrong note can be fixed by touch and stays fixed after reload from JSON.

M5 - Camera, effects, look

☐ 5.1 js/timeline/cameraTrack.js, js/play/camera.js — zoom and shake with easing; no snap back between blocks.
☐ 5.2 js/timeline/fxTrack.js, js/play/glow.js — note glow.
☐ 5.3 js/ui/tabs.js, js/ui/lookPanel.js, css/panels.css — floating panels, colors, custom background.
• Done when: preview runs smooth on the phone with all three active.

4. EXECUTION LOG & AUDIT NOTES

• Completed: None yet.
• Modified Files: None yet.
• Sync results: None yet.
• Blockers / Notes for Claude: None yet.
