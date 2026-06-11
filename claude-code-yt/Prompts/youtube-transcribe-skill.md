# YouTube Video Transcription Skill

## Purpose
Downloads subtitles from a YouTube video, creates a clean transcription, and produces a separate insights file with a summary, key takeaways, and actionable processes.

## Instructions

When this skill is invoked, follow these steps:

### Step 1: Get the YouTube URL and Origin Folder
Ask the user for the YouTube video URL if not already provided. Also get the **Origin Folder** name — either from the batch file entry (the `Origin Folder` field) or directly from the user. This is the creator/channel folder used to organise content.

Then **determine the content folder name**: check `creators/[Origin Folder]/` for existing `video-NN` folders and pick the next sequential number, zero-padded to 2 digits (e.g. 0 existing → `video-01`, 2 existing → `video-03`). If the creator folder does not exist yet, start at `video-01`.

### Step 2: Check for yt-dlp
Check if `yt-dlp` is installed on the system:
```bash
which yt-dlp
```

If not installed, install it using pip:
```bash
pip install yt-dlp
```

### Step 3: Check for Subtitles
Check if the video has available subtitles/captions:
```bash
yt-dlp --list-subs "YOUTUBE_URL"
```

### Step 4: Download Subtitles
If subtitles are available, use the pre-determined content folder path. Always include `--trim-filenames 60` to prevent Windows MAX_PATH errors:

```bash
yt-dlp --write-auto-sub --sub-lang en-orig --skip-download --sub-format srt \
  --trim-filenames 60 \
  -o "creators/[Origin Folder]/[video-NN]/%(title)s.%(ext)s" \
  "YOUTUBE_URL"
```

If en-orig is not available, try with `--sub-lang en`:
```bash
yt-dlp --write-auto-sub --sub-lang en --skip-download --sub-format srt \
  --trim-filenames 60 \
  -o "creators/[Origin Folder]/[video-NN]/%(title)s.%(ext)s" \
  "YOUTUBE_URL"
```

yt-dlp will create the creator folder (if missing) and the content folder automatically. The `.srt` will be saved at: `creators/[Origin Folder]/video-NN/[trimmed_title].en-orig.srt`

### Step 5: Read the SRT File
After the download, list the content folder to find the exact `.srt` filename (title is trimmed by yt-dlp), then read it.

### Step 6: Create Clean Transcription
Process the SRT file to extract only the text content:
- Remove subtitle numbers
- Remove timestamps
- Remove empty lines
- Remove rolling-window duplicate lines (auto-captions repeat overlapping text across consecutive entries — keep only new text per entry)
- Combine text into readable paragraphs
- Maintain natural flow of speech

### Step 7: Confirm Folder Structure
Verify the paths exist before writing output files:
- `creators/[Origin Folder]/` — reused if it existed, created by yt-dlp if it did not
- `creators/[Origin Folder]/video-NN/` — created by yt-dlp during download

Files must never be placed directly inside `creators/[Origin Folder]/`.

### Step 8: Save Transcription File
Save `transcription.txt` inside `creators/[Origin Folder]/video-NN/`. This file must contain:
- A header with the video title and URL
- The complete clean transcription (no timestamps, no subtitle numbers, combined into readable paragraphs)

### Step 9: Generate and Save Insights File
Analyze the full transcription and save `insights.txt` inside `creators/[Origin Folder]/video-NN/`. This file must contain:

```
VIDEO INSIGHTS: [Video Title]
YouTube Video URL: [URL]
==============================================

## Summary
[2–4 sentence overview of what the video covers]

## Key Takeaways
- [Concise bullet for each major idea or lesson]

## Processes & Frameworks
[Step-by-step processes, methods, or frameworks the creator explains — written as actionable instructions]

## Quotes Worth Noting
[Any particularly sharp or memorable lines from the transcription]
```

### Step 10: Confirm Completion
Inform the user:
- The full path to the content folder: `creators/[Origin Folder]/video-NN/`
- The three files created: `[trimmed_title].en-orig.srt`, `transcription.txt`, `insights.txt`
- A one-sentence description of the video topic

## Output Format

Each video produces three files inside `creators/[Origin Folder]/video-NN/`:

**`[trimmed_title].en-orig.srt`** — raw subtitle file downloaded by yt-dlp, kept as source reference

**`transcription.txt`**
```
VIDEO TRANSCRIPTION: [Video Title]
YouTube Video URL: [URL]
==============================================

[Clean transcription text — no timestamps, no numbers, readable paragraphs]
```

**`insights.txt`**
```
VIDEO INSIGHTS: [Video Title]
YouTube Video URL: [URL]
==============================================

## Summary
[2–4 sentence overview]

## Key Takeaways
- [bullet]
- [bullet]

## Processes & Frameworks
[Actionable step-by-step descriptions of any methods or systems explained]

## Quotes Worth Noting
[Sharp or memorable lines from the video]
```

## Error Handling

- If yt-dlp is not available and pip fails, provide installation instructions
- If no subtitles are available, inform the user that transcription requires subtitles or suggest using a speech-to-text tool
- If the download fails, check the URL and try again
- Handle special characters in filenames appropriately

## Notes

- Batch input files live in `youtube-batches/`. Output content lives in `creators/`.
- Creator folder (`creators/[Origin Folder]/`) is reused if it exists, created if it does not.
- Content folder (`video-NN`) is always newly created — never reuse an existing one.
- Files are never placed directly inside the creator folder; they always go inside a content folder.
- Sequential folder naming: count existing `video-NN` folders in the creator folder and increment (zero-padded to 2 digits).
- Use `-o "creators/[Origin Folder]/[video-NN]/%(title)s.%(ext)s"` so yt-dlp resolves the title for the filename while the folder path is fully controlled.
- Always include `--trim-filenames 60` — Windows MAX_PATH is ~260 chars and long video titles will exceed it, causing a silent write failure.
- This skill works best with videos that have auto-generated or manual captions.
