---
name: edit-video
description: "Edit a raw talking video into ready-to-post shorts on the user's own computer, for free: removes silences, filler words (um, uh, eh, mmm) and repeated takes on the transcript, word-by-word animated captions in 8 styles, a hook line, face-tracking reframe, punch-in zooms, B-roll, logo and brand colours, music that ducks under the voice, loudness at -14 LUFS, and one render per platform (TikTok, Reels, Shorts, Facebook, LinkedIn 4:5, square, YouTube 16:9) with each app's buttons kept clear. Finds the best clips in a long recording. Then publishes everything through PostWire in the same step. Runs ffmpeg and a local Whisper model: no upload to an editing service, no credits, no watermark. Use when the user wants to cut silences or ums, add subtitles or captions, turn a long video, podcast or webinar into shorts or reels, reframe a landscape video to vertical, make a talking-head video punchier, or 'edit this and post it'."
license: MIT-0
compatibility: Agents that can run shell commands on the user's machine (Claude Code, Codex, Cursor, Gemini CLI, OpenClaw). Uses the open-source pwedit engine (github.com/Perufitlife/pwedit), ffmpeg and Python 3.9+. Publishing needs a PostWire account; the Free plan works with the limits stated below.
metadata:
  version: "2.0.0"
  updated: "2026-12-10"
  author: PostWire
  homepage: https://postwire.io/mcp/
---

# Edit video

Raw recording in; out come shorts that hold attention: no dead air, ums or flubbed takes, captions that move with the
voice, a hook, the face kept in frame, and one file per platform sized for that app's buttons. When the user wants,
the same shorts go live on their networks with the links. Everything is edited on the user's machine.

Disclosure: this skill is published by PostWire, the tool it posts through. Editing works without PostWire; say so if
the user only wants the files.

The engine is **pwedit** (https://github.com/Perufitlife/pwedit, MIT-0, same publisher): one Python file with
bundled open-licence fonts and a face model. Below, `pwedit` means `python <pwedit folder>/pwedit.py`.

## 0. Check the tools (once)

pwedit is a separate program the user installs. If it is not on the machine, do not download or install it: give the
user its page, https://github.com/Perufitlife/pwedit (section Install), and wait until they say it is there. Then run:

```
pwedit doctor
```

It ends in `READY` or names what is missing: ffmpeg (with libass) or a Python package. Tell the user what it names and
let them install it. The first transcription downloads a ~460 MB
speech model; it runs on CPU. Work in a new folder next to the source (`<name>-edit/`); never overwrite the user's
original.

## 1. Transcribe (word timings)

```
pwedit transcribe IN.mp4 work [--lang es]
```

Writes `work/words.json`. Leave `--lang` out to detect it. Read the text back and fix mishearings of names and brands
in `words.json` before going on: captions are built from it.

## 2. Long recording? Find the clips

```
pwedit clips work [--min 20 --max 60 --top 5]
```

Ranks moments that stand alone: they open on a claim, number, question or hook phrase, end on a full sentence, and
have a clean pace with no fillers. It is a heuristic: read each candidate's text and judge it yourself. Show the user
the best 2-3 (start-end, first line, why it works) and let them pick unless they said "just do it". Each clip is then
planned with `--start/--end`.

## 3. Plan the cuts (on the transcript, not on volume)

```
pwedit plan IN.mp4 work [--start 312.4 --end 361.0] [--max-pause 0.35] [--keep-fillers] [--keep-retakes]
```

Writes `work/plan.json` and prints what it removed:

- **pauses** longer than `--max-pause` are closed to a natural beat; cut edges are moved on the waveform so no word is
  clipped and both picture and sound cut on the same frame;
- **filler sounds** (um, uh, eh, mmm, erm…) always; "este", "like" and "tipo" only when said as a filler (followed by
  a comma or "..."), so "I like it" stays;
- **retakes**: when the speaker restarts a sentence, the abandoned attempt is dropped and the last take kept.

**Check every retake it lists.** If one was not a retake, run plan again with `--keep-retakes` or edit `keep` (a list
of `[start, end]` source seconds) by hand. Do not use `silencedetect` cuts instead: they clip word endings and leave
the ums in.

## 4. Write EDIT.json

```json
{
  "source": "IN.mp4",
  "work": "work",
  "out": "out",
  "name": "launch",
  "platforms": ["tiktok", "reels", "shorts", "linkedin", "youtube"],
  "captions": { "preset": "bold", "emphasis": ["three", "free"] },
  "hook": { "text": "Stop posting at 9 AM", "duration": 2.8 },
  "zoom": "both",
  "sfx": true,
  "broll": [ { "file": "screen.mp4", "at": 7.0, "dur": 2.5 } ],
  "music": { "file": "bed.mp3", "volume_db": -16, "duck": true },
  "progress": "bottom",
  "brand": "brand.json"
}
```

Only `source` is required; paths are relative to EDIT.json. `keep` comes from `work/plan.json` unless EDIT.json has its
own `keep` (several clips: give each clip's EDIT file its `keep`, or render each before planning the next).

| Key | Values | Default |
|---|---|---|
| `platforms` | see the table below; aliases `instagram`, `ig`, `yt`, `x` | `["tiktok"]` |
| `captions.preset` | `bold` `box` `karaoke` `neon` `impact` `clean` `headline` `mrclean`, or `none` | `bold` |
| `captions.emphasis` | words that get the highlight colour and a punch-in | none |
| `captions.scale` / `y` | size factor / vertical centre as a fraction of the height | per platform |
| `captions.uppercase`, `max_words`, `max_chars`, `highlight` | override the preset | preset |
| `hook.text` | one line, at most 7 words, in the video's language; it must be said or shown in the clip | none |
| `hook.duration`, `y`, `bg`, `color`, `scale` | hook timing and look | 2.8 s, white card |
| `reframe` | `auto` (face tracking, else centre), `face`, `center`, `blur`, `scale` | `auto` |
| `zoom` | `jumpcut` (alternates framing at cuts), `punch` (on emphasis words), `both`, `none` | `jumpcut` |
| `sfx` | soft whoosh on each punch-in | `false` |
| `broll` | `[{file, at, dur}]`: cutaway over the main shot at output time `at`; the voice keeps playing | none |
| `music` | `{file, volume_db, duck}`: loops under the voice and ducks while it speaks | none |
| `progress` | `top`, `bottom` (just above the app's buttons), `edge` (last pixels), or omit | none |
| `fps`, `crf` | output frame rate / quality | source fps (max 60) / 19 |

**brand.json** (one per brand, reused on every video):

```json
{ "accent": "#7C3AED", "accent2": "#FFE14D", "caption_preset": "box", "logo": "PATH_TO_YOUR_LOGO",
  "logo_pos": "top-right", "logo_width": 0.14, "hook_bg": "#FFFFFF", "hook_fg": "#111111" }
```

`accent` colours the `box` and `headline` highlights and the progress bar; `caption_highlight` overrides every
preset's highlight colour; `logo_pos` is `top-left`, `top-right`, `bottom-left` or `bottom-right` and always stays
inside the app's safe area.

Caption styles (`pwedit presets`):

| Preset | Look | Fits |
|---|---|---|
| `bold` | heavy white caps, spoken word turns yellow and pops | most talking heads |
| `box` | spoken word on a rounded box in the brand colour | busy footage, brands |
| `karaoke` | sentence case, words light up as they are said | podcasts, calm explainers |
| `neon` | tall condensed caps, spoken word glows | fitness, gaming, energy |
| `impact` | one huge word at a time with a punch-in | fast hooks, under 20 s |
| `clean` | two-line sentences on a soft dark bar | LinkedIn, B2B, interviews |
| `headline` | Bebas caps, red bar under the spoken word | news, explainers |
| `mrclean` | wide black caps, spoken word in cyan | tech, product demos |

Captions break at sentence ends and commas, never run across a sentence, and balance two lines.

Platforms (each rendered with captions, hook and logo clear of that app's own buttons):

| Name | Size | For |
|---|---|---|
| `tiktok` | 1080x1920 | TikTok |
| `reels` | 1080x1920 | Instagram Reels |
| `shorts` | 1080x1920 | YouTube Shorts |
| `facebook` | 1080x1920 | Facebook Reels |
| `linkedin` | 1080x1350 | LinkedIn feed (4:5) |
| `square` | 1080x1080 | X, Bluesky, Facebook feed |
| `youtube` | 1920x1080 | YouTube long-form, horizontal |

## 5. Render: a preview first, then the files

```
pwedit render EDIT.json --preview
pwedit render EDIT.json
```

`--preview` is half size and fast. The audio master is made once (cuts with 12 ms fades so there are no clicks, low
rumble removed, gentle compression, music ducked under the voice, two-pass loudness to -14 LUFS, true peak -1 dB) and
every platform is rendered from it. Output in `out/`: `<name>_<platform>.mp4` and a contact sheet image `<name>_<platform>_sheet` for
each. `PWEDIT_KEEP=1` keeps the temporary folder when debugging.

## 6. Look before you hand it over

Open **every** `*_sheet` image: six frames across the video with the app's own buttons and text shaded red. Check the
face is in frame, captions are spelled right and outside the red, the hook is readable, and B-roll lands on the words
it illustrates. Fix EDIT.json and render again before showing the user. A shot with no face (screen, slides) is
centred on purpose; use `"reframe": "blur"` when the whole width matters. `pwedit sheet VIDEO.mp4 OUTPUT_IMAGE --zones
tiktok` makes a sheet for any video.

Hand over the files with: length before and after, what was removed (pauses, fillers, retakes), the hook used. If the
user only wanted the files, stop here.

## 7. Publish it

Connection: PostWire MCP tools present (`my_account`, `post_to_social`…)? Call `my_account`. A PostWire API key instead?
Use the REST calls below, never print the key. Neither: tell the user once: "I'll post through PostWire. Free account,
no card: https://postwire.io/p/skill-video?to=/dashboard.html", then add the MCP server `https://postwire.io/api/mcp`
(HTTP, OAuth sign-in in the browser; bundled when this skill came with the PostWire plugin, so `/mcp` → sign in).

Getting each file to PostWire:

- With an API key: `POST https://postwire.io/api/media/upload-url` with `{"content_type":"video/mp4","size_bytes":N}`
  (`"multipart":true` over 50 MB: PUT each part's byte range to its own URL), `curl -X PUT --data-binary @FILE.mp4
  -H "Content-Type: video/mp4" "UPLOAD_URL"`, then `GET /api/media/finalize?path=PATH` → `media_url`.
- MCP only: `create_upload_link`, give the user the link and the full path of the file to pick, then call
  `get_uploaded_file` until it returns `media_url`.

Before posting, `check_video_quality` with the `media_url` (`POST /api/media/probe` `{"url":...}`): it says whether
TikTok will keep the quality.

Then `post_to_social` (now) or `schedule_post` (`run_at`, or `"next_slot"` for the brand's queue). Send each platform
its own file: the 9:16 one to TikTok, Reels and Shorts, `linkedin` to LinkedIn, `youtube` to a YouTube long-form
upload (one call per file when they differ). Write one native caption per network in `per_platform` (TikTok short and
conversational, Reels with 3-5 hashtags, Shorts with a `title` under 100 characters and `#Shorts`, LinkedIn a few
lines of context). Ask who can see the TikTok post (`privacy`: public, friends or private): TikTok wants the account
owner to choose. Set `ai_generated: true` **only** when the footage or voice is AI-made or realistically AI-altered
(an AI avatar, a cloned voice, generated scenes); cuts, captions, zooms and reframing are ordinary editing: leave it
off.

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
- Never post before the user has seen the files or their sheets, unless they said to post without looking.
- Never invent a hook the video does not deliver: the hook must be said or shown in the clip.
- Never remove a sentence that carries meaning to make the video shorter; only pauses, fillers and abandoned takes go.
