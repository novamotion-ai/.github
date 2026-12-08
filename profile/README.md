# Nova Motion — Direct-Source AI Video Model API

Unified, OpenAI-SDK-compatible async REST API for production AI video generation across **5 frontier model families** — operated by **Jenyon Technology Limited** (Hong Kong, UBI `81737872`).

- **Website & Pricing:** https://novamotion.ai
- **Interactive API Docs & OpenAPI 3.1:** https://novamotion.ai/docs · https://novamotion.ai/openapi.json
- **Developer Console:** https://console.novamotion.ai
- **Unified API Base URL:** `https://api.novamotion.ai/v1`
- **Updates:** [@NovaMotionAI](https://x.com/NovaMotionAI) · `support@novamotion.ai`

---

## Verified Pay-As-You-Go USD/Second Rates

| Model Family | Flagship Model | Resolution & Duration | Nova Motion | vs Official / fal.ai |
|---|---|---|---:|---:|
| **Seedance** | `seedance-2.5` | 480p Draft · 720p · 1080p · 4K (4–30s) | **$0.119/s** (720p) | **−74.8% vs fal.ai** |
| **Kling 4.0 HDR** | `kling-4.0` | 720p · 1080p · Native 4K HDR (3–30s, Free HDR + 3× Audio Ref) | **$0.299/s** (4K HDR) | **−52.3% vs fal.ai** |
| **HappyWan 45s** | `happywan` | 480p · 720p · 1080p (4–45s, up to 70 multimodal refs, 5 modes) | **$0.050/s** (720p) | **−50.0% vs Official & fal.ai** |
| **HappyWan Prime** | `happywan-prime` | 480p · 720p · 1080p (2–45s, audio-only driving, 0.60× ref billing) | **$0.099/s** (720p) | Priority 45s Lane |
| **Wan 3.0** | `wan-3.0` | 480p · 720p · 1080p (2–30s) | **$0.029/s** (480p) | **−42.0% vs Official & fal.ai** |
| **MAGI-2** | `magi-2` | 1080p (4–30s, all ref images/videos/audio $0) | **$0.065/s** (1080p) | **−18.8% vs Official** |

- **$0.00 charged on failed renders** (automatic full hold release)
- **Exact per-second settlement** (pre-hold worst case, instant micro-USD refund of unused seconds)
- **30-day renewable signed CDN delivery** (`cdn.novamotion.ai`)

---

## 3-Line Quickstart (Official OpenAI Python SDK)

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["NOVAMOTION_API_KEY"],
    base_url="https://api.novamotion.ai/v1",
)

video = client.videos.create(
    model="happywan",
    prompt="Continuous 35mm anamorphic Steadicam tracking shot through a neon transit concourse in rain",
    size="1280x720",
    seconds="15",
)
print(video.id, video.status)
```

## Public Repositories

- **[ComfyUI-NovaMotion](https://github.com/novamotion-ai/ComfyUI-NovaMotion)** — Zero-dependency ComfyUI nodes + starter JSON workflows
- **[novamotion-sdks](https://github.com/novamotion-ai/novamotion-sdks)** — TypeScript & Python SDKs, n8n workflow nodes, and OpenAPI 3.1 spec
