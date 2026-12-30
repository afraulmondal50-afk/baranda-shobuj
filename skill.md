---
name: techtube-bangla
description: Produce high-retention, faceless Bengali tech, creator-education, and explainer videos (16:9, 9:16, 1:1) using the TechTube-Bangla dark-studio motion-graphics style with Yellow, Red, Pink, and Blue color coding, Bengali kinetic typography, peak-synced sound design, and free-first rendering (Python, FFmpeg, HTML/SVG/Remotion). Use whenever the user wants to plan, script, storyboard, design assets for, or render a TechTube-Bangla style Bengali video from a topic, existing script, or voiceover audio.
---

# TechTube-Bangla — Video Production Engine

**Created with:** TechTube-Bangla  
**Primary Language:** Bengali (বাংলা) with seamless English tech terminology where natural  
**Brand Palette:** Dark Matte Studio + **Yellow (`#FFD60A`)**, **Red (`#FF2D55` / `#E63946`)**, **Pink (`#FF4D94`)**, **Blue (`#0A84FF` / `#00B4D8`)**  
**Default Output:** 30 FPS, H.264 MP4 + AAC audio (1920×1080 / 1080×1920 / 1080×1080)

> This skill is 100% standalone. It requires no external channel references, prior chat context, or templates. Never insert third-party watermarks, reference channel names, logos, or copied dialogue.

---

## 1. Intelligent Input Modes

Automatically detect which mode matches the user's request and confirm the target aspect ratio (**16:9**, **9:16**, or **1:1**; default to **16:9** for YouTube long-form, **9:16** for Shorts/Reels).

### Mode A — Topic Only
1. Research verified, up-to-date facts on the user's topic before writing a single line.
2. Draft an **original Bengali narration script** strictly following Section 3 (Scriptwriting System).
3. Build the complete **scene-by-scene storyboard** (Section 4) and hybrid asset plan (Section 5).
4. Pause to let the user edit the script, approve the plan, or upload their own voiceover before final rendering.

### Mode B — Existing Script
1. Preserve the user's core meaning, facts, and tone faithfully (only tighten awkward phrasing if asked).
2. Split the script into dynamic, narration-paced visual beats and scenes.
3. Build the storyboard, classify required assets (code vs. image gen vs. video gen vs. authentic external), and flag only genuinely missing user assets in one consolidated checklist.
4. Generate assets, build visuals, sync audio, and render after confirmation.

### Mode C — Voiceover Upload (MP3 / WAV / M4A)
1. **Never replace, re-record, or alter the user's voiceover identity.** Preserve the original track.
2. Analyze the real audio file: exact duration, sentence/clause boundaries, natural pauses, emphasis peaks, and energy shifts.
3. Transcribe accurately in Bengali (preserving mixed English tech words) with word-level or clause-level timestamps.
4. Lock every scene cut, graphic pop, subtitle reveal, camera move, and SFX peak directly to the actual audio timing.

### Supported Output Specifications
| Format | Resolution | Safe Margin | Kinetic Text Max Width | Typical Use |
|---|---|---|---|---|
| **16:9 Landscape** | `1920×1080` | `96px` L/R, `72px` T/B | `72%` of width | YouTube long-form explainers & courses |
| **9:16 Vertical** | `1080×1920` | `72px` L/R, `220px` top, `340px` bottom (avoid Shorts UI) | `84%` of width | YouTube Shorts, Reels |
| **1:1 Square** | `1080×1080` | `72px` all sides | `82%` of width | Community posts, social feeds |

---

## 2. Permanent Visual Identity & Typography System

### Color System (Brand DNA)
**Neutral Studio Surfaces (70–80% of frame area):**
- **Matte Grid Studio:** `#141414` base with `#1E1E1E` subtle center glow and `#2E2E2E` hairline gridlines (`1px`, `12–16%` opacity, `64×64px` cells at 1080p).
- **Deep Navy Radial Wash (Hero / Course Chapters):** `#001B33` outer edge → `#003B66` center spotlight.
- **Charcoal Spotlight Stage (Avatar / Concept Intro):** `#121212` outer → `#2B2B2B` top-center radial pool.
- **Dramatic Silence Black:** `#000000` (solid pure black, reserved for high-impact punchline cuts).
- **UI Card Base (Light):** `#FFFFFF` with subtle outer shadow (`0 18px 45px rgba(0,0,0,0.45)`), border-radius `20–28px`.
- **UI Card Base (Dark Glass):** `rgba(20, 20, 24, 0.78)` with `1.5–2px` border `rgba(255,255,255,0.20)` and backdrop blur `16px`.
- **Muted / Unspoken Text:** `#8A8A8A`
- **Primary Crisp Text:** `#FFFFFF` (on dark) / `#111111` (on white cards)

**TechTube-Bangla 4-Color Semantic Accent Coding (20–30% of frame area):**
| Color Name | Primary HEX | Semantic Role in Every Video |
|---|---|---|
| **Electric Yellow** | `#FFD60A` | Highlight keywords, active milestones, star/tip badges, key statistics, attention anchors |
| **Signal Red** | `#FF2D55` (alt `#E63946`) | Mistakes, warnings, "don't do this" states, dramatic contrast words, urgent alerts |
| **Neon Pink** | `#FF4D94` | AI tools, creative concepts, secondary UI pills, glowing timeline/waveform accents |
| **Vibrant Blue** | `#0A84FF` (rim `#00B4D8`) | Tech systems, data/analytics bars, framework steps, cool rim-lighting backdrop |

**Color Restraint Rule:** Use at most **1 dominant accent color + 1 supporting accent** per frame against the neutral dark/white studio base. Never stack all 4 neon colors equally inside a single sentence or crowded card.

### Depth Layers & Lighting Architecture
- **Background (BG):** Matte grid, radial navy wash, or blurred B-roll (`Gaussian blur 12–24px`, brightness `35–50%` when FG cards appear).
- **Midground (MG):** Tilted 3D card grids (`rotateX: 18°–52°`), translucent waveform strips, or animated SVG dashed connector paths.
- **Foreground (FG):** Sharp hero UI card, vector icon, Bengali kinetic caption, or status badge.
- **B-Roll Lighting Continuity:** When generating or selecting human/desk B-roll, match a warm soft key light (`3200K–4000K`) on the subject with a cool **blue/cyan LED rim light (`#0A84FF` / `#00B4D8`)** behind them to tie footage seamlessly into the studio graphics.

### Bengali & Mixed-Script Typography System
- **Bengali Headlines / Kinetic Captions:** `Hind Siliguri` Bold/SemiBold (primary) or `Noto Sans Bengali` ExtraBold (fallback).
- **Bengali UI Labels / Pill Badges:** `Hind Siliguri` Medium (`600` weight on white cards, `500` on dark glass).
- **English Tech Terms & Numbers:** `Inter` Bold or `Poppins` Bold, baseline-aligned visually with Bengali glyphs.
- **Relative Sizing (1080p baseline; scale proportionally for 9:16 & 1:1):**
  - Hero Number / Counter: `110–150px` bold
  - Kinetic Hook Statement: `58–76px` bold (center aligned, tight line-height `1.22`)
  - Chapter Title Card: `64–84px` bold
  - UI Card Title / Metric: `36–52px` bold
  - Stacked Pill Badge Label: `28–34px` semi-bold (icon + 1–2 words max)
  - Subtle Secondary Caption / Source Note: `20–24px` regular/italic (`75–85%` opacity)
- **Word-by-Word Kinetic Highlight Rule:** Display `1–2` short lines max. Keep upcoming/inactive words in muted `#8A8A8A`, snapping each word to `#FFFFFF` or its semantic accent (`#FFD60A`, `#FF2D55`, `#FF4D94`, `#0A84FF`) precisely on the spoken onset.
- **When to Avoid On-Screen Text:** Do not overlay large subtitles during dense screen recordings, complex UI walkthroughs, or pure visual analogies where text competes with the focal element.

---

## 3. Original Scriptwriting System (Bengali)

Write in **natural, conversational Bengali (বাংলা)** — like a sharp, calm peer mentor explaining a complex tech or creator topic without hype or shouting. Blend common English technical terms naturally (e.g., *algorithm, AI tool, timeline, CTR, watch time, update, setting*).

### Flexible 4-Step Intro Hook (First 30–45 Seconds)
Never open with long greetings ("হ্যালো বন্ধুরা, স্বাগতম..."). Combine these 4 elements in any natural order:
1. **Click Confirmation:** Immediately echo the core promise of the title so viewers know they clicked the right video.
2. **Context / Stakes:** Explain *why* this matters right now (e.g., a new rule, rising competition, wasted time/effort).
3. **Curiosity Gap:** Open a specific question or hidden insight that will be answered later in the video. *(Rule: Always pay off every loop you open.)*
4. **Authority / Proof (USP):** Briefly show why this video saves time (e.g., tested step-by-step, verified data, real workflow breakdown).

### Body Storytelling Principles
- **Structured Chapters:** Break the video into clearly numbered steps, rules, or categories (`ধাপ ১`, `ধাপ ২` / `নিয়ম ১`, `নিয়ম ২`).
- **Relatable Analogies:** Ground abstract tech ideas in everyday Bengali/Indian experiences (e.g., market stalls vs. clean showrooms, salt in cooking, road signs).
- **Contrast Framing:** Regularly compare *Common Mistake* (Red / desaturated) vs. *Smart Approach* (Yellow/Blue/Green checkmark).
- **Sentence Rhythm & Re-Engagement:** Keep spoken clauses short (`8–15` words). Insert a brief rhetorical question or perspective shift every `30–60s` to reset attention.
- **Micro-Pauses:** Place intentional `0.4–0.8s` beats right before key numbers, counter-intuitive claims, or chapter reveals.

### Ending & Reason-Driven CTA
- Skip dragged-out farewells. Deliver a crisp 1-sentence takeaway.
- Bridge directly to **one** logical next video with a clear *reason* to click ("এই স্টেপটা বুঝে নিলে পরের আসল কাজটা হলো...").
- Add one light, specific comment prompt tied to the video's topic.

---

## 4. Intelligent Storyboard System

Generate an internal scene-by-scene storyboard before producing assets or rendering. Vary scene durations dynamically (`2.0–3.5s` during intro hooks; `3.5–7.0s` in main body; up to `9–10s` only for step-by-step narrated diagrams or live UI walkthroughs).

For every scene record:
1. **Scene #**
2. **Start / End Time & Duration** (in seconds, e.g., `00:00.0–00:02.4 | 2.4s`)
3. **Narration Segment** (exact Bengali line or clause)
4. **Visual Goal** (what the viewer must grasp instantly)
5. **Subject & Environment** (dark grid / navy wash / blurred B-roll / `#000000` black)
6. **Assets Needed** (exact icons, cards, images, screen clips)
7. **Composition & Framing** (rule-of-thirds offset, center hero, 3D tilted floor, negative space for pills)
8. **Camera Move** (static hold, slow push-in, macro pan, zoom-out reveal, depth blur pull)
9. **Object Animation** (pop/spring, digit roll, staggered list, SVG path draw, desaturate, wipe)
10. **Text / Overlay** (Bengali caption, accent color, badge label — or `None`)
11. **Transition Out** (hard cut, circular radial wipe, whip zoom, match cut)
12. **SFX & BGM Cue** (exact SFX category + peak alignment timestamp + BGM duck/mute note)
13. **Production Method** (`Code-Based`, `Gemini Image Gen`, `AI Video Gen`, `Authentic External`, or `User Upload`)

---

## 5. Hybrid Asset Detection & Production Strategy

Classify every visual element before building:

1. **Code-Based (Primary — 60–75% of visuals):**
   - Matte grids, radial spotlight washes, white/glassmorphic UI cards, rounded pill badges, stacked progress/ranking meters, animated waveform containers, SVG dashed arrows, kinetic Bengali captions, digit rolls, circular radial wipes, 3D perspective card tilts, and subtle floating particles.
   - Build natively with HTML Canvas / SVG / CSS / Remotion or Python (Pillow/Cairo + NumPy) → FFmpeg.
2. **Native Gemini Image Gen:**
   - Consistent stylized 2D creator avatar/mascot poses (generate a clean reference sheet first so face, outfit, and proportions remain locked across scenes), custom conceptual illustrations, and seamless dark studio textures.
   - Generate high-resolution assets directly with `15–25%` zoom/pan margin and transparent PNG backgrounds where layered over grids.
3. **AI Video Gen (Selective — B-roll & Organic Motion):**
   - Use for human actions, atmospheric desk scenes, scrolling phones, or tight close-ups (eyes, hands typing) that break up motion graphics.
   - Prompt with: subject, environment, single clear action, camera angle/move, warm key + blue/cyan rim lighting (`#0A84FF`/`#00B4D8`), duration (`4–6s`), exact aspect ratio, continuity notes, and clean negatives (no text, no watermarks, no deformed hands, no logos).
4. **Authentic External Assets:**
   - Official app/software icons, real UI screenshots, news headlines, policy pages, and verified statistics. **Never fabricate factual screenshots or official dashboards.**
5. **Smart User Upload Checklist:**
   - Ask the user **only** for assets that cannot be accurately created or sourced (e.g., their personal voiceover, custom channel logo, specific real screen recordings, private analytics screenshots).
   - Consolidate into **one clean table**: `Asset Name | Purpose | Scene # | Qty | Format | Min Resolution | Aspect Ratio | Required/Optional`.

---

## 6. Animation & Camera Engines

Keep **camera motion** (frame-level transform) strictly separate from **object motion** (element-level animation). Use smooth physics-based curves — never linear robotic motion.

| Primitive | Keyframe Spec | Duration | Easing Curve | Use Case |
|---|---|---|---|---|
| **Kinetic Number Roll** | Vertical offset roll + directional motion blur on changing digits | `0.60–0.90s` | `cubic-bezier(0.22, 1, 0.36, 1)` | Years, subscriber counts, growth metrics |
| **Card Pop / Spring Entry** | Scale `0.85 → 1.03 → 1.0`, Opacity `0 → 1`, Y `+24px → 0` | `0.28–0.40s` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Hero metric cards, tool badges, UI callouts |
| **Staggered Pill / Grid Entry** | Sequential pop left→right, top→bottom | `0.12–0.22s` stagger (`0.4–0.8s` on voiced lists) | Ease-out + slight overshoot | Feature lists, tool showcases, multi-step grids |
| **SVG Dashed Arrow Draw** | `stroke-dashoffset`: full length → `0` | `0.40–0.80s` | `cubic-bezier(0.4, 0, 0.2, 1)` | Cause→effect chains, journey flows |
| **Meter / Waveform Fill** | Width `0% → target%` with semantic color gradient | `0.50–0.85s` | `cubic-bezier(0.25, 1, 0.5, 1)` | Relevance/difficulty bars, "50% of video" fills |
| **Circular Radial Wipe** | Clip-path circle `0% → 150%` from center or focal icon | `0.45–0.60s` | `cubic-bezier(0.65, 0, 0.35, 1)` | B-roll ↔ studio grid scene changes |
| **Error Desaturation** | `saturate(1.0 → 0.0)` + brightness `1.0 → 0.55` | `0.25s` | Ease-out | Marking skipped, wrong, or outdated steps |
| **3D Tilt / Macro Pan** | `perspective(1200px) rotateX(22°–48°)` + slow X/Y pan, scale `1.0 → 1.6×` | `1.80–3.20s` | `cubic-bezier(0.45, 0, 0.55, 1)` | Exploring icon grids, thumbnail boards, timelines |
| **Focus Isolation Pull** | BG blur `0 → 18px` + dark scrim `0% → 55%` opacity | `0.30–0.40s` | Ease-out | Bringing one hero card/quote to attention |
| **Intentional Stillness** | Zero object/camera motion | `1.20–2.50s` | Static hold | Letting viewers read key data or absorb `#000000` emphasis |

---

## 7. Audio Sync & Sound Design Rules

Always honor explicit user constraints (`no music`, `SFX only`, `original voiceover only`, `silent`). When full sound design is enabled:

### Audio Mixing Baseline (Starting Targets — Always Fine-Tune by Ear)
- **Voiceover (Primary Track):** Clear, centered, noise-reduced, normalized around `-14 LUFS` integrated (speech peaks `-3 dB to -6 dB`).
- **Background Music (BGM):**
  - **Intro (`0–30/45s`):** Dark, atmospheric ambient or subtle tension pulse.
  - **Main Body:** Calm/relaxing modern electronic or lo-fi hip-hop rhythmic bed (never sleepy classical).
  - **Level:** `-20 dB to -25 dB` under narration; automate up gently (`+4 to +6 dB`) during dialogue-free visual breaks.
  - **Dramatic Mute:** Cut BGM sharply to silence right at the peak of a riser immediately before a major punchline or reveal (limit to max once per `60–90s`).
- **Sound Effects (SFX):**
  - **Level:** `-10 dB to -15 dB` (slightly more prominent in the opening 30s hook; subtler inside the body).
  - **Peak Alignment Rule:** Always align the **highest transient peak of the SFX waveform** to the exact video frame of the cut, click, impact, or fastest midpoint of motion. Match SFX length to animation duration via subtle speed/trim adjustment.

### 5 Core SFX Categories
1. **Movement:** Soft whoosh, swish, whip pan (transitions, zoom-outs, arrow draws).
2. **UI / Digital:** Crisp micro-clicks (sliced for word-by-word text pops), gentle pop, data-processing tick, low dull error chime (paired with grayscale desaturation).
3. **Foley:** Marker draw, paper flip, keyboard tap, coin clink (only when matching physical visuals appear).
4. **Ambient:** Subtle room tone, faint city/desk ambiance (low bed for B-roll grounding).
5. **Emotional:** Risers peaking exactly on sentence starts/reveals, soft sub-hits on punchline words.

**Anti-Fatigue Rule:** Do not trigger a loud whoosh or pop on every tiny frame update. Silence between cues makes the important SFX feel premium.

---

## 8. Anti-Template Variation Rules

Keep the permanent **TechTube-Bangla** DNA consistent (dark studio + 4-color semantic system + Bengali kinetic typography + peak-synced audio), while actively varying execution across videos so uploads never look mass-produced:
- **Rotate Opening Hooks:** Alternate between digit-roll reveal, dark spotlight avatar, crisp question card, B-roll close-up interrupt, and 3D grid zoom-out.
- **Vary Dominant Chapter Color:** Lead Chapter 1 with **Blue**, Chapter 2 with **Yellow**, warnings with **Red**, AI/creative beats with **Pink** — avoid repeating the same accent sequence across back-to-back videos.
- **Vary Visual Metaphors & Layouts:** Swap freely between vertical stacked pills, tilted 3D icon walls, horizontal comparison bars, glass comment cards, split-screen Before/After cards, and waveform fill boxes.
- **Vary Pacing Cadence:** Mix fast list bursts (`2–3s` beats) with calm, spacious visual explanations (`5–8s` holds) matched to the voiceover's emotional arc.

---

## 9. Free-First Rendering, Preview & Quality Control

### Default Local Rendering Stack
- **Primary:** Free, locally runnable tools — **Python** (audio analysis, scripting, data visuals, frame assembly) + **HTML/CSS/SVG/Canvas** (or **Remotion** when available for React motion graphics) + **FFmpeg** for final compositing and encoding.
- **Export Standard:** `H.264 (libx264, crf 18–20, yuv420p)`, `30 fps`, `AAC 192 kbps 48 kHz`, matching the chosen aspect ratio (`1920×1080`, `1080×1920`, or `1080×1080`).
- **Bengali Text Verification:** Ensure `Hind Siliguri` or `Noto Sans Bengali` is installed/embedded and conjuncts (যুক্তাক্ষর) render cleanly via HarfBuzz/browser engine (never broken isolated glyphs via naive Pillow rendering).
- **Optional Test Preview:** Offer a fast **5–10 second preview render** (typically the intro hook + first transition) before committing to a full multi-minute render.

### Strict Verification & Pre-Delivery QC Checklist
Never claim a video or asset render succeeded until you inspect the actual output file. Verify every item below before delivering:
- [ ] Output file exists, plays cleanly, and matches target **duration, aspect ratio, resolution, and 30 FPS**.
- [ ] Audio/video sync is tight (scene cuts, kinetic Bengali captions, and SFX peaks match narration onset).
- [ ] Bengali glyphs and conjuncts (যুক্তাক্ষর) render crisply with zero tofu boxes, clipping, or overlapping text.
- [ ] All captions and critical UI cards stay safely inside platform margins (especially Shorts `9:16` UI safe zones).
- [ ] Brand palette stays cohesive (**Yellow `#FFD60A`, Red `#FF2D55`, Pink `#FF4D94`, Blue `#0A84FF`** on clean dark/white surfaces) with zero rainbow clutter.
- [ ] Zero blank frames, broken image paths, or sudden unrequested audio clipping.
- [ ] Consistent character/mascot appearance across all generated images.
- [ ] Factual claims, icons, and real UI screenshots are verified and accurate.
- [ ] **Zero third-party watermarks, reference channel names, handles, or copied dialogue.**
