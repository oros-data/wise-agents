# YouTube → Transcription & Insights

A small Claude Code toolkit for turning YouTube videos into clean, readable
transcriptions plus an insights file (summary, key takeaways, frameworks, and
quotes). Built for content research — process one video at a time or batch a
whole list.

It works by downloading a video's existing subtitles with
[`yt-dlp`](https://github.com/yt-dlp/yt-dlp) (the full video is never
downloaded) and cleaning them into a transcript — free, no account required.
This works for any video that has captions (auto-generated or manual), which is
the vast majority on YouTube.

## Contents

| Path | What it is |
| --- | --- |
| `Prompts/youtube-transcribe-skill.md` | The full step-by-step transcription skill (single video). |
| `Prompts/youtube-transcribe-prompt.txt` | A shorter standalone prompt version. |
| `Prompts/youtube-batch-instructions.md` | How the batch format works. |
| `Prompts/youtube-batch-example.md` | A template batch file. |
| `youtube-batches/` | Batch input files (`youtube-batch-NN.md`). |
| `Prime Gen/` | A sample output (one cleaned transcript) so you can see the result. |

## Prerequisites

- **`yt-dlp`** — `pip install yt-dlp` (or `brew install yt-dlp`)
- **Claude Code** — to run the skill/prompts

## Usage

### Single video (caption-based)
Give Claude Code the skill in `Prompts/youtube-transcribe-skill.md` along with a
YouTube URL and an "Origin Folder" (the creator/channel name used to organise
output). It downloads captions, produces `transcription.txt` and `insights.txt`
under `creators/<Origin Folder>/video-NN/`.

### Batch
1. Create `youtube-batches/youtube-batch-01.md` (copy the format from
   `Prompts/youtube-batch-example.md`).
2. List your videos with `URL`, `Origin Folder`, and optional `Notes`.
3. Tell Claude Code: *"Process all videos in youtube-batches/youtube-batch-01.md"*.

## Notes

- Only subtitles are downloaded — never the video. The `*.mp4`/`*.webm` rules in
  `.gitignore` are just a safety net so large media never gets committed.
- The `creators/` output folder is git-ignored.
- `--trim-filenames 60` is used on downloads to avoid Windows MAX_PATH errors.
- If a video has captions disabled, the subtitle download will return nothing —
  there's no fallback transcription in this version.
