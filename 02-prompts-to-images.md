# Step 2: Prompts → Images (`02-prompts-to-images.md`)

Reusable task specification for generating, auditing, and selectively regenerating chapter images from a Step 1 manifest (`prompts.json`) using [prompts2img](prompts2img) against a running KoboldCpp server. Chapter `.md` files are **not** modified here — embedding runs separately in [03-inject-images.md](03-inject-images.md).

---

## Configuration Variables

```yaml
MANIFEST: "prompts.json"              # Produced by Step 1 (01-md-to-prompts.md)
OUTPUT_DIR: ""                        # Optional override via --output-dir (defaults to images_dir in manifest)
BASE_URL: "http://127.0.0.1:5001"     # KoboldCpp base URL (local or tunnel)
PRESET: "z-image-turbo"               # z-image-turbo | flux-klein | sdxl | sd15
WIDTH: 768                            # Optional override via --width
HEIGHT: 480                           # Optional override via --height
TEST_CHAPTER: 1                       # Always render 1 chapter first to verify quality
```

---

## Task Instructions for the AI

### 1. Check Server, Available Models & Warnings
Before generating anything, verify the KoboldCpp server capabilities and active image model:

```bash
curl -s http://127.0.0.1:5001/api/extra/version
curl -s http://127.0.0.1:5001/sdapi/v1/sd-models
curl -s http://127.0.0.1:5001/sdapi/v1/options
```

**Stop and warn the user immediately if any of these occur:**
- Server is unreachable or returns an error.
- `txt2img` is `false` (only a text LLM is loaded — ask the user to switch Colab/KoboldCpp to an image model).
- The loaded model does **not** match `PRESET` (e.g., `flux-2-klein-4b` loaded while `PRESET` is `z-image-turbo`, or an SDXL model loaded with turbo `steps: 8 / cfg: 1.0`).
- `llm`, `vision`, or `embeddings` is also `true` on a low-VRAM GPU (risk of slowdowns or OOM).
- Multiple models or unexpected checkpoints appear in `/sdapi/v1/sd-models`.

Once the model is confirmed, run a dry-run to inspect the manifest queue:

```bash
./prompts2img prompts.json --base-url http://127.0.0.1:5001 --preset z-image-turbo --dry-run
```

Match `--preset` to the detected model:
- `z-image-turbo` → `steps: 8, cfg_scale: 1.0`
- `flux-klein` → `steps: 4, cfg_scale: 1.0`
- `sdxl` → `steps: 25, cfg_scale: 6.0`
- `sd15` → `steps: 24, cfg_scale: 7.0`

### 2. Render Test Chapter & Audit
```bash
./prompts2img prompts.json --chapter 1 --preset z-image-turbo --skip-existing
```
Inspect the generated PNGs for:
- Character/age consistency (watch for over-aging or hair-color bleed in 2-person shots)
- Framing contradictions or blended locations
- Off-screen elements leaking into the frame (e.g., phone-screen subjects appearing in the room)
- Literal misreads of idioms (e.g., `"opera box"` rendered as a bathtub)
- Garbled text, wrong finger counts, duplicate subjects, or anatomical issues

If an image has an issue, fix **only** that entry's `prompt` in `prompts.json` (preserving `marker` untouched!) and regenerate just that ID:

```bash
./prompts2img prompts.json --id ch01_02 --preset z-image-turbo
```

### 3. Render Remaining Chapters
Render chapter-by-chapter or in small batches (using `--skip-existing` so runs are safely resumable):

```bash
./prompts2img prompts.json --preset z-image-turbo --skip-existing
```

Audit each batch, refine weak prompts if needed, and re-run only the failed/weak IDs with `--id`.

### 4. Finish & Hand Off to Step 3
When all images are rendered and visually audited in `<IMAGES_DIR>/gallery.html`, summarize the final count (rendered / skipped / regenerated IDs) and **stop without modifying any chapter `.md` files**.

When ready to embed the images into chapters, run Step 3 separately using [03-inject-images.md](03-inject-images.md).

---

## Starter Prompt

```text
Execute 02-prompts-to-images.md:
- MANIFEST: prompts.json
- BASE_URL: http://127.0.0.1:5001
- PRESET: z-image-turbo

Check the active model, render Chapter 1 first for visual audit, fix any weak prompts
(keeping markers intact), then render remaining chapters and summarize gallery.html.
Do NOT modify any chapter markdown files (Step 3 runs separately via 03-inject-images.md).
```
