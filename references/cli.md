# ImageGen CLI Usage (Stability AI)

The `scripts/image_gen.py` script provides a command-line interface for batch generation and explicit model control using Stability AI.

## Setup
Ensure `STABILITY_KEY` is set in your environment.
```bash
export STABILITY_KEY="your-key-here"
```

## Basic Generation
```bash
python scripts/image_gen.py generate --prompt "A minimalist tech icon" --aspect-ratio 1:1 --out assets/icon.png
```

## Prompt Augmentation
By default, the CLI augments prompts into a structured spec. To disable:
```bash
python scripts/image_gen.py generate --prompt "Raw prompt" --no-augment
```

## Batch Generation
Create a `jobs.jsonl` file:
```text
{"prompt": "A futuristic car", "aspect_ratio": "16:9"}
{"prompt": "A cyberpunk street", "model": "sd3-large"}
```

Run the batch:
```bash
python scripts/image_gen.py generate-batch --input jobs.jsonl --out-dir output/batch/
```

## Downscaling
Automatically create a web-optimized version:
```bash
python scripts/image_gen.py generate --prompt "Hero image" --downscale-max-dim 1024
```
This writes `output.png` and `output-web.png`.
