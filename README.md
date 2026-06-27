# runpod-imagegen-hermes

Image generation via RunPod Stable Diffusion (Automatic1111) endpoint for Hermes Agent.

## What it does

- Submit image generation jobs to a RunPod SD endpoint
- Poll until completion
- Download base64-encoded PNG
- Support for custom prompts, negative prompts, resolution, steps, CFG, seed

## Endpoint

`187vrz5cvrrxl6` — Automatic1111 Stable Diffusion on RunPod

## Quick start

```bash
python3 scripts/rp_img_submit.py --prompt "a photo of an astronaut riding a horse on mars"
python3 scripts/rp_img_status.py --run-id <RUN_ID>
python3 scripts/rp_img_save.py --run-id <RUN_ID> --output ./image.png
```

Or all-in-one:
```bash
bash scripts/rp_img_complete.sh --prompt "beautiful woman, cinematic lighting" --width 480 --height 640 --output ./image.png
```

## Input parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `prompt` | (required) | Text prompt |
| `negative_prompt` | `blurry, bad quality` | What to avoid |
| `width` | 512 | Image width |
| `height` | 512 | Image height |
| `num_inference_steps` | 20 | Diffusion steps |
| `guidance_scale` | 7.5 | CFG scale |
| `seed` | -1 | Random seed (-1 = random) |
| `batch_size` | 1 | Number of images |

## Common resolutions

- 512×512 (square)
- 480×640 (3:4 portrait)
- 640×480 (4:3 landscape)
- 768×432 (16:9 landscape)
- 432×768 (9:16 portrait)

## Cold start

Same as other RunPod endpoints: first request may take 1–2 min. Worker warm-up is fast. Subsequent requests complete in ~15–30s.

## NSFW

Whether NSFW is allowed depends on the model loaded on the endpoint (not the code). If the model has filters, it will refuse. If not, it will generate.

## Verified

- Tested with SD model
- Confirmed: real image generation, not hardcoded
- Output: PNG, correct resolution, correct prompt adherence
