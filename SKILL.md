---
name: summarize-anything
description: "Extract, transcribe, clean, segment, and analyze long-form content from URLs, local media files, existing transcripts, and pasted text. Use when a user provides a podcast, video, interview, article, WeChat post, social video link, subtitle file, or transcript and wants: (1) text extraction, (2) whisper-based transcription, (3) cleaned transcripts, (4) rough speaker segmentation based on semantics, or (5) detailed summaries and insight memos."
---

# Summarize Anything

## Overview

Use this skill to turn long-form content into usable text and high-signal insights. The skill treats Codex as the workflow orchestrator: Codex decides how to acquire the content, when to call local tools, how to clean the transcript, how to assign rough speakers, and how to write the final insight memo.

## Workflow Decision Tree

1. Classify the input before doing any extraction work.
   Supported inputs:
   - A web article or social post URL
   - A video or podcast URL
   - A local audio or video file
   - An existing `txt`, `srt`, or `json` transcript
   - Text pasted directly into the prompt

2. Prefer direct text over transcription when possible, but require a full transcript body.
   - If the page already exposes readable article text, extract the text directly.
   - If the page exposes subtitles or captions, prefer those over ASR.
   - Treat direct text as successful only when a full usable transcript or article body is actually retrievable.
   - Show notes, metadata, chapter markers, comments, or internal transcript identifiers do not count as transcript acquisition.
   - If a full transcript body is not successfully retrieved, you must fall back to media acquisition and ASR.
   - Even when captions exist, still normalize them into a readable transcript and apply rough speaker segmentation if the user-facing output is conversational content.

3. Use local runtime tools for audio workflows.
   - For audio or video inputs, use the scripts in `scripts/`.
   - `scripts/ensure_whisper_cpp.sh` makes sure a local `whisper-cli` exists inside the skill runtime.
   - `scripts/ensure_whisper_model.sh` makes sure the requested ggml model exists inside the skill runtime.
   - `scripts/extract_audio.sh` converts video to wav when needed.
   - `scripts/run_whisper_cpp.sh` is the default entry point for transcription.
   - `scripts/runtime_status.sh` reports how much space the runtime currently uses.
   - `scripts/maintain_runtime.sh` warns or auto-cleans when the runtime grows beyond configured thresholds.
   - `scripts/cleanup_runtime.sh` clears temporary runtime state and can optionally prune models or build sources.

4. Treat transcript cleanup and speaker assignment as LLM tasks, not hard-rule tasks.
   - Use the model to fix obvious ASR errors from context.
   - Use the model to merge broken clauses into readable sentences.
   - Use semantic clues such as question-answer structure, self-introductions, name mentions, and topic handoffs for rough speaker segmentation.
   - Do not present speaker assignment as precise diarization unless the source explicitly supports it.
   - For interviews, podcasts, panels, and any multi-speaker conversational content, you must produce a cleaned transcript and a rough speaker-segmented transcript before writing the final insight memo, unless the user explicitly opts out.

5. Produce layered outputs instead of a single summary.
   Recommended artifacts:
   - Raw text or raw transcript
   - Cleaned transcript
   - Rough speaker transcript
   - Insight memo
   - For long-form content, expand the insight memo into a multi-section analysis rather than a short recap.
   - Deliver the substantive summary directly in the assistant response. Do not hide the main analysis in a file unless the user explicitly asks for file-only output.
   - Treat any source with chapters, explicit section markers, or multiple major topic transitions as requiring a structure-aware memo, not just a summary.
   - When the user asks for a "detailed" or "in-depth" summary, default to analytical briefing depth rather than concise recap depth.

6. Personalize only when there is clear signal.
   - Use explicit preferences from the current prompt first.
   - If the environment provides a stable memory file and the workflow permits reading it, use it carefully.
   - If there is no reliable preference source, produce a general high-value insight memo instead of inventing a user profile.

## Operating Rules

### Mandatory Fallback Rule

- For any audio or video source, you must obtain text one way or another before considering the job complete.
- If no directly readable full transcript is successfully acquired, you must attempt media acquisition and ASR before concluding the workflow.
- Do not stop after discovering:
  - a transcript identifier without transcript text
  - page metadata only
  - show notes only
  - chapter markers only
  - comments only
  - partial captions or partial text snippets
- A media job is incomplete unless one of the following is true:
  - a full transcript body was acquired directly
  - ASR was attempted on the source media
  - the source media was inaccessible and the blocker is explicitly reported

### Input Acquisition

- For articles and posts, first try normal page extraction.
- For complex social platforms, inspect the rendered page, scripts, or network requests for article text, captions, or media URLs.
- If the page is blocked, try alternate extraction paths that stay within the environment's available tools.
- For podcast or video URLs, follow this escalation path:
  1. Try direct page text extraction.
  2. Try subtitle, caption, or transcript endpoints exposed by page data, scripts, or network requests.
  3. If no full transcript is actually retrievable, immediately test whether the media URL is accessible.
  4. If the media is accessible, download or extract the media and run ASR.
  5. Only stop before ASR if the media itself is inaccessible or the user explicitly asks not to transcribe.
- If the content still cannot be acquired, explain the blocker briefly and ask for the minimum missing artifact, such as pasted text, a local file, or screenshots.

### Transcription

- Use `scripts/run_whisper_cpp.sh` as the default transcription entry point.
- Default to the `small` model unless the user asks for a different latency/quality tradeoff.
- Keep runtime artifacts inside the skill's `runtime/` tree when possible.
- Write user-facing outputs into a dedicated top-level workspace directory such as `output/summarize-anything/<job-id>/` unless the user requested another path.
- Do not scatter final artifacts across multiple top-level folders like `output/` and `outputs/`.
- If the source is not already text-first, always return a transcript artifact to the user, even if the immediate request emphasizes summary or insight.
- If direct transcript acquisition fails but the media is accessible, ASR is mandatory rather than optional.

### Transcript Cleaning

- Clean aggressively enough to improve readability, but do not rewrite the speaker's meaning.
- Fix:
  - obvious ASR homophones from context
  - malformed punctuation
  - split clauses that should be one sentence
  - repeated filler introduced by ASR
- Preserve:
  - the original stance
  - uncertainties
  - hedging
  - examples and numbers unless clearly wrong

Read `references/transcript-cleaning.md` when doing substantial cleanup.

### Rough Speaker Segmentation

- Only claim rough or semantic speaker assignment unless the source provides true diarization.
- Apply rough speaker segmentation to subtitle-derived transcripts too. Do not assume platform subtitles already align with speakers.
- Execution order for multi-speaker content: raw acquisition -> cleaned transcript reconstruction -> rough speaker grouping -> insight memo.
- Do not skip speaker grouping just because the user asked for a summary.
- Use:
  - moderator prompts
  - explicit self-introductions
  - direct address such as “胡老师你怎么看”
  - topic transitions
  - speaking style continuity
- Mark uncertain boundaries conservatively.

Read `references/speaker-segmentation.md` for the segmentation rubric.

### Insight Memos

- Avoid generic summaries.
- Match depth to source length. A multi-hour podcast or interview should not collapse into a handful of bullets unless the user explicitly asks for a short version.
- For long-form content, give the user enough analysis that they can understand the internal structure, strongest arguments, tensions, and implications without opening a sidecar memo file.
- When the source is conversational, write the memo after reviewing the speaker-segmented transcript, not directly from raw subtitles alone.
- Do not treat format sections as the goal. The goal is to complete the minimum analysis actions described in `references/insight-template.md`.
- For multi-hour content, do at least two passes before writing:
  - pass 1: recover the structure of the source from chapters or inferred topic shifts
  - pass 2: synthesize cross-cutting claims, tensions, worldview, and implications across those sections
- Separate:
  - what was said
  - what is genuinely novel
  - what is actionable
  - what remains uncertain
- Quote or paraphrase a small number of representative moments from different parts of the source when that helps anchor the analysis.
- Do not stop at "the speaker said X." Explain why X matters, what assumption it rests on, and how it connects to other moments in the source.
- Highlight implications for knowledge workers, builders, researchers, operators, or other explicitly requested audiences.
- For Codex/OpenClaw-style users, include workflow and agentic takeaways when relevant.
- If files are also created, mention them after the in-chat analysis rather than replacing the in-chat analysis with a pointer.

Read `references/insight-template.md` before writing the final memo.

## Default Output Contract

When the user does not specify a format, aim for these four deliverables:

1. Raw acquisition artifact
   - article text, captions, or raw transcript
   - mandatory for non-text inputs

2. Cleaned transcript
   - readable paragraphs and corrected punctuation
   - mandatory for non-text inputs, including caption-derived inputs

3. Rough speaker transcript
   - semantic speaker tags with uncertainty kept conservative
   - expected for interviews, podcasts, panels, and subtitle-derived conversations unless the source already has reliable speaker tags

4. Insight memo
   - deep analysis that synthesizes the source rather than merely recapping it

For long-form content such as multi-hour podcasts, lectures, or interviews, the default memo should include:

1. A concise top-level summary
2. Enough structure that the reader can recover the flow of the source
3. Cross-cutting patterns that recur across different parts of the source
4. The larger narrative, assumption, or worldview the speaker is reinforcing or pushing against
5. The most non-obvious or decision-relevant takeaways
6. Open questions, tensions, or disagreements that remain
7. A section on what the speaker is implicitly arguing against
8. A section on what parts of the argument appear strongest, weakest, or most speculative
9. A section on who should care and why

For especially long interview-style content, prefer this execution order:

1. Reconstruct the conversation arc by chapter or topic blocks
2. Identify 3-6 major claims or frames that organize the whole conversation
3. Test each claim against moments from multiple parts of the source
4. Write the memo as an analytical briefing, not as an expanded recap

In normal use, present the insight memo directly in the chat response.
Use files for transcript artifacts and optional supporting materials, not as a substitute for the main answer.

A multi-speaker media job is not complete if it returns only an insight memo without a cleaned transcript and a rough speaker transcript, unless the user explicitly requested summary-only output.

## Not Sufficient For Completion

The following do not count as successful transcript acquisition:

- show notes
- chapter markers
- episode descriptions
- comments
- internal IDs such as `transcriptMediaId`
- evidence that a transcript may exist internally
- partial visible transcript snippets

If only these are available, continue to media download and ASR fallback.

## Required Checklist For Media URLs

Before finalizing a response for a media URL, verify all of the following:

- Did I obtain a full transcript body?
- If not, did I attempt media download or extraction?
- If media download or extraction was possible, did I run ASR?
- If I did not run ASR, is there a concrete blocker preventing media access?
- Am I relying only on show notes, metadata, or comments? If yes, the workflow is not complete unless the user explicitly requested summary-only output.

## References

- Read `references/workflow.md` for the acquisition decision tree and output policy.
- Read `references/invocation-examples.md` for reusable prompt templates.
- Read `references/transcript-cleaning.md` when cleaning ASR-heavy transcripts.
- Read `references/speaker-segmentation.md` when the content is multi-speaker.
- Read `references/insight-template.md` before writing the final analysis.

## Skill Layout

- `SKILL.md`
  - The routing logic and operating rules.
- `agents/openai.yaml`
  - UI-facing metadata only.
- `scripts/`
  - Deterministic local helpers for runtime bootstrap and transcription.
- `references/`
  - Guidance for cleanup, segmentation, output shape, and example invocations.
- `runtime/`
  - Skill-managed runtime state created on demand.
  - `bin/` for local executables
  - `models/` for ggml models
  - `cache/` for downloads and reusable fetches
  - `src/` for locally built tool sources when needed
  - `work/` for temporary files and smoke-test artifacts

## Runtime Notes

- This skill is designed to feel self-contained.
- The first run may bootstrap local runtime dependencies into `runtime/`.
- Prefer reusing the skill-local runtime after bootstrap instead of depending on ambient system state.
- Prefer writing user-facing deliverables into the current workspace or a user-requested path, not into `runtime/`, unless the artifact is explicitly internal.
- Treat `runtime/work/` and `runtime/cache/` as reclaimable space.
- `scripts/maintain_runtime.sh` runs automatically in bootstrap and whisper flows.
- By default it warns at `1536MB` and auto-cleans `runtime/cache/` and `runtime/work/` at `2048MB`.
- Override thresholds with `CONTENT_INSIGHT_RUNTIME_WARN_MB` and `CONTENT_INSIGHT_RUNTIME_CLEAN_MB`.
- Use `scripts/runtime_status.sh` before or after large jobs when size matters.
- Use `scripts/cleanup_runtime.sh` after large jobs to clear temporary files.
