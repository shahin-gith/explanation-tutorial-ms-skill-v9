---
name: explanation-tutorial-ms-skill-v9
description: Explanation Tutorial MS Skill V9 v1.3.1 (formerly Motion Graphics MS V13) — vertical chapter-card explainer, heading + centre animation only. LIGHT (lite) pastel background rotating per chapter — soft cream, lite mint, lite sky, lite peach; never dark/saturated (Shahin, 19 Dec 2026 13:42 SGT), subtle dynamic motion: slow drifting soft shapes/dot grid/glow, two-line Bengali headline with accent line stays at top, ONE centre item/subject at a time appearing slowly and smoothly on its naming word (previous item fades/shrinks out before the next), small AI tag in one corner. NO subtitle, NO brand/Explain MS text, no kicker/source pill/counter/progress. Use for money/system/history "how it really works" explainers told one step at a time. Distinct from V12, V10, V11, V1, V7/V8.
---

# Explanation Tutorial MS Skill V9 — Chapter-Card Explainer (Vertical)

> Formerly **Motion Graphics MS V13** — renamed by Shahin, 19 Dec 2026 13:52 SGT (v4 example approved "perfect").

## Quick start
- **Inputs:** topic, verified facts with source, approved Bengali script split into chapters, voice (Bengali TTS or supplied), channel/page name.
- **Output:** 1080×1920 vertical MP4, 30 fps, Bengali voice, headline ≥88px at top + one centre animation item at a time. **No subtitle. No brand text.** Small "AI" tag in one corner only.
- **Run order:** topic → script approval → chapter/element list shown → render → frame-check → show → upload only with permission. Never render unseen, never upload without permission.
- **Example:** `examples/explanation-tutorial-ms-skill-v9-example-20s-v4.mp4` (17.9s, QR payment 3 steps, each step a fully animated process: phone moves to QR, scan frame locks + scan line sweeps, data dots travel phone→bank → amount types in, keypad presses, PIN dots fill one by one, verify check → money packet travels bank→shop, check draws itself, receipt prints; heading only, no subtitle/brand, AI corner tag).

## 1. Purpose & scope
Explains a hidden system (money, banking, networks, institutions, history of a thing) as a sequence of light flat chapters. Each chapter is one idea on one lite pastel colour; the middle visual module builds up as the voice names each element, so the viewer watches the system assemble. Solves: single-palette UI cards feel flat over 1–3 minutes and cannot carry hook → myth → origin → steps → money → CTA in one recognisable system.
- **In scope:** how money/payment/banking works, how an institution/network/system works, origin/history of a product or system, myth-busting explainers, step-by-step processes, "where does the money go" topics. Vertical Reels/shorts and vertical big videos (1–3 min).
- **Out of scope:** map/route geography (V10), inside-a-machine 3D (V11), city/infrastructure documentary with 3D street (V12), AI-tool listicles (V3/V5), presenter videos (V4), horizontal videos (ask Shahin first), Islamic topics needing V1/V2 subtitle routing (channel rule wins).

## 2. Fixed vs variable
| Fixed every run | Variable per topic |
|---|---|
| 1080×1920, 30 fps, vertical | Topic, facts, hero number |
| Chapter structure: hook (question + number) → myth or problem → origin/how → steps → money/result → CTA; one idea per chapter | Chapter count (5–9), which chapters the topic needs |
| **LIGHT (lite) background only** (Shahin, 19 Dec 2026 13:42 SGT): soft cream #FFF6E8 → lite mint #E2F6EC → lite sky #E3F0FF → lite peach #FFE9DC rotating per chapter/step with smooth crossfade, never dark, never saturated/bold, never same colour two chapters in a row. Subtle dynamic background motion: slow drifting soft white shapes, faint dot grid, soft glow — background alive but never competing with centre animation. Heading/elements dark navy/teal/green/orange for contrast on light | Exact lite shade within the family, starting colour |
| **Only heading text + centre animation on screen.** No brand/"Explain MS" text, no page name, no chapter counter, no progress line, no end-card. Small "AI" tag in one corner only (top-right default) | Corner choice if Shahin asks |
| No kicker pill, no source pill on screen (source in caption only, never spoken) | Source wording for caption |
| Two-line Bengali headline centred at top ≥88px Baloo Da 2, stays for the whole video, one line/word accent-coloured teal/green/orange on the light background; heading dark navy, readable | Headline words; hook ≤10s, shocking number/question first frame where honest |
| **Centre animation = PROCESS animation, not static cards** (Shahin, 19 Dec 2026 13:37 SGT): each step must visibly show what is happening and what comes from what — elements move, transform and flow into the next state on the voice's naming word (e.g. phone moves toward QR → scan frame locks → scan line sweeps → data dots travel phone→bank; amount types digit by digit with keypad presses → PIN dots fill one by one → verify check draws; money packet travels bank→shop along a drawn path → check draws itself → receipt prints out). A step that only fades/pops in as a finished card is a defect. ONE subject focus at a time, slow smooth continuous motion, previous subject flows/fades out before the next focus — never show 2–3 topics together. Step-number badge allowed | Which process per spoken point, element design (code-drawn exact subject preferred) |
| Source in caption only | — |
| **NO subtitle anywhere** (Shahin, 19 Dec 2026 13:34 SGT) — voice + heading + centre animation carry the video | Script lines |
| Visual = literal spoken subject in every frame; no visual/module repeated across chapters (change module, angle or state) | Element per chapter |
| Fade+rise ease-out entrances, stagger on naming word; smooth crossfade between chapters; normal speed voice/motion | Timing per line |
| Soft copyright-free music at half volume (no music for Islamic topics); small "AI" text + platform AI label | Voice, music track |
| Approval gates: topic → script → elements → render → show → upload permission | — |

Conflicts with a fixed element are raised with Shahin, never silently drifted from.

## 3. Steps (each output feeds the next)
1. **Verify facts.** Every number/year/mechanism from a trusted source; unverifiable = leave out and say so. Output: fact list with source for the source pill.
2. **Script by chapter.** 5–9 chapters, one idea each, hook first frame with honest number/question, conclusion + CTA at end, plain Bengali, no jargon. Mark the naming word that triggers each element. Output: chapter table (kicker / headline / line / module / elements). **Gate: Shahin approves script.**
3. **Element list.** State module and elements per chapter, photo plates (stock/generated) before building; Shahin may add elements. **Gate: elements approved.**
4. **Voice + timing.** Bengali TTS per chapter line (`/opt/hatch/bin/tts speak --language bn`), measure each file, `silencedetect` check; chapter duration = voice + ~0.25s. Output: durations driving the render.
5. **Build process animation per step.** Rotate LIGHT pastel background cream→mint→sky→peach (smooth crossfade, subtle drifting shapes/dot grid); headline at top stays; small AI tag one corner. For each spoken point, storyboard the process chain first (subject → action → result: what moves, what it transforms into, where it travels) and animate every link continuously on its naming word — travel along a drawn path/arrow, typing/filling one by one, scan sweep, check drawing itself, printing/growing. Never a static card fade-in. One subject focus at a time; previous flows/fades out before the next.
6. **Photo cards.** Exact subject only, framed with caption strip + corner tag; red sticker only for a real warning/number, never over a face. Mismatched subject = replace that frame only.
7. **Text.** Heading only, ≥88px. No subtitle, no brand/kicker/source/counter text. Numbers inside the centre item (amount, step badge) ≥36px, hero number ≥90px. Bengali fonts from `~/workspace/fonts/` (Baloo Da 2 / Noto Sans Bengali), Poppins for AI tag/numbers; measure every text inside its box; Bengali font tofus ✕/✓/emoji — draw those with shapes.
8. **Render + frame-check.** PIL/FFmpeg frames at 30 fps, crossfade chapters, mux voice + music half volume, loudnorm I=-16 TP=-1.5. Extract a motion strip (fps=1 tile) plus one frame per chapter: subject matches spoken line, elements present, text inside frame/safe zone, colour rotated, no repeated visual, normal speed. Fix broken frames only, new versioned filename.
9. **Show, then upload only with permission.** Thumbnail generated with the video and uploaded after upload; AI label on; caption short, hashtags at end, source small in caption; SEO keywords from Google Trends where channel rule applies.

## 4. Do's & Don'ts
**Do:** hook with number/question; rotate light (lite) pastel colours with subtle dynamic background motion; animate the full process step by step (move → transform → travel → result) matched to voice, one subject focus at a time, next step only when voice says next; heading stays; AI tag small in one corner; big heading; literal visual-voice match; verify every year/number.
**Don't:** static card/step fade-in with no process motion (steps just appearing one after another); subtitle of any kind; brand/"Explain MS"/page/kicker/source/counter/progress text; showing multiple topics/items together or keeping earlier items visible; fast/pop-in motion; copy reference content, footage, text or branding; full-bleed 3D scene (V12) or map route (V10); dark/saturated background, or same background two chapters running; repeat the same photo/module; invented facts/years/maps; mismatched photo subject; copyrighted plates/music; end-card; slow voice; render or upload without permission.

## 5. No guessing
- Reference unknowns (reel 2363835981081759 analysis, 18 Dec 2026): exact font, easing, voice and music unknown — defaults Baloo Da 2 / Noto Sans Bengali / Poppins, fade+rise ease-out, Bengali TTS, soft copyright-free music; marked as assumptions wherever used.
- Unclear fact, year or mechanism → one concrete question to Shahin + proposed default; never invent.
- Photo plate that does not look like the exact subject → regenerate or code-draw; never ship near-enough.
- Horizontal version, realistic render, or music on an Islamic topic → ask first.

## 6. Prompt template
```
Topic: <how X really works> | Channel: <page name> | Length: <target>
Verified facts (with source): <number/year/mechanism list>
Chapters (headline stays | Bengali line | ONE centre item | naming word):
Heading: <question + number, stays whole video>
1. <line> | <process chain 1: subject moves → action → travels to result> | <naming words>
2. <line> | <process chain 2: types/fills one by one → verify> | <naming words>
3. <line> | <process chain 3: packet travels → check draws → receipt prints> | <naming words>
... one item per spoken point, conclusion on last item
Style: Explanation Tutorial MS Skill V9 v1.3.1 (formerly Motion Graphics MS V13) — heading at top only, centre PROCESS animation per step — elements move/transform/flow into next state on naming word, never static card fade-in, one subject focus at a time, rotating LIGHT (lite) pastel colours cream/mint/sky/peach, never dark/saturated, small AI tag one corner, NO subtitle, NO brand/kicker/source/counter text.
Gates: script approval → elements → render → frame-check → show → upload permission.
```

## Checklist
- [ ] Facts verified, source noted; hook ≤10s; conclusion + CTA at end
- [ ] Script approved; chapter table with naming-word triggers
- [ ] Elements/modules stated and approved before building
- [ ] Voice per chapter, durations measured (silencedetect checked)
- [ ] Background is LIGHT (lite pastel cream/mint/sky/peach), rotates, never dark/saturated, never repeats back-to-back; subtle drifting background motion
- [ ] Every chapter: distinct module/visual, literal subject match
- [ ] Heading ≥88px only text; NO subtitle/brand/kicker/source/counter; AI tag small one corner
- [ ] Each step is a fully animated process (what comes from what is visible: move/transform/travel/type/fill/draw/print), not a static card appearing; one subject focus at a time; motion slow/smooth, voice-matched
- [ ] Motion strip frame-check (fps=1 tile): every second shows a different stage of the process, no frozen card
- [ ] Frame-check contact sheet passed; normal speed
- [ ] Shown to Shahin; upload only with permission, thumbnail ready
