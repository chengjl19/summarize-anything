# TL;DX

`TL;DX` is a Codex skill for turning long-form content into clean, structured summaries and insight memos.

Internally, the skill name is `summarize-anything`.
In the UI / agent list, the display name is `TL;DX`.

## What It Does

- Extracts text from articles and web pages
- Pulls captions when available
- Falls back to local ASR for audio and video
- Cleans rough transcripts into readable text
- Adds rough speaker segmentation for conversational content
- Produces detailed summaries and analytical insight memos

## Supported Inputs

- Article URLs
- Video or podcast URLs
- Local audio or video files
- Existing transcript files such as `txt`, `srt`, or `json`
- Pasted transcript or article text

## Output Style

By default, the skill aims to produce:

- raw transcript or extracted text
- cleaned transcript
- rough speaker transcript
- in-chat summary or insight memo

For longer conversations, it prefers a structure-aware analysis instead of a short recap.

## Skill Layout

```text
summarize-anything/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── insight-template.md
│   ├── invocation-examples.md
│   ├── speaker-segmentation.md
│   ├── transcript-cleaning.md
│   └── workflow.md
├── scripts/
│   ├── bootstrap_runtime.sh
│   ├── cleanup_runtime.sh
│   ├── ensure_ffmpeg.sh
│   ├── ensure_whisper_cpp.sh
│   ├── ensure_whisper_model.sh
│   ├── extract_audio.sh
│   ├── maintain_runtime.sh
│   ├── run_whisper_cpp.sh
│   └── runtime_status.sh
└── runtime/
```

## Naming

- Internal skill name: `summarize-anything`
- UI display name: `TL;DX`
- Explicit invocation form: `$summarize-anything`

## Example Prompt

```text
Use summarize-anything to process this podcast: ...
```

## How To Invoke It

In Codex, the reliable way to invoke this skill is to mention the internal skill name in your prompt:

Example:

```text
Use $summarize-anything on https://example.com/video
```

or:

```text
/TL;DX https://example.com/video
```

Notes:

- Installed skills do not necessarily become `/...` slash commands
- The internal invocation name is `summarize-anything`
- The UI / agent display name is `TL;DX`

## Notes

- The skill uses local runtime scripts for audio workflows.
- The default transcription path uses `whisper.cpp`.
- Output artifacts are typically written under `output/summarize-anything/<job-id>/`.
