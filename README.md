# ClipZylo Public Clipper

A completely free, browser-based video clipper anyone can use. No sign-up,
no server, no uploads: your video is processed entirely on your own device
and never leaves it.

## Features

- Drag-and-drop your own video file (MP4/WebM/MOV where your browser supports it)
- Trim the best moment with start/end sliders and 15/25/30/60s presets
- Loop preview and a loudest-moment suggestion
- 9:16, 1:1 and 16:9 output with crop pan and zoom
- Large bold uppercase word-group captions with glowing keyword colors
  (wrap a keyword in *stars*)
- Hook title for the first 2 seconds
- Punch zoom, flash and progress bar effects
- Real export with original audio (MP4 where the browser supports recording
  it, otherwise WebM), with progress and download
- Title, description and hashtag helper with copy buttons

## Honest limits

- Works best on desktop Chrome/Edge; large files can be slow or hit browser
  memory limits, especially on mobile.
- No YouTube-link downloading: use video files you own or have rights to.
- Export quality and format depend on your device and browser.

## Run it

Open `index.html` in a browser, or host this folder on any static host
(GitHub Pages, Cloudflare Pages). It is a single self-contained HTML file
with no external requests, so hosting it costs nothing.

Made for the ClipZylo community.

## V2 Phase 1 (2026-12-26)

- AI auto-captions with Whisper running in your browser (Tiny/Base,
  English/Urdu/Hindi, word-timed, SRT/VTT download)
- AI best-clips finder with 0-100 virality score and reasons
- Silence removal respected by preview and export
- 12 caption style presets, thumbnail maker (720p + vertical PNG)
- AI assistant: local hook/title generators, optional your own free
  Gemini API key (stored only in your browser)
- Audio polish: loudness normalize, music ducking, built-in SFX
- Project autosave + JSON export/import

Phase 2 planned: face-tracking crop, background blur/replace, AI voiceover.

## Caption Pack (2026-12-26)

- 180 caption styles: 36 Trending Viral + Karaoke, Bold, Neon/Glow,
  Minimal, News, Gaming, Motivation, Podcast, Urdu/RTL, Retro, Luxury,
  Kids/Fun, Horror, Sports
- Searchable gallery, favorites, random style, keyword auto-color,
  emoji toggle, safe-zone guides, 8 caption animations
- Hook/thumbnail style presets, effects sliders, quality check panel

## Free AI Video Clipper — Auto Captions, Viral Shorts Maker, No Watermark

**Live tool: https://abdulhadi30211.github.io/clipzylo-public-clipper/**

Turn long videos into viral YouTube Shorts, TikTok and Instagram Reels —
100% free, no sign-up, no watermark, no credits. Your video never leaves
your device.

Features: Whisper AI auto captions (English, Urdu, Hindi), 180 caption
styles (36 trending viral), AI best clips with virality score, prompt-to-clip,
silence and filler removal, text-based editing, B-roll overlay, brand kit,
split/blurred/gameplay layouts, caption translation, thumbnail maker,
hashtag generator, posting planner, SRT/VTT import and export.

A free OpusClip alternative, Vizard alternative and Submagic alternative
for podcasters, gamers, Urdu news creators and motivation channels.

## Phase 2 (2026-12-26)

Face-tracking auto-reframe, background blur/replace/remove, Kokoro AI
voiceover, audio denoise + EQ + voice effects, 18 filters/LUTs with color
sliders, one-tap template packs (Viral, Podcast, Urdu News, Gaming,
Motivation, Lecture), face-safe captions. Models download lazily on tap.

## Phase 3 (2026-12-26)

Autopilot "Make Best Clip" applies the best recommended settings itself
(STOP/undo/edit anytime), Batch Factory with ZIP, Fast MP4 export
(WebCodecs with fallback), Faceless + Audiogram modes, Teleprompter,
36 hook formulas, Hook Analyzer with auto-fixes, local translation,
English/Roman Urdu UI.

## Phase 4 (2026-12-26)

Sticky nav + Ctrl+K feature search, collapsible sections, first-run tour,
sample demo video, toasts/error recovery, drag-drop anywhere, paste video,
accessibility + performance upgrades, PWA install/offline
(manifest.webmanifest + sw.js + icon.svg), og-image.png, llms.txt.
