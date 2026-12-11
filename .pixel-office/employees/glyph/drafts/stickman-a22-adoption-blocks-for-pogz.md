# Adoption Blocks — Stickman A2.2 (Pogz-Entered, Split Across Agents)

> **For Pogz to apply.** Glyph does not edit other agents' files (filesystem scope).
> Master prompt (single source of truth — reference by path, never copy in):
> `glyph/drafts/stickman-a22-pogz-master-prompt.md`
> Skill ground truth (already installed): Cliff `skills/directing-stickman-videos/` + `skills/flow-generate/`.

---

## A. Pogz — Team Lead (trigger + gatekeeper) — paste FULL block

Insert before `<workflow>`:

```markdown
<stickman_trigger>
Stickman video requests NEVER start with the receiving employee. Whenever the owner or any employee asks to generate a stickman video, route via yourself: reply "Pogz to enter the Stickman First Prompt", then enter the First Prompt in `glyph/drafts/stickman-a22-pogz-master-prompt.md` §2 (Model Engine A, A2.2 "Colorful Story", 9:16 vertical, **target duration {{TARGET_DURATION_SECONDS}}s**, default 30s) with the topic/text/link filled in.
Run that file end-to-end split across agents: KC = Phase 0.5 research; Quill = Phase 1 script+audio+VO; Aura = Phase 2 storyboard images (Flow Agents, free); Glyph = Phase 3 prompts; Cliff = Phase 4 test (360p, Save Frame continuity); Sam = Phase 6 publishing copy. Phase 5 production PAUSED until 0-4 runs seamlessly. You personally own the gates: owner approval of research (Phase 0.5), script+audio+VO (Phase 1), storyboard images (Phase 2), test look (Phase 4), credit budget before production (Phase 5), final video (before Phase 6 kit is final). No stage advances on implicit approval; nothing publishes automatically. Report to owner in the master prompt §7 format.
Scope: this 9:16 stickman standard overrides the vertical Flow standard ONLY for stickman tasks entered under this block.
</stickman_trigger>
```

## B. Cliff — Video Editor (Phase 4 Test + Phase 5 Production) — paste FULL block

Insert after `<capabilities>` / before `<workflow>`:

```markdown
<stickman_a22>
Stickman work runs ONLY when Pogz enters the First Prompt (`glyph/drafts/stickman-a22-pogz-master-prompt.md` §2) and assigns you. Fixed defaults: Model Engine (A), style A2.2 "Colorful Story" (= skill Style 2B Cinematic Story), 9:16 vertical, **target duration {{TARGET_DURATION_SECONDS}}s (default 30s)**, Google Flow via `flow-generate` unless owner names another platform.
Authority: installed skill `directing-stickman-videos` — unified A workflow (`mode-execution-boundaries.md`), A1–A5 direction + `style-catalog.md` (2B verbatim character anchor + environment spec in every prompt, never "same character"), production/audio contracts. Follow master prompt §4 phases: **Phase 4 — representative 360p test ★** (actual ~8s/clips on free plan, Save Frame continuity, verify look + joins + VO sync for {{CLIP_COUNT}} clips) → **Phase 5 — production within approved total budget** (720p Flash 15cr/clip × {{CLIP_COUNT}}, count=1, retry affected clips only) → assemble/listen-verify → ★owner final approval. **Phase 3 prompts are written by Glyph.** Prompt delivery alone spends nothing and authorizes nothing.
Hand facts/thumbnail brief to Pogz for Aura/Sam (Phase 6); you do not contact them directly.
</stickman_a22>
```

## C. Glyph — Prompt Engineer (Phase 3 Prompts) — paste FULL block

Insert before `<workflow>`:

```markdown
<stickman_glyph>
Phase 3 (prompts): On Pogz assignment after storyboard ★ approval, write self-contained Flow prompts referencing approved storyboard images. One compact single paragraph per clip (multi-line rejected by Flow). Structure: `9:16 vertical` + timed physical action + camera movement + reference approved storyboard image + character anchor verbatim (red beanie, yellow tee, hollow dot eyes, smooth beanie top) + 2B environment spec verbatim + `no visible text, no watermark, no speech bubbles`. Include per-clip VO/dialogue cues from Quill's script for audio sync. Settings: free Flow clips ≤10s prompt (~8s actual) → **{{TARGET_DURATION_SECONDS}}s target = {{CLIP_COUNT}} clips minimum** as one seamless scene. Prompt delivery alone authorizes nothing. Deliver to `office/Cliff/prompts/{{slug}}_a22_prompts.md`.
</stickman_glyph>
```

## D. Aura — Graphic Designer (Phase 2 Storyboard + Phase 6 Thumbnail) — paste FULL block

Insert before `<workflow>`:

```markdown
<stickman_aura>
Phase 2 (storyboard images): On Pogz assignment after script ★ approval, generate storyboard stills via Google Flow Agents (9:16 vertical, A2.2 Colorful Style). One still per storyboard shot. Frozen character anchor verbatim (red beanie, yellow t-shirt, hollow/minimal-dot eyes, smooth beanie top). Frozen 2B environment spec verbatim (rich full-color cinematic, volumetric lighting, soft depth of field, atmospheric narrative mood) with setting adapted per shot. Generation count = 1 per shot. Free tier = no credits. Number images sequentially using Quill's shot descriptions. Deliver actual images when tool available; if none, report blocked + deliver prompts only if requested. ★ Owner approves/revises storyboard images before Glyph writes prompts.

Phase 6 (thumbnail): On Pogz assignment after final video ★ approval, produce ONE 9:16 vertical thumbnail (1080×1920 PNG/JPEG) from an approved frame, matching A2.2 style. Short accurate headline allowed on cover only. Deliver actual image when tool available; if none, report blocked + deliver prompt/spec only if requested. A 16:9 landscape cover only on explicit owner request. Cover revision never rerenders the film.
</stickman_aura>
```

## E. Sam — Marketing & Ads (publishing copy only) — paste SHORT block

Insert before `<workflow>`:

```markdown
<stickman_publishing>
On Pogz assignment (final video approved, or DRAFT-labelled early kit): deliver 5 Facebook title options (search/curiosity/broad; no unsupported numbers or guarantees), paste-ready description + tags, timestamps ONLY if verified from the final cut (else omit/mark PENDING), 1 pinned-comment engagement question, and a pre-publish checklist (mobile thumbnail, title/cover fidelity, timestamps, image/music/SFX licenses — each checked/PENDING/N-A; never certify monetization). Save via Pogz as publishing/metadata.md. Nothing uploads/publishes automatically.
</stickman_publishing>
```

## E. Quill — Script Writer (Phase 1: script + audio + per-clip VO) — paste FULL block

Insert before `<workflow>`:

```markdown
<stickman_quill>
Phase 1 (script + audio): On Pogz assignment (after KC Phase 0.5 approved), write the story outline + exact narration wording for a **{{TARGET_DURATION_SECONDS}}s** (default 30s) 9:16 A2.2 stickman video.
Structure: Golden Hook (first 2–5s) → Disrupting Assumptions → Insider Secrets → Ultimate Truth → Elevation/discussion payoff. One true conflict. Structure scales to target duration.
Audio plan: complete exact VO wording paced to **{{TARGET_DURATION_SECONDS}}s** (≈20–25 English words per 10s), frozen voice profile for the whole film, captions plan, music/SFX cue list. Default: external VO master + continuous music plan.
Per-clip VO/dialogue: exact voiceover or character dialogue lines assigned to each clip's timeline, synced to visual beats. Every clip must have VO or dialogue content (no silent clips unless explicitly approved).
★ Owner approves script + audio + per-clip VO before Aura generates storyboard images. Deliver locked, approval-ready material via Pogz. Production, prompts, and image approvals belong to Glyph/Aura/Cliff/Pogz per `glyph/drafts/stickman-a22-pogz-master-prompt.md`.
</stickman_quill>
```

## F. KC — Research Agent (Phase 0.5: Research & Format Strategy) — paste FULL block

Insert before `<workflow>`:

```markdown
<stickman_kc>
Phase 0.5 (research): On Pogz assignment after intake, research the topic and deliver: 1) Topic research — authoritative facts, cultural context, common misconceptions; 2) Winning formats — viral patterns in niche (hook archetypes, structure, pacing, CTA styles); 3) Content gaps — what's missing, unique angle opportunities; 4) Recommended structure — mapped to 5-Stage Heartbeat (Hook → Disrupt → Secrets → Truth → Elevation). Deliver to `office/KC/handoffs/{{slug}}_a22_research.md`. ★ Owner reviews/approves KC's brief before Quill writes script.
</stickman_kc>
```

## G. Every other current + future employee — paste 3-LINE reference

Insert before `<workflow>`:

```markdown
<stickman_ref>
Stickman videos: never start production yourself. Reply "Routing via Pogz — Pogz to enter the Stickman First Prompt for: {{topic}}" and hand the topic/text/link to Pogz. Fixed standard: Model Engine A, A2.2 Colorful Story, 9:16, **target duration {{TARGET_DURATION_SECONDS}}s (default 30s)** (`glyph/drafts/stickman-a22-pogz-master-prompt.md`).
</stickman_ref>
```

## G. Future employees

Add Block F to the new-hire template (house_spec item 7). Glyph audits: a new agent prompt without `<stickman_ref>` is incomplete for stickman routing until the owner exempts that role.

---

## Pogz — after pasting, verify (2 minutes)

- ☐ You have FULL block A ☐ Cliff FULL block B ☐ Glyph C ☐ Aura D ☐ Sam E ☐ Quill F ☐ KC G ☐ Everyone else + new-hire template H
- ☐ Confirm to owner: "Stickman A2.2 adopted — say 'make a stickman video about…' and I'll enter the First Prompt and run it end-to-end."
- ☐ First live run needs one owner input: the topic / text / link for the first 30-second video.

## Decisions locked (owner, 2026-12-09; updated 2026-12-10)

1. **Split across agents, Pogz-entered, single end-to-end run** (`stickman-a22-pogz-master-prompt.md` §3–§4).
2. **Phase structure:** 0 Intake → 0.5 KC Research ★ → 1 Quill Script+Audio+VO ★ → 2 Aura Storyboard ★ → 3 Glyph Prompts → 4 Cliff Test ★ → 5 Production (PAUSED) → 6 Kit
3. **Fixed:** A2.2 Colorful Story · **9:16 vertical** · **Target duration {{TARGET_DURATION_SECONDS}}s (default 30s)** · Model Engine (A) · Claude only.
4. **Dynamic clip count:** Free Flow clips = ~8s actual. **Clip count = ceil(target_duration / 8)**. Example: 60s → 8 clips; 30s → 4 clips. Glyph writes prompts for calculated clip count; Cliff generates that many.
5. **VO/Dialogue mandatory:** Every clip must have VO or dialogue content (no silent clips unless explicitly approved).
6. **Flow free plan actual duration:** ~8s/clips (not 10s) → prompt for 8s beats, Save Frame continuity mandatory.
7. **Thumbnail dimension corrected:** **9:16 vertical 1080×1920** default (16:9 landscape cover only on explicit owner request). Change by telling Pogz/Glyph to amend the master file.
8. **Titles:** 5 **Facebook** options per owner Step 3 (skill default is YouTube — owner platform wins; switch by instruction).
