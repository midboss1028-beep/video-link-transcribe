---
name: video-link-transcribe
description: 将用户提供的视频链接转写成带时间戳的原语言逐字稿。用于“视频转文字”“提取口播”“转写这个链接”，支持 yt-dlp 可访问的视频，例如小红书、B 站和 YouTube。
---

# 视频链接转写

收到转写请求和视频链接后直接执行。默认交付一个 UTF-8 纯文本逐字稿，保留原语言并附近似时间戳。默认只做转写。

1. 先检查本机是否有 `yt-dlp`、`ffmpeg`、`ffprobe` 和 `whisper`。在当前任务目录的 `outputs/` 保存逐字稿。用 `mktemp -d` 建立独立临时目录，将音频和转写中间文件放进去，避免覆盖已有文件。
2. 用用户给的完整链接提取单条视频，保留分享链接的查询参数。以参数传递链接，不插入未引用的 shell 字符串。参考命令：

   ```sh
   yt-dlp --ignore-config --no-playlist --socket-timeout 15 --retries 1 \
     -f 'bestaudio/best' -x --audio-format m4a -o "$work_dir/source.%(ext)s" -- "$video_url"
   ```

   用 `ffprobe` 确认有音轨并记录真实时长。下载失败时查看错误。如果内容只能在已登录浏览器播放，可用用户授权的标签页音频录制作为后备，再转写本地录音。遇到需要登录、采集权限或网站访问限制时，报告具体阻塞。
3. 优先本机转写。通用路径用 OpenAI Whisper CLI 的多语种 `base` 模型自动识别语言；已知是英语且本机已有 `base.en` 时，可用它并加 `--language en`。Apple Silicon 上如果已经有可运行的 MLX Whisper 环境和本地模型，可优先使用，不必为一次转写重新安装整套依赖。Whisper CLI 示例：

   ```sh
   whisper "$work_dir/source.m4a" --model base --task transcribe \
     --fp16 False --output_format json --output_dir "$work_dir" --verbose False
   ```

4. 从识别分段生成 `[MM:SS–MM:SS] 原文`。检查文本非空、段落有序，时间戳不超出实际音轨时长；如有明显长段缺失、重复或专名识别异常，复查对应音频或标注不确定。逐字稿正文保留说话内容，不根据视频简介补写。检查文件可读后返回逐字稿链接、音轨时长和必要的识别说明。未要求音频时不交付临时音频，清理本次创建的中间文件。

