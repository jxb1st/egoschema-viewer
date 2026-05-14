# EgoSchema Viewer

Single-page browser for candidate clips selected from **[EgoSchema]** (5,031 × 3-minute first-person clips, sourced from [Ego4D]). Each clip in this viewer was kept by a GPT-4o filter that read the clip's Ego4D narration timeline and judged:

1. **Domain match** — kitchen, manipulation, or navigation
2. **Multi-event procedural content** — more than 3 distinct sub-events

Live at **https://jxb1st.github.io/egoschema-viewer/** &nbsp;·&nbsp; Index at [/datasets](https://jxb1st.github.io/datasets/)

## What you see

- **Left** — 80 candidate clips, sorted by event count (descending)
- **Right** — video player, the original EgoSchema multiple-choice question + 5 options, the LLM's judgement (domains, event count, reason, distilled event list), and the dense Ego4D narration timeline for the clip's 180-second window
- **Click a narration row** → seek the video to that timestamp
- **Toggle pass_1 / pass_2** — Ego4D ships two independent narrations of every video, written by different annotators

## What's in this repo

```
egoschema-viewer/
├── index.html        # the single-page viewer
├── data.json         # per-clip metadata, prompt, narrations, LLM judgement
└── videos/           # 80 × 180s mp4, h264 CRF 28, ~9 MB each
```

Videos are re-encoded (CRF 28, faststart) from the original EgoSchema downloads to fit the 1 GB GitHub Pages quota. Original sources at [EgoSchema][EgoSchema] / [Ego4D][Ego4D].

## Pipeline that produced the candidates

1. **Slice Ego4D narrations by EgoSchema window** — for each of the 5031 clips, take its `(video_uid, starting_sec, ending_sec)` from EgoSchema's `uid_to_ego4d.json`, slice the corresponding pass_1 & pass_2 narrations from Ego4D's full `narration.json`.
2. **LLM filter** — feed each clip's deduplicated narration timeline to `gpt-4o` (json-schema constrained) with a strict domain & event-count rubric. Keep iff `is_good_candidate=true`.
3. **Download + re-encode** the kept candidates from Google Drive, transcode at CRF 28 for hosting.

Source pipeline scripts live in [`EgoSchema/`][src] (`slice_narrations.py`, `filter_egoschema_llm.py`, `download_candidates.py`, `viewer/compress_for_deploy.py`).

[EgoSchema]: https://egoschema.github.io/
[Ego4D]: https://ego4d-data.org/
[src]: https://github.com/jxb1st  <!-- TODO: point at the pipeline repo if you publish it -->
