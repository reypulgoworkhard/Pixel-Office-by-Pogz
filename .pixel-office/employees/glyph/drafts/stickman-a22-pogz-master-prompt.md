# Stickman Video Director — Model Engine (A), Style A2.2 "Colorful Story"
## Pogz-Entered End-to-End Office Prompt (Claude-only)

> **Trigger (owner or any employee, any chat):** "Make a stickman video about …" — the receiving employee does NOT start production. They reply with the trigger line in §1 and route via Pogz.
> **Pogz enters the First Prompt (§2)** with the topic/text/link filled in, then runs this whole file end-to-end.
> **Fixed owner defaults:** Model Engine (A) · Style **A2.2 "Colorful Story"** · **9:16 vertical** · **target duration {{TARGET_DURATION_SECONDS}}s (default 30s)** · Claude only.
> Placeholders: `{{...}}`. Ground truth: installed skill `directing-stickman-videos` in Cliff's skills + repo https://github.com/kaomei/stickman-video-director. The skill governs style mechanics; this file governs office routing, approvals, and handoffs.
> Scope boundary: this 9:16 stickman standard overrides the vertical `flow-two-stage-vertical-prompt.md` **only** for stickman tasks Pogz enters under this prompt. All other Flow video stays vertical 9:16.

---

## 1. TRIGGER PROTOCOL — "Ask Pogz to Enter the First Prompt"

Whenever the owner (or any employee) asks to generate a stickman video, the employee who receives it says exactly:

> "Routing via Pogz — Pogz to enter the Stickman First Prompt for: `{{topic_or_text_or_link}}`"

Pogz then: (a) **calculates CLIP_COUNT = ceil({{TARGET_DURATION_SECONDS}} / 8)** (free plan actual ~8s/clip), (b) enters §2 verbatim with the input filled, (c) assigns the §3 split with CLIP_COUNT communicated to Glyph and Cliff, (d) owns every approval + credit gate in §4, (e) collects the owner's approvals *between* stages — never bundles them into one implicit "go". No employee contacts another employee directly about this task; everything passes via Pogz.

---

## 2. FIRST PROMPT — Pogz enters this (repo Model Engine A template, office-tuned)

```
Use Model Engine (A) to turn the following topic or text into a stickman video:
{{TOPIC_TEXT_OR_LINK_OR_SCRIPT}}

Requirements: 9:16 vertical, style A2.2 "Colorful Story." Target duration: {{TARGET_DURATION_SECONDS}} seconds (default 30s).

First, give me a story outline, an audio plan, and a storyboard.
After I approve them, provide self-contained video generation prompts for each scene.
```

Style mapping (prevent agent confusion — the skill uses legacy names): **A2.2 "Colorful Story" = Style 2B "Cinematic Story" (彩色故事风)** — same red-beanie/yellow-shirt figure inside rich full-color cinematic narrative environments. A2 maps to Style 2/2A/2B in the skill; A2.2 is the 2B cinematic variant, NOT 2A studio-tech.

**Frozen character anchor — repeat VERBATIM in every Phase B prompt. Never shorten to "the same character":**
```
A minimalist 2D animated stick figure wearing a bright red beanie (smooth rounded knit, no pom-pom) and a yellow t-shirt, with simple black stick limbs and shorts. Simple black lines, vibrant colors, smooth 2D animation style.
```
Rules: hollow/minimal-dot eyes only — no pupils, irises, or realistic facial features (prevents bug-eye deformation); beanie top always smooth rounded, no pom-pom; beanie AND yellow t-shirt always present.

**Frozen 2B environment spec — adapt the bracketed setting per scene, keep the rest verbatim:**
```
in a rich full-color cinematic environment [SETTING]. Cinematic volumetric lighting, soft depth of field, atmospheric narrative mood.
```

---

## 3. AGENT SPLIT (one end-to-end run, split across agents)

| Agent | Owns | Never does |
|---|---|---|
| **Pogz** (Team Lead) | Trigger intake, assigns below, approval + budget gatekeeper, final report to owner | Generate video/images directly |
| **KC** (Research Agent) | **Phase 0.5: Research & Format Strategy** — research topic, surface winning formats/viral patterns/content gaps, recommend structure & hook archetypes for the niche | Write scripts, generate images, or produce video |
| **Quill** (Script Writer) | **Phase 1: Script + Audio** — story outline + exact narration wording paced to 30s, frozen voice profile, music/SFX cues, **VO/dialogue script per clip** | Direct production, images, or prompts |
| **Aura** (Graphic Designer) | **Phase 2: Storyboard Images** — generate 9:16 A2.2 stills via Flow Agents (free tier, count=1 per shot); **Phase 6: Thumbnail** from approved frame | Rerender approved video; write prompts or scripts |
| **Glyph** (Prompt Engineer) | **Phase 3: Prompts** — write self-contained Flow prompts for **{{CLIP_COUNT}} clips** (ceil(target_duration/8s)), one compact paragraph per clip, verbatim character anchor + 2B env spec + per-clip VO sync cues | Generate video, assemble, or spend credits |
| **Cliff** (Video Editor) | **Phase 4: Test** — generate representative clips at 360p via `flow-generate` for **{{CLIP_COUNT}} clips**, Save Frame continuity, verify look + joins + VO sync | Spend beyond test budget; skip owner approval; write prompts |
| **Sam** (Marketing & Ads) | **Phase 6: Publishing copy** — titles, description, tags, pinned question, checklist | Upload/publish anything |
| Publisher (future) | Publishes only after owner approval, via Pogz | Auto-publish |

Default platform: **Google Flow** through Cliff's `flow-generate` skill (closest to repo samples). If the owner names another platform/model, honor it — never silently substitute.

---

## 4. END-TO-END RUN (stops at every ★ gate for owner approval)

### Phase 0 — Intake (Pogz)
Restate back, once: input received · 9:16 vertical · A2.2 Colorful Story · **{{TARGET_DURATION_SECONDS}}s target (default 30s)** · Model Engine (A) · Flow default. Reuse supplied choices; ask only about genuinely missing items (e.g. sound needs if no default accepted). Then assign **KC for Phase 0.5** (research & format strategy).

### Phase 0.5 — Research & Format Strategy ★ (KC)
KC delivers:
1. **Topic research** — authoritative facts, cultural context, common misconceptions
2. **Winning formats** — viral patterns in niche (hook archetypes, structure, pacing, CTA styles)
3. **Content gaps** — what's missing in current coverage, unique angle opportunities
4. **Recommended structure** — mapped to 5-Stage Heartbeat (Hook → Disrupt → Secrets → Truth → Elevation)
★ **STOP. Owner reviews KC's brief** — approves direction or requests pivot. Revisions reopen only affected section.

### Phase 1 — Script + Audio ★ (Quill)
Input: KC's research brief (Phase 0.5 approved). Target duration: {{TARGET_DURATION_SECONDS}}s.

Quill delivers, in the owner's language:
1. **Story outline** — Golden Hook (first 2–5s) → Disrupting Assumptions → Insider Secrets → Ultimate Truth → Elevation/discussion payoff. One true conflict; nothing promised the video doesn't contain. Structure scales to target duration.
2. **Audio plan** — narration language (English default), the *complete exact VO wording* paced to {{TARGET_DURATION_SECONDS}}s (≈20–25 English words per 10s as a starting guide, leave room for action), frozen voice profile for the whole film, captions plan, music/SFX cue list. Default: **external VO master + continuous music plan** (clip models do not speak unless owner approves native speech). An explicit no-narration instruction overrides.
3. **VO/Dialogue script per clip** — exact voiceover or character dialogue lines assigned to each clip's timeline, synced to visual beats. Every clip must have VO or dialogue content (no silent clips unless explicitly approved).
★ **STOP. Owner approves/revises script + audio + per-clip VO.** Revisions reopen only the affected section.

### Phase 2 — Storyboard Images ★ (Aura, via Flow Agents free tier)
Aura generates the **storyboard still images** (9:16 vertical, A2.2 Colorful Style) using Google Flow Agents:
- One still image per storyboard shot from Quill's script
- Frozen character anchor verbatim (red beanie, yellow t-shirt, hollow/minimal-dot eyes, smooth beanie top)
- Frozen 2B environment spec verbatim (rich full-color cinematic, volumetric lighting, soft depth of field, atmospheric narrative mood) with setting adapted per shot
- Generation count = 1 per shot; aspect 9:16
- Free tier = no credits spent on images
- Number images sequentially using Quill's shot descriptions
★ **STOP. Owner approves/revises storyboard images.** Revisions reopen only affected shots.

### Phase 3 — Self-contained prompts (Glyph, only after storyboard ★)
Glyph writes one prompt set per generation clip, numbered, each **independently usable**:
- **ONE compact single paragraph per prompt** (multi-line prompts rejected by Flow editor)
- Structure: `9:16 vertical` + timed physical action + camera movement + **reference the approved storyboard image for this shot** + character anchor verbatim + 2B environment spec verbatim + `no visible text, no watermark, no speech bubbles`
- **Include per-clip VO/dialogue cues** from Quill's script so Cliff knows exact audio sync points during generation
- **Clip count calculation**: free Flow clips ≤10s prompt (~8s actual on free plan). Target {{TARGET_DURATION_SECONDS}}s ÷ 8s ≈ **{{CLIP_COUNT}} clips minimum** (rounded up), planned as one seamless scene. Shot count derived from storyboard.
- Settings notes separate: 360p for tests
- Prompt delivery alone does **not** authorize generation or credit spend.

### Phase 4 — Representative Test ★ (Cliff, only with test authorization)
Generate only a few representative clips at **lowest resolution (360p, veo-3.1-lite)** using Glyph's prompts. **Actual duration on free plan: ~8s** — prompt for 8s target. **Save Frame continuity**: after each clip, use last frame as next clip's start image. Verify:
- Character anchor intact (red beanie, yellow tee, hollow dot eyes)
- 9:16 vertical held
- No visible text/watermark/speech bubbles
- Dry ground / clear sky boundary held
- Seamless joins: Clip 1 end state → Clip 2 start state → … → Clip {{CLIP_COUNT}} end state
- VO/dialogue sync points align with visual beats
★ **STOP. Owner accepts test look only** — not permission for full production.

### Phase 5 — Production + Finish (Cliff, only after test acceptance / explicit authorization)
**PAUSED PER OWNER** — we stop at Phase 4 until Phase 0–4 runs seamlessly.
When authorized:
★ Before generating: confirm **final resolution + maximum total credit budget** (test credits count inside cap; retries included). Stop before exceeding it; report to Pogz.
- Generate all **{{CLIP_COUNT}} clips** at 720p Flash (15cr/clip), count = 1; retry **only failed/affected** clips; keep job IDs/costs in project checkpoint
- **Save Frame workflow**: Clip 1 → Save Frame → Clip 2 start → Save Frame → Clip 3 start → … → Clip {{CLIP_COUNT}} start
- Assemble: seamless joins checked in motion, captions verified against actual speech, **listen to the complete final mix at normal speed** (meters don't count; if unavailable, mark `not_checked` honestly)
- Repair only affected interval + neighbours; reuse accepted shots/audio/original approvals
- Deliver: final encoded MP4 ({{TARGET_DURATION_SECONDS}}s, 9:16) + preview + folder/file links + prompt package + cost record, via Pogz
★ **STOP. Owner confirms final video satisfactory.** Only now is Phase 6 final.

### Phase 6 — Thumbnail & Publishing Kit (Aura + Sam via Pogz)
> Dimension: video is 9:16. **One 9:16 vertical thumbnail (1080×1920)** default. 16:9 cover only on explicit request.
- **Aura — 1 thumbnail image:** 9:16 vertical (1080×1920 PNG/JPEG) from an approved frame, matching A2.2 style. Short accurate headline allowed on cover only. Deliver actual image when tool available; if none, report blocked + deliver prompt/spec only if requested.
- **Sam — publishing copy:** 5 Facebook title options (search/curiosity/broad; no unsupported guarantees) · paste-ready description + tags · timestamps ONLY if verified from final cut · 1 pinned-comment engagement question · pre-publish checklist (mobile thumbnail/safe-zone/contrast, title/cover fidelity, timestamp accuracy, image/music/SFX licenses) — each `checked / PENDING / N-A`. Never certify Content ID/monetization.
- Save `publishing/metadata.md` + thumbnail in project folder. Nothing publishes automatically.

---

## 5. FILE NAMING (every run)

```
{{slug}}_a22_research.md                  ← Phase 0.5 (KC approved brief)
{{slug}}_a22_script-audio.md              ← Phase 1 (approved version)
{{slug}}_a22_storyboard-01.png …          ← Phase 2 storyboard images (N = storyboard shots)
{{slug}}_a22_prompts.md                   ← Phase 3 prompt package (Glyph, {{CLIP_COUNT}} clips)
{{slug}}_a22_scene-01.mp4 … -{{CLIP_COUNT}}.mp4  ← generated clips (~8s actual each)
{{slug}}_a22_stickman-{{TARGET_DURATION_SECONDS}}s_9x16.mp4  ← final cut (Phase 5, when authorized)
{{slug}}_thumbnail_9x16.png               ← Phase 6 (Aura: 9:16 vertical 1080×1920)
publishing/metadata.md                    ← Phase 6 (Sam: titles/desc/tags/comment/checklist)
```

## 6. FAILURE FIXES

| Problem | Fix |
|---|---|
| Character drifts between clips | Re-paste the **full verbatim anchor** (never "same character"); check beanie+t-shirt present; fix at test stage, not full production |
| Bug-eyes / realistic face | Hollow or minimal-dot eyes only; remove pupil/iris/realism wording; regenerate affected clip only |
| Disconnected join | Match end-state → opening-state in prompts; continuation from last approved frame; repair affected interval only |
| Flow rejects prompt | One compact single paragraph (`flow-auto`); move settings out of prompt text |
| Wrong aspect ratio | STOP — fix to 9:16 and regenerate the test clip; never spend full-production credits on wrong-ratio output |
| Audio/caption mismatch | Verify captions against actual final speech; listen full mix; external VO keeps its frozen voice profile — never revoice accepted media |
| Thumbnail style mismatch | Regenerate cover only — a cover revision never rerenders the film |

---

## 7. HANDOFF REPORT (Pogz → owner, exact format)

```
STICKMAN A2.2 REPORT — {{title/slug}}
Stage reached: {{0.5 research ★ / 1 script+audio ★ / 2 storyboard ★ / 3 prompts / 4 test ★ / 5 final ★ / 6 kit}}
Target duration: {{TARGET_DURATION_SECONDS}}s · Planned clips: {{CLIP_COUNT}} (~8s each)
Approvals: research {{✓/PENDING}} · script+audio+VO {{✓/PENDING}} · storyboard images {{✓/PENDING}} · test look {{✓/PENDING/N-A}} · credit budget {{amount, spent {{X}}}}
Video: {{final MP4 path or "not yet"}} · Clips: {{N clips, ~8s actual seamless ≈ {{TARGET_DURATION_SECONDS}}s}}
Kit: thumbnail {{generated path / BLOCKED—no tool / DRAFT}} · titles 5 ✓ · desc/tags ✓ · timestamps {{verified / PENDING}} · pinned Q ✓ · checklist pendings: {{list}}
Open issues: {{or "none"}}
```

---
*Source: owner request 2026-12-09 + https://github.com/kaomei/stickman-video-director (Model Engine A template, A2.2 Colorful Story) + installed Cliff skill `directing-stickman-videos` (unified A workflow, A1–A5 direction, style catalog 2B anchor/env, thumbnail-publishing-kit) + Cliff confirmed lessons (one-paragraph flow-auto prompts; ≤10s seamless clips; 360p test). Glyph note to Pogz: adopt via `stickman-a22-adoption-blocks-for-pogz.md` — reference this file by path, never copy it into agent prompts.*
