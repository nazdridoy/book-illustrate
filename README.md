# Book Illustration Pipeline

A minimal, reusable 3-step workflow for turning any EPUB-exported Markdown book into cohesive, **non-explicit** narrative illustrations using an AI assistant + a local or Colab KoboldCpp image server.

```text
EPUB -> markdown/ -> [Step 1: AI] -> prompts.json -> [Step 2: prompts2img] -> markdown/images/ -> [Step 3: injectimg] -> illustrated markdown/
```

---

## Working Project Layout

What your workspace looks like during a real book run:

```text
book-illustrate/
├── 01-md-to-prompts.md        # Step 1 AI task guide
├── 02-prompts-to-images.md    # Step 2 AI task guide
├── 03-inject-images.md        # Step 3 AI task guide
├── prompts2img                # Step 2 CLI
├── injectimg                  # Step 3 CLI
├── characters.json            # Optional shared cast sheet (for multi-book series)
├── prompts.json               # Generated in Step 1 (prompts + verbatim markers)
└── book/                      # Your EPUB-exported Markdown chapters
    ├── 01-cover.md
    ├── 02-chapter-1.md        # Updated in Step 3 with ![beat](images/ch01_01.png)
    ├── 03-chapter-2.md
    └── images/                # Generated in Step 2
        ├── ch01_01.png
        ├── ch01_02.png
        └── gallery.html       # Live contact sheet for visual audit
```

---

## Files

| File | Purpose |
|---|---|
| [01-md-to-prompts.md](01-md-to-prompts.md) | Step 1 AI task guide — read chapters, pick beats, write non-explicit prompts + verbatim injection markers to `prompts.json` |
| [02-prompts-to-images.md](02-prompts-to-images.md) | Step 2 AI task guide — check server/model, render test chapter, audit `gallery.html`, fix & re-render weak IDs (does not edit chapters) |
| [03-inject-images.md](03-inject-images.md) | Step 3 AI task guide — separate safety-gated injection with `--check`, `--dry-run`, manual approval, and rollback |
| [prompts2img](prompts2img) | Step 2 CLI — sends `prompts.json` to KoboldCpp `/sdapi/v1/txt2img` (Python stdlib only) |
| [injectimg](injectimg) | Step 3 CLI — injects `![beat](images/<file>)` into chapters using preserved `marker` anchors (Python stdlib only) |
| `book/` | Default drop-in folder for your chapter `.md` files (renders save into `book/images/`) |
| [examples/1984-by-george-orwell/](examples/1984-by-george-orwell/) | Full reference example — `1984/` (23 illustrated chapters, 72 PNGs, `images/gallery.html`) and `1984.json` |

---

## Quick Start

Drop your chapter `.md` files into `book/` and follow the 3 steps below. All workflow files target `book/`, `book/images/`, and `prompts.json` by default.

### 1. Generate Prompts (AI Task)
Give [01-md-to-prompts.md](01-md-to-prompts.md) to your AI assistant:

```text
Execute 01-md-to-prompts.md:
- BOOK_DIR: book
- IMAGES_DIR: book/images
- OUTPUT_MANIFEST: prompts.json
- CHARACTERS_FILE: characters.json
- IMAGES_PER_CHAPTER: 2

Complete inventory, character sheet, beat selection with verbatim injection markers,
and non-explicit narrative prompts. Run ./injectimg prompts.json --check and report
the summary without modifying any chapter markdown files.
```

This creates `prompts.json` containing the character cast sheet, selected beats, non-explicit prompts, and verbatim `marker` anchors. Chapter `.md` files are **not** modified in this step.

Validate all markers **before** spending GPU time:

```bash
./injectimg prompts.json --check
```

*(For multi-book series, set `CHARACTERS_FILE: "characters.json"` in `01-md-to-prompts.md` to keep character looks consistent across sequels.)*

### 2. Render Images (AI Task or `prompts2img`)
You can either give [02-prompts-to-images.md](02-prompts-to-images.md) to your AI assistant to run the check → render → audit → fix loop (without editing any chapter files):

```text
Execute 02-prompts-to-images.md:
- MANIFEST: prompts.json
- BASE_URL: http://127.0.0.1:5001
- PRESET: z-image-turbo

Check server capabilities and the active image model first (stop and warn if anything
is mismatched or missing). Render Chapter 1 first for visual audit, fix any weak prompts
(keeping markers intact), then render remaining chapters and summarize gallery.html.
Do NOT modify any chapter markdown files (Step 3 runs separately via 03-inject-images.md).
```

Or run `prompts2img` directly. Start KoboldCpp with your image model (default `http://127.0.0.1:5001`), and verify the loaded model/capabilities first:

```bash
# Check server status & available image model
curl -s http://127.0.0.1:5001/api/extra/version
curl -s http://127.0.0.1:5001/sdapi/v1/sd-models
```

> **Warn / fix before rendering if:** `txt2img` is `false`, the server is unreachable, the active model doesn't match your `--preset`, or extra models (`llm`/`vision`/`embeddings`) are loaded alongside it on limited VRAM.

Then run:

```bash
# Preview queue without calling the API
./prompts2img prompts.json --preset z-image-turbo --dry-run

# Render Chapter 1 first to verify style & framing
./prompts2img prompts.json --chapter 1 --preset z-image-turbo --skip-existing

# Re-render a single adjusted prompt ID
./prompts2img prompts.json --id ch01_02 --preset z-image-turbo

# Render all remaining chapters (resumable)
./prompts2img prompts.json --preset z-image-turbo --skip-existing

# Custom remote / Colab tunnel URL
./prompts2img prompts.json --base-url https://xxxx.trycloudflare.com --preset z-image-turbo --skip-existing
```

**Built-in `--preset` defaults:**

| Preset | `steps` | `cfg_scale` |
|---|---|---|
| `z-image-turbo` | `8` | `1.0` |
| `flux-klein` | `4` | `1.0` |
| `sdxl` | `25` | `6.0` |
| `sd15` | `24` | `7.0` |

After each saved image, `prompts2img` updates `<IMAGES_DIR>/gallery.html` live — a lightweight side-by-side contact sheet so you can visually audit progress mid-batch (disable with `--no-gallery`).

### 3. Inject Images Into Chapters (AI Task or `injectimg`)
This is the **only** step that modifies chapter `.md` files, so it lives in its own safety-gated task ([03-inject-images.md](03-inject-images.md)):

```text
Execute 03-inject-images.md:
- MANIFEST: prompts.json
- REL_PREFIX: images

Run ./injectimg prompts.json --check and ./injectimg prompts.json --dry-run first,
summarize the planned edits (inserted, skipped, missing images/markers), and wait for
my explicit confirmation before modifying any chapter markdown files.
```

Or run `injectimg` directly after reviewing `gallery.html`:

```bash
./injectimg prompts.json --check
./injectimg prompts.json --dry-run
./injectimg prompts.json
```

To cleanly undo injection using the same manifest:

```bash
./injectimg prompts.json --remove --dry-run
./injectimg prompts.json --remove
```

---

## Marker Contract (`prompts.json`)

Every image entry preserves a `marker` object so Step 3 stays accurate even if line numbers change:

```json
"marker": {
  "placement": "after",
  "anchor": "exact verbatim snippet from chapter markdown",
  "line_hint": 8
}
```

`injectimg` matches `anchor` verbatim first (picking the match closest to `line_hint` if repeated), and falls back to `line_hint` only if the anchor text was edited. Existing links are skipped automatically.

---

## Full Example (`examples/1984-by-george-orwell/`)

See [examples/1984-by-george-orwell/](examples/1984-by-george-orwell/) for a complete end-to-end reference run on *Nineteen Eighty-Four*:
- `examples/1984-by-george-orwell/1984.json` — 23 chapters, 72 cohesive brutalist-dystopian prompts + cast sheet + verbatim markers
- `examples/1984-by-george-orwell/1984/images/` — all 72 rendered PNGs (`z_image_turbo-Q4_0`, `768x480`) + [gallery.html](examples/1984-by-george-orwell/1984/images/gallery.html)
- `examples/1984-by-george-orwell/1984/*.md` — final chapters with all 72 image links injected

Verify it directly with:

```bash
./injectimg examples/1984-by-george-orwell/1984.json --check
```

---

## Companion Tools

Optional utilities from [nazutils](https://github.com/nazdridoy/nazutils) that pair seamlessly with this pipeline:

- **[Epub2md](https://github.com/nazdridoy/nazutils/blob/main/Epub2md)** — converts `.epub` files into chapter Markdown files ready to drop into `book/` (e.g., `epub2md mybook.epub -o book --frontmatter -i`).
- **[Mdweb](https://github.com/nazdridoy/nazutils/blob/main/Mdweb)** — serves `book/` as a clean local web reader with chapter sidebar, themes, and inline image rendering (e.g., `mdweb book`).

---

## Requirements

- Python 3.8+ (standard library only — no `pip install`).
- Running KoboldCpp instance with an image model loaded for Step 2.
