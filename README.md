# Seedance 2.6 Flash API — Python SDK & Developer Guide

[![Powered by MuAPI](https://img.shields.io/badge/Powered%20by-MuAPI-6366f1?style=flat-square)](https://muapi.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Status:** Seedance 2.6 Flash is **live** on [MuAPI](https://muapi.ai/seedance-2.6-flash) with six endpoints: text-to-video, image-to-video, first and last frame, reference-to-video, video edit and video extend. Generate 4–30 second clips at 720p or 1080p with native synchronized audio.

Developer guide for the **Seedance 2.6 Flash API** (Seedance 2.6 Flash by ByteDance) through [MuAPI](https://muapi.ai/seedance-2.6-flash). Flash is the faster, cheaper Seedance 2.6 tier and uses the same async submit-and-poll workflow as [Seedance-2.6-API](https://github.com/Anil-matcha/Seedance-2.6-API). Get a key at [muapi.ai/access-keys](https://muapi.ai/access-keys).

▶ [Watch the tutorial](https://youtu.be/Rh16ObF2q-c) · 🎬 [Try it in the playground](https://muapi.ai/playground/seedance-2.6-flash-intl-text-to-video)

## Endpoints

All endpoints are `POST https://api.muapi.ai/api/v1/<endpoint>` with an `x-api-key` header.

| Endpoint | Mode | Key inputs |
| --- | --- | --- |
| `seedance-2.6-flash-intl-text-to-video` | Text to video | `prompt`, `aspect_ratio` |
| `seedance-2.6-flash-intl-image-to-video` | Image to video | `prompt`, `image_url` |
| `seedance-2.6-flash-intl-first-last-frame` | First and last frame | `prompt`, `images_list` (exactly 2: first, last) |
| `seedance-2.6-flash-intl-reference-to-video` | Reference to video | `prompt`, `images_list` (≤30), `videos_list` (≤10), `audios_list` (≤10), `aspect_ratio` |
| `seedance-2.6-flash-intl-video-edit` | Video edit | `prompt`, `video_url`, optional `images_list` (≤30), `audios_list` (≤10). Output keeps the source length |
| `seedance-2.6-flash-intl-video-extend` | Video extend | `prompt`, `video_url`, `duration` (new footage), optional `last_image` |

Common fields: `resolution` (`720p` default, `1080p`), `duration` (4–30 seconds, default 5; not used by video edit), `generate_audio` (default `true`), `seed` (optional), `high_bitrate` (optional), `webhook_url` (optional). `aspect_ratio` accepts `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`. In reference prompts, refer to assets in order as `@Image1`, `@Video1`, `@Audio1`.

## Pricing

Billed per second. A standing **10% discount** applies by default: list price struck through, you pay the discounted rate.

| Resolution | No reference video | With reference / source video |
| --- | --- | --- |
| 720p | ~~$0.16/s~~ **$0.144/s** | ~~$0.095/s~~ **$0.0855/s** |
| 1080p | ~~$0.32/s~~ **$0.288/s** | ~~$0.19/s~~ **$0.171/s** |

- A 5-second 720p clip costs $0.72 (list $0.80); a 5-second 1080p clip costs $1.44 (list $1.60).
- With reference or source video, the video rate applies over billed input plus output seconds. Each reference clip counts at least 2 seconds, lengths are added and rounded up (capped at 30 seconds), and billed input is at least two thirds of the requested output, rounded up. For example, a 2-second reference with a 5-second 720p output bills 4 + 5 = 9 seconds: $0.7695 (list $0.855).
- Reference images and audio add no charge.
- Video edit and video extend always bill the source video as reference footage.

## Quick start

```python
import os, time, requests

BASE = "https://api.muapi.ai/api/v1"
HEADERS = {"x-api-key": os.environ["MUAPI_API_KEY"], "Content-Type": "application/json"}

r = requests.post(f"{BASE}/seedance-2.6-flash-intl-text-to-video", headers=HEADERS, json={
    "prompt": "A cinematic tracking shot through a city park after rain, soft cloudy light",
    "resolution": "1080p", "duration": 8, "aspect_ratio": "16:9", "generate_audio": True,
})
request_id = r.json()["request_id"]

while True:
    res = requests.get(f"{BASE}/predictions/{request_id}/result", headers=HEADERS).json()
    if res["status"] in ("completed", "failed"):
        break
    time.sleep(5)
print(res["outputs"][0])
```

Image to video, with an optional webhook instead of polling:

```python
requests.post(f"{BASE}/seedance-2.6-flash-intl-image-to-video", headers=HEADERS, json={
    "prompt": "The camera slowly pushes in as leaves drift past",
    "image_url": "https://example.com/start.jpg",
    "resolution": "720p", "duration": 5,
    "webhook_url": "https://your-app.example.com/hooks/seedance-flash",
})
```

Video extend, continuing a clip toward an optional target frame:

```python
requests.post(f"{BASE}/seedance-2.6-flash-intl-video-extend", headers=HEADERS, json={
    "prompt": "The camera keeps pushing forward as the rain gets heavier",
    "video_url": "https://example.com/clip.mp4",
    "duration": 6, "resolution": "720p",
})
```

See the [video generation guide](https://muapi.ai/docs/video-generation) for the full workflow.

## Relaxed-moderation tier

The Spicy tier covers the same six modes with relaxed content moderation for mature creative work. Routes are `POST https://api.muapi.ai/api/v1/<endpoint>`:

- `seedance-2.6-flash-spicy-text-to-video`
- `seedance-2.6-flash-spicy-image-to-video`
- `seedance-2.6-flash-spicy-first-last-frame`
- `seedance-2.6-flash-spicy-reference-to-video`
- `seedance-2.6-flash-spicy-video-edit`
- `seedance-2.6-flash-spicy-video-extend`

They take the same parameters as the `seedance-2.6-flash-intl-*` routes and are priced 15% above list with no discount: $0.184/s at 720p and $0.368/s at 1080p without reference video, and $0.10925/s at 720p and $0.2185/s at 1080p with reference or source video. Provider terms apply.

## FAQ

**Is the Seedance 2.6 Flash API available?** Yes. All six endpoints are live on MuAPI through one API key.

**What resolutions and durations are supported?** 720p and 1080p, with 4–30 second clips and native synchronized audio.

**How is Flash different from Seedance 2.6?** Flash is the faster, lower-cost tier of Seedance 2.6 with the same six modes and parameters, at $0.16/s list for 720p without reference video.

**How do I get a Seedance 2.6 Flash API key?** Create a MuAPI key at [muapi.ai/access-keys](https://muapi.ai/access-keys) and send it as the `x-api-key` header. One key works for every model.

## Related Projects

- [Seedance 2.6 Flash on MuAPI](https://muapi.ai/seedance-2.6-flash) — landing page
- [Seedance 2.6 Flash playground](https://muapi.ai/playground/seedance-2.6-flash-intl-text-to-video) — try it in the browser
- [MuAPI video generation guide](https://muapi.ai/docs/video-generation) — shared async workflow
- [MuAPI API keys](https://muapi.ai/access-keys) — create a key
- [seedance-2.6-flash-mcp](https://github.com/Anil-matcha/seedance-2.6-flash-mcp) — MCP server
- [seedance-2.6-flash-comfyui](https://github.com/Anil-matcha/seedance-2.6-flash-comfyui) — ComfyUI nodes
- [n8n-nodes-seedance26-flash](https://github.com/Anil-matcha/n8n-nodes-seedance26-flash) — n8n node
- [Seedance-2.6-API](https://github.com/Anil-matcha/Seedance-2.6-API) — Seedance 2.6 guide
- [awesome-ai-video-models](https://github.com/Anil-matcha/awesome-ai-video-models) — video model hub

<sub>Keywords: Seedance 2.6 Flash, Seedance 2.6 Flash API, Seedance 2.6 Flash pricing, Seedance 2.6 Flash API key, Seedance 2.6 Flash vs Seedance 2.6.</sub>

> ⚠️ Output must comply with MuAPI's and the underlying provider's terms and applicable law.

## License

MIT. See [LICENSE](LICENSE).
