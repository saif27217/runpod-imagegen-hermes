---
name: runpod-imagegen-hermes
description: "Image generation via RunPod Stable Diffusion (Automatic1111) endpoint. Supports custom prompts, negative prompts, resolution, steps, guidance scale, seed, and batch generation."
version: 1.0.0
author: Sak + Lazer
source: https://github.com/saif27217/runpod-imagegen-hermes
---

# RunPod Image Generation for Hermes

Generate images via a RunPod serverless endpoint running Automatic1111 Stable Diffusion.

## Endpoint

`187vrz5cvrrxl6` — Automatic1111 SD on RunPod

## Files

- `scripts/rp_img_submit.py` — submit image generation job
- `scripts/rp_img_status.py` — poll job status
- `scripts/rp_img_save.py` — download base64 image and save as PNG
- `scripts/rp_img_complete.sh` — all-in-one submit→poll→save
- `references/api-quirks.md` — endpoint format and response shape
- `references/cold-start.md` — warm-up behavior

## Quick start

### Single image
```bash
python3 scripts/rp_img_submit.py --prompt "a photo of an astronaut riding a horse on mars" --width 512 --height 512
```

### 3:4 portrait
```bash
python3 scripts/rp_img_submit.py --prompt "beautiful woman, cinematic lighting" --width 480 --height 640
```

### 16:9 landscape
```bash
python3 scripts/rp_img_submit.py --prompt "mountains at sunset" --width 768 --height 432
```

### All-in-one
```bash
bash scripts/rp_img_complete.sh --prompt "a woman" --output ./image.png
```

## Input parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `prompt` | (required) | Text prompt |
| `negative_prompt` | `""` | What to avoid |
| `width` | 512 | Image width |
| `height` | 512 | Image height |
| `num_inference_steps` | 20 | Diffusion steps |
| `guidance_scale` | 7.5 | CFG scale |
| `seed` | -1 | Random seed (-1 = random) |
| `batch_size` | 1 | Number of images |

## Output

- Format: PNG
- Response: `{"images": ["<base64>"], "info": "...", "parameters": "..."}`
- Saved to: `/tmp/runpod_image.png` (or custom path)

## Cold start

Same as other RunPod endpoints: first request may take 1–2 min. Worker warm-up is fast. Subsequent requests complete in ~15–30s.

## NSFW

Whether NSFW is allowed depends on the model loaded on the endpoint (not the code). If the model has filters, it will refuse. If not, it will generate.

## Verified

- Tested with SD model
- Confirmed: real image generation, not hardcoded
- Output: h264/pNG, correct resolution, correct prompt adherence
