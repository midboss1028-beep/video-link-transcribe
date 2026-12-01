# Video Link Transcribe

A Codex skill that turns a video URL into a timestamped transcript in the original spoken language. It uses yt-dlp and FFmpeg to extract audio, then runs Whisper locally. The default output is a plain-text transcript.

## Requirements

- yt-dlp
- FFmpeg, including ffprobe
- The OpenAI Whisper CLI and a compatible Python environment

Video retrieval requires internet access. Whisper can run offline once the audio and model weights are available locally.

## Install

Clone the repository into your Codex skills directory:

```sh
skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills_dir"
git clone https://github.com/midboss1028-beep/video-link-transcribe.git "$skills_dir/video-link-transcribe"
```

## Use

In Codex, enter:

```text
$video-link-transcribe Transcribe this video: <video URL>
```

The skill saves a UTF-8 transcript under the current workspace's `outputs/` directory, with approximate timestamps for each segment. Supported links depend on yt-dlp and whether the video is accessible. If the video plays in a browser but direct extraction fails, browser audio capture can be used when available and authorized.
