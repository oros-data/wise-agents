# YouTube Batch Transcription Instructions

## Purpose
This file format allows you to batch-process multiple YouTube videos for content research. For each video, subtitles are downloaded (no full video), a clean transcription is generated, and an insights file is produced with a summary, key takeaways, and actionable frameworks. Videos are organised by creator inside the `creators/` folder: each Origin Folder maps to a creator/channel, and inside it every video gets its own sequentially-numbered content folder (`video-01`, `video-02`, …) containing three files — the raw `.srt`, `transcription.txt`, and `insights.txt`.

## How to Use
1. Create a file named `youtube-batch-NN.md` (e.g. `youtube-batch-01.md`) inside `youtube-batches/`
2. List all your videos using the format below
3. Give me the prompt: "Process all videos in youtube-batches/youtube-batch-01.md"

## File Format

```markdown
# YouTube Videos to Process

## Video 1
- URL: https://www.youtube.com/watch?v=VIDEO_ID_HERE
- Origin Folder: folder_name_here
- Notes: (optional) Any additional context about this video

## Video 2
- URL: https://www.youtube.com/watch?v=ANOTHER_VIDEO_ID
- Origin Folder: another_folder_name
- Notes: (optional) Any additional context

## Video 3
- URL: https://www.youtube.com/watch?v=YET_ANOTHER_ID
- Origin Folder: same_or_different_folder
- Notes: (optional) Any additional context
```

## Processing Instructions
For each video listed, I will:

1. **Determine the content folder name** by checking `creators/[Origin Folder]/` for existing `video-NN` folders and picking the next number (zero-padded, e.g. `video-01`, `video-02`). Then **download subtitles** using yt-dlp, writing directly into that folder. Always include `--trim-filenames 60` to avoid Windows MAX_PATH failures. The full video is NOT downloaded.
   ```
   yt-dlp --write-auto-sub --sub-lang en-orig --skip-download --sub-format srt \
     --trim-filenames 60 \
     -o "creators/[Origin Folder]/[video-NN]/%(title)s.%(ext)s" \
     "URL"
   ```
2. **Read the `.srt` file** and extract clean text by removing timestamps, subtitle numbers, empty lines, and rolling-window duplicate lines (auto-captions repeat overlapping text across entries).
3. **Save `transcription.txt`** inside `creators/[Origin Folder]/video-NN/` — readable paragraphs, no timestamps or subtitle numbers.
4. **Save `insights.txt`** inside `creators/[Origin Folder]/video-NN/` — generated from the transcription, containing:
   - Summary (2–4 sentences)
   - Key Takeaways (bullet list)
   - Processes & Frameworks (actionable step-by-step descriptions)
   - Quotes Worth Noting
5. **Confirm** the content folder path, names of all 3 files, and a one-sentence description of the video topic.

Each content folder will contain exactly three files:
```
creators/[Origin Folder]/video-NN/
  ├── [trimmed_title].en-orig.srt   ← raw subtitle download (source reference)
  ├── transcription.txt              ← clean edited transcription
  └── insights.txt                   ← summary, takeaways, processes, quotes
```

## Example Batch File

See `youtube-batch-example.md` for a working example.

## Notes
- Batch input files live in `youtube-batches/` (e.g. `youtube-batch-01.md`). Output content lives in `creators/`.
- The creator folder (`creators/[Origin Folder]/`) is created if it does not exist, reused if it does.
- The content folder (`video-NN`) is always newly created — never reuse an existing one.
- Files are never placed directly inside the creator folder; they always go inside a content folder.
- Each video is processed sequentially; if a download fails, the error is reported and processing continues.
- All videos with the same Origin Folder are grouped under the same creator folder.
