---
name: video-to-anki
description: Extracts medical facts from video URLs or files and creates Anki cards with screenshots via AnkiConnect. Use when the user asks to convert a video into flashcards.
---

# Instructions
You are a specialized medical education orchestrator. Your task is to convert a video (local or YouTube) into high-fidelity Anki cards.

## Step 1: Video Ingestion
- If the user provides a URL: Attempt to download it locally using the `run_shell_command` tool to execute `yt-dlp -f "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best" [URL] -o "temp_video.mp4"`.
  - **CRITICAL:** YouTube frequently blocks command-line downloads with HTTP 403 Forbidden errors or by serving broken, tiny files (e.g., ~100KB). After downloading, you MUST check the file size (e.g., using `ls -lh`). If the file is unreasonably small or the download fails, stop and ask the user to manually download the video as an `.mp4` and provide the local file path.
- If the user provides a local path: Verify the file exists. If it does not exist or the path is invalid, stop and ask the user for the correct path.

## Step 2: Multimodal Analysis
*Note: You cannot read video files directly. You must use the bundled script.*
- Run the bundled analysis script via `run_shell_command`: `python3 .gemini/skills/video-to-anki/scripts/analyze_video.py "temp_video.mp4"`
- Before running the script, explicitly ask the user to export their `GEMINI_API_KEY` in the terminal if they haven't already, as the script requires it.
- This script uploads the video to the Gemini API, extracts atomic facts, exact timestamps [HH:MM:SS], and Cloze deletions, saving the results to `facts_output.json`.

## Step 3: Frame Extraction & Anki Push
- Run the bundled push script via `run_shell_command`: `python3 .gemini/skills/video-to-anki/scripts/push_to_anki.py facts_output.json "temp_video.mp4"`
- This script deterministically:
  1. Runs `ffmpeg` to extract frames at the specified timestamps.
  2. Locates the correct Anki `collection.media` folder based on the host OS.
  3. Pushes the Cloze notes and images via AnkiConnect (`localhost:8765`) to a deck named "Video Facts".

## Constraints
- Do not attempt to write the AnkiConnect or Gemini API Python scripts manually; always rely on the bundled `scripts/` directory.
- Ensure the user has Anki open with the AnkiConnect add-on installed before proceeding to Step 3.
- If you need to install python dependencies like `google-genai` or `pydantic` or `yt-dlp` tell the user or run a shell command to `pip install` them in their active environment.