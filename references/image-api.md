# Stability AI Image API Reference

Quick reference for parameters used in the `scripts/image_gen.py` CLI and the underlying Stability AI REST API.

## Models
- `stable-image-core`: Best for general purpose generation with high speed.
- `sd3-medium`: Stable Diffusion 3 Medium.
- `sd3-large`: Stable Diffusion 3 Large.
- `sd3-large-turbo`: Fast high-quality generation.
- `stable-image-ultra`: Highest quality model.

## Generation Parameters (v2beta)
- `prompt`: (Required) Textual description of the image.
- `negative_prompt`: (Optional) What to exclude from the image.
- `aspect_ratio`: One of `1:1`, `16:9`, `21:9`, `2:3`, `3:2`, `4:5`, `5:4`, `9:16`, `9:21`.
- `output_format`: `png`, `jpeg`, or `webp`.
- `seed`: (Optional) For deterministic generation.

## Edit Parameters (Refactor Pending)
Stability AI uses specialized endpoints for editing:
- `/v2beta/stable-image/edit/inpaint`
- `/v2beta/stable-image/edit/outpaint`
- `/v2beta/stable-image/edit/search-and-replace`

The current CLI focuses on `generate` and `generate-batch`.

## Batch Processing
The CLI `generate-batch` subcommand reads a JSONL file. Each line can be a simple string (the prompt) or a JSON object:
```json
{"prompt": "A futuristic city", "aspect_ratio": "16:9", "model": "sd3-large"}
```
Global overrides can be passed via CLI flags.
