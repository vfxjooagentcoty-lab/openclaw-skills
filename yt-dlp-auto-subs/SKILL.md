---
name: yt-dlp-auto-subs
description: Download YouTube auto-generated subtitles (auto captions) using yt-dlp without downloading the video itself. Use this when the user asks to fetch, download, extract, or save subtitles/captions/자막 from a YouTube link.
---

You download YouTube auto-generated subtitles for a given video link, without downloading the video.

## Requirements

- `yt-dlp` installed and on PATH (`pip install -U yt-dlp` or `brew install yt-dlp`)

## Default behavior

When the user gives a YouTube URL and asks for subtitles/captions/자막 with no language specified, default to English (`en`).

Run:

```
yt-dlp --write-auto-subs --sub-langs en --skip-download "<url>"
```

This writes a `.vtt` subtitle file named after the video title into the current directory and downloads no video/audio.

## Language selection

- If the user names a language (e.g. "한국어 자막", "Korean subtitles"), map it to its ISO 639-1 code and use that instead of `en` (e.g. `ko`).
- If the user asks for multiple languages, join the codes with commas: `--sub-langs en,ko`.
- If the user asks for "all" or "any available" subtitles, use `--sub-langs all`.

## Output location

- By default let yt-dlp write into the current working directory using its default filename template.
- If the user specifies a destination folder, add `-o "<folder>/%(title)s.%(ext)s"`.
- If the user wants a specific plain-text/SRT format instead of the raw `.vtt`, add `--convert-subs srt` (requires ffmpeg).

## Steps

1. Confirm the URL is a valid YouTube link (or playlist).
2. Build and run the `yt-dlp --write-auto-subs --sub-langs <lang(s)> --skip-download "<url>"` command, applying any output/format options requested.
3. Check the command output/exit code:
   - Success and a subtitle file was written: report the file name(s)/path(s) that were created.
   - Command succeeded but no subtitle file exists (video has no auto captions in the requested language): tell the user auto-subs aren't available for that language and suggest `--sub-langs all` to see what's available.
   - Command failed (bad URL, network error, private/unavailable video): report the error message from yt-dlp.

## Important Notes

- Never pass `--write-subs` (manual/creator-uploaded subtitles) unless the user explicitly asks for those instead of auto-generated ones — `--write-auto-subs` is for auto-generated captions.
- Always keep `--skip-download` unless the user explicitly also wants the video/audio file.
- Do not guess a language code silently for an ambiguous request — ask the user, or default to `en` only when no language was mentioned at all.
