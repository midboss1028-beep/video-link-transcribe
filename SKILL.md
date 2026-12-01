---
name: video-link-transcribe
description: Turn a video link into a timestamped transcript in its original spoken language. Use when asked to transcribe a video URL or extract spoken text from a video. Works with accessible videos supported by yt-dlp, such as Xiaohongshu, Bilibili, and YouTube.
---

# Transcribe a video link

When the user provides a video link and asks for a transcript, run the workflow and deliver a UTF-8 text file with approximate timestamps in the original spoken language. Produce a transcript only by default.

1. Check that `yt-dlp`, `ffmpeg`, `ffprobe`, and the OpenAI Whisper CLI are available. Save the transcript in the workspace's `outputs/` directory. Use a dedicated temporary directory for audio and intermediate files to avoid overwriting existing files.
2. Extract the audio for a single video. Preserve the query parameters in the supplied link and pass the URL as a quoted argument.

   ```sh
   yt-dlp --ignore-config --no-playlist --socket-timeout 15 --retries 1 \
     -f 'bestaudio/best' -x --audio-format m4a -o "$work_dir/source.%(ext)s" -- "$video_url"
   ```

   Use `ffprobe` to confirm that an audio stream exists and record its duration. If extraction fails, inspect the error. When the video plays in a signed-in browser, authorized tab audio capture can provide a local recording to transcribe. Report any login, capture permission, or site access blocker.
3. Prefer local transcription. Use Whisper's multilingual `base` model for automatic language detection. For known English audio, use `base.en --language en` if that model is already available. On Apple Silicon, use an existing MLX Whisper environment and local model when available.

   ```sh
   whisper "$work_dir/source.m4a" --model base --task transcribe \
     --fp16 False --output_format json --output_dir "$work_dir" --verbose False
   ```

4. Format each segment as `[MM:SS–MM:SS] original text`. Verify that the transcript is nonempty, segments are chronological, and timestamps stay within the audio duration. Check the corresponding audio or mark uncertainty if there are obvious gaps, repetitions, or questionable proper nouns. Keep the transcript faithful to speech and avoid filling gaps from the video description. Verify that the file is readable, then return its link, the audio duration, and any material recognition caveats. Deliver the audio only if requested and clean up intermediates created for this run.
