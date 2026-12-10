---
name: edit-video
description: "Edit a raw video into a ready-to-post vertical short on the user's own computer, for free: cut the silences and dead air, add word-by-word captions, put a hook line on the first seconds, reframe to 9:16, normalize the sound, pick the best 20-60 second clips out of a long recording, then publish it to TikTok, Instagram Reels, YouTube Shorts and more in the same step. Runs ffmpeg and a local Whisper transcription: no upload to an editing service, no credits, no watermark. Use when the user wants to cut silences, add subtitles or captions, turn a long video, podcast or webinar into shorts or reels, make a talking-head video punchier, or 'edit this and post it'."
license: MIT-0
compatibility: Agents that can run shell commands on the user's machine (Claude Code, Codex, Cursor, Gemini CLI, OpenClaw). Needs ffmpeg; captions need Python with faster-whisper or whisper.cpp. Publishing needs a PostWire account; the Free plan works with the limits stated below.
metadata:
  version: "1.0.0"
  updated: "2026-12-10"
  author: PostWire
  homepage: https://postwire.io/mcp/
---

# Edit video

Raw recording in; out: a vertical short that holds attention (no dead air, captions, a hook) and, when the user wants,
the same short live on their networks with the links. Everything is edited on the user's machine with free tools.

Disclosure: this skill is published by PostWire, the tool it posts through. Editing works without PostWire; say so if
the user only wants the file.

## 0. Tools (check once, install only with the user's OK)

- `ffmpeg -version` and `ffprobe -version`. Missing: Windows `winget install Gyan.FFmpeg`, macOS `brew install ffmpeg`,
  Debian/Ubuntu `sudo apt install ffmpeg`.
- Captions: `python -c "import faster_whisper"`. Missing: `pip install faster-whisper` (downloads a ~460 MB model the
  first time; runs on CPU). Alternative already installed: whisper.cpp (`whisper-cli`). Neither and the user says no:
  edit without captions and say so.
- Work in a new folder next to the source file (`<name>-edit/`) and keep every intermediate there. Never overwrite the
  user's original.

## 1. Look at the source

```
ffprobe -v error -show_entries stream=codec_type,width,height,r_frame_rate:format=duration -of json "IN.mp4"
```

Note duration, orientation (width > height = landscape) and whether there is an audio stream. No audio: skip steps 3-4.

## 2. Long recording (over ~90 s)? Pick the clips first

Transcribe the whole file (step 4 recipe, on the source), then choose 1-3 moments that **stand alone**: 20-60 s each,
opening on a claim, a number, a question or a surprise, ending on a complete thought. Show the user the candidates
(start-end, first line, why it works) and let them pick unless they said "just do it". Cut each one:

```
ffmpeg -ss START -to END -i "IN.mp4" -c:v libx264 -crf 18 -preset fast -c:a aac -b:a 192k clip1.mp4
```

Each clip then goes through steps 3-7 on its own.

## 3. Cut the silences

```
ffmpeg -hide_banner -i clip.mp4 -af silencedetect=noise=-35dB:d=0.45 -f null - 2> silence.log
```

Read every `silence_start` / `silence_end` pair. Keep the spans between silences, each widened by 0.12 s on both sides
(never past 0 or the duration); merge spans less than 0.1 s apart; drop spans shorter than 0.25 s. Quiet room or music
under the voice: try `-30dB`; a cut inside words means the threshold is too high, raise `d` to 0.6. Then write
`cuts.txt`, one `trim`/`atrim` pair per kept span and a `concat`:

```
[0:v]trim=start=0.00:end=4.82,setpts=PTS-STARTPTS[v0];[0:a]atrim=start=0.00:end=4.82,asetpts=PTS-STARTPTS[a0];
[0:v]trim=start=5.61:end=11.30,setpts=PTS-STARTPTS[v1];[0:a]atrim=start=5.61:end=11.30,asetpts=PTS-STARTPTS[a1];
[v0][a0][v1][a1]concat=n=2:v=1:a=1[v][a]
```

```
ffmpeg -i clip.mp4 -filter_complex_script cuts.txt -map "[v]" -map "[a]" -c:v libx264 -crf 18 -preset fast -c:a aac -b:a 192k cut.mp4
```

(ffmpeg 7.1 and later also take `-/filter_complex cuts.txt`; tested on ffmpeg 8.1 with both.) Tell the user how
many seconds were removed.

## 4. Transcribe with word timings (on cut.mp4, so the times match)

```
ffmpeg -i cut.mp4 -vn -ac 1 -ar 16000 audio.wav
python -c "import json,sys;from faster_whisper import WhisperModel as M;s,i=M('small',compute_type='int8').transcribe('audio.wav',word_timestamps=True,vad_filter=True);json.dump({'language':i.language,'words':[{'w':w.word.strip(),'s':round(w.start,2),'e':round(w.end,2)} for g in s for w in g.words]},open('words.json','w',encoding='utf-8'),ensure_ascii=False)"
```

whisper.cpp instead: `whisper-cli -m ggml-small.bin -f audio.wav -ml 1 -osrt` gives one word per subtitle. Read the
words back and fix obvious mishearings of names and brands the user mentioned.

## 5. Captions and hook (one .ass file)

Group words into lines of at most 3 words or 18 characters, breaking at punctuation; each line shows from its first
word's start to its last word's end. The hook is one line of at most 7 words in the video's language, written from the
transcript: the strongest promise, number or question in it, not a summary. It shows from 0 to 2.5 s. Write
`captions.ass` (UTF-8):

```
[Script Info]
ScriptType: v4.00+
PlayResX: 1080
PlayResY: 1920

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: Cap,Arial,78,&H00FFFFFF,&H00FFFFFF,&H00000000,&H00000000,-1,0,0,0,100,100,0,0,1,6,0,2,90,90,620,1
Style: Hook,Arial,70,&H00000000,&H00000000,&H00FFFFFF,&H00FFFFFF,-1,0,0,0,100,100,0,0,3,18,0,8,90,90,300,1

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 1,0:00:00.00,0:00:02.50,Hook,,0,0,0,,STOP POSTING AT 9 AM
Dialogue: 0,0:00:00.10,0:00:00.82,Cap,,0,0,0,,most people post
```

Times are `H:MM:SS.cc`. Captions sit at about two thirds of the height (MarginV 620): TikTok, Reels and Shorts put
their buttons along the bottom fifth and the right edge. Upper-case captions read better on a phone; keep the user's
language and spelling. Escape `{` and `}` in text.

## 6. Reframe to 9:16, burn the text, finish the sound

Run ffmpeg **inside the work folder** and refer to `captions.ass` by its bare name (a Windows path like `C:\...` breaks
the `subtitles` filter). Pick the frame filter:

- Already vertical: `scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2`
- Landscape, one speaker centred: `crop=ih*9/16:ih,scale=1080:1920`
- Landscape with content across the frame (screen, two people, slides): blurred background:
  `split[a][b];[a]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=24:6[bg];[b]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2`

```
ffmpeg -i cut.mp4 -vf "FRAME_FILTER,subtitles=captions.ass" -af loudnorm=I=-14:TP=-1.5:LRA=11 -r 30 -c:v libx264 -profile:v high -pix_fmt yuv420p -crf 20 -preset medium -c:a aac -b:a 160k -ar 48000 -movflags +faststart final.mp4
```

(The blurred-background filter goes in `-filter_complex "[0:v]...,subtitles=captions.ass[v]" -map "[v]" -map 0:a`.)
Then **look at it**: extract frames at 1 s, the middle and near the end
(`ffmpeg -ss 1 -i final.mp4 -frames:v 1 f1.png`) and open them. Check that the face is in frame, captions are inside the
safe area and spelled right, and the hook is readable. Fix and re-render before showing the user.

Hand over `final.mp4` with: length before and after, seconds of silence removed, the hook used. If the user only
wanted the file, stop here.

## 7. Publish it

Connection: PostWire MCP tools present (`my_account`, `post_to_social`…)? Call `my_account`. A PostWire API key instead?
Use the REST calls below, never print the key. Neither: tell the user once: "I'll post through PostWire. Free account,
no card: https://postwire.io/p/skill-video?to=/dashboard.html", then add the MCP server `https://postwire.io/api/mcp`
(HTTP, OAuth sign-in in the browser; bundled when this skill came with the PostWire plugin, so `/mcp` → sign in).

Getting the file to PostWire:

- With an API key: `POST https://postwire.io/api/media/upload-url` with `{"content_type":"video/mp4","size_bytes":N}`
  (`"multipart":true` over 50 MB: PUT each part's byte range to its own URL), `curl -X PUT --data-binary @final.mp4
  -H "Content-Type: video/mp4" "UPLOAD_URL"`, then `GET /api/media/finalize?path=PATH` → `media_url`.
- MCP only: `create_upload_link`, give the user the link and the full path of `final.mp4` to pick, then call
  `get_uploaded_file` until it returns `media_url`.

Before posting, `check_video_quality` with the `media_url` (`POST /api/media/probe` `{"url":...}`): it says whether
TikTok will keep the quality.

Then `post_to_social` (now) or `schedule_post` (`run_at`, or `"next_slot"` for the brand's queue): one native caption
per network in `per_platform` (TikTok short and conversational, Reels with 3-5 hashtags, Shorts with a `title` under 100
characters and `#Shorts`, LinkedIn a few lines of context). Ask who can see the TikTok post (`privacy`: public, friends
or private): TikTok wants the account owner to choose. Set `ai_generated: true` **only** when the footage or voice is
AI-made or realistically AI-altered (an AI avatar, a cloned voice, generated scenes): it puts TikTok's, YouTube's and
Instagram's own AI label on the post, and Instagram stops recommending realistic AI posts without it. Cutting
silences, captions and reframing are ordinary editing: leave it off.

Results carry each post's link; TikTok and Instagram videos are still processing at first: `get_post_status` with the
returned id gives the link once it is live. Free plan: one post goes to 2 networks; the result says which ones were
held and how to send the rest.

| Step | MCP tool | REST |
|---|---|---|
| Account and networks | `my_account` | `GET /api/me` |
| Upload page for the user | `create_upload_link` | `POST /api/media/upload-link` |
| Direct upload | | `POST /api/media/upload-url`, `GET /api/media/finalize` |
| Quality check | `check_video_quality` | `POST /api/media/probe` |
| Publish now | `post_to_social` | `POST /api/post` |
| Schedule | `schedule_post` | `POST /api/schedule` |
| Status and link | `get_post_status` | `GET /api/post/status` |

REST calls go to `https://postwire.io` with `Authorization: Bearer YOUR_API_KEY`.

## What not to do

- Never upload the user's video to any editing service: the point of this skill is that it stays on their machine
  until they choose to publish it.
- Never post without the user seeing the final file or its frames, unless they said to post it without looking.
- Never invent a hook the video does not deliver: the hook must be said or shown in the clip.
