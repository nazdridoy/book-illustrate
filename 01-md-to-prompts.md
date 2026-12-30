# Step 1: Markdown Chapters → Image Prompts (`01-md-to-prompts.md`)

Reusable task specification for an AI assistant to read an EPUB-exported Markdown book directory, select key narrative beats, craft cohesive **non-explicit** image prompts, and save them with **exact injection markers** into a single manifest for Step 2 ([prompts2img](prompts2img)) and Step 3 ([injectimg](injectimg)).

---

## Configuration Variables

Edit these before giving this file to the AI:

```yaml
BOOK_DIR: "book"               # Directory containing chapter .md files
IMAGES_DIR: "book/images"      # Target directory where Step 2 will save PNGs
OUTPUT_MANIFEST: "prompts.json"     # Output JSON consumed by prompts2img & injectimg
CHARACTERS_FILE: ""                 # Optional per-series cast sheet JSON (e.g. "characters.json") — keep separate per series so books don't overwrite each other

IMAGES_PER_CHAPTER: 2               # Suggested target; use more for dense/long chapters, fewer for short ones
MIN_WORDS_FOR_EXTRA_IMAGE: 4500     # Rough threshold to consider +1 extra image

CONTENT_MODE: "sfw-narrative"       # Non-explicit, prestige-TV framing that preserves every story beat
STYLE_PROFILE: "cinematic editorial photography, moody warm lighting, shallow depth of field, 35mm film grain, realistic textures"
NEGATIVE_PROMPT: "blurry, low quality, deformed hands, extra fingers, distorted face, watermark, text, logo, oversaturated"

WIDTH: 768                          # Output width  (e.g. 768x480 for T4/sdclamped=768, or 1024x640)
HEIGHT: 480                         # Output height
```

---

## Task Instructions for the AI

### 1. Inventory & Cast Sheet
1. List all `.md` files in `BOOK_DIR` and identify **story chapter files** (skip cover, copyright, ToC, and outro unless requested).
2. Measure word counts and scene breaks (`***`, `---`, `* * *`).
3. Build a compact `characters` dictionary using **persistent visual traits only**:
   - Include approximate age, build, hair, signature features.
   - **Omit chapter-specific outfits** so default wardrobe does not bleed into later chapters (specify wardrobe per scene instead).
   - Use short lowercase IDs (e.g., `"protagonist"`, `"mentor"`).

### 2. Select Narrative Beats & Preserve Injection Markers
For each chapter:
- Choose ~`IMAGES_PER_CHAPTER` **visually distinct** moments (add +1 for long/multi-location chapters `>= MIN_WORDS_FOR_EXTRA_IMAGE`; use 1 for very short chapters).
- Prioritize establishing shots, turning points, emotional shifts, confrontations, and recurring props.
- **Never skip, censor, or alter the narrative** for mature/explicit chapters—frame them like a tasteful R-rated/HBO cut (doorways, lighting contrast, posture, expression, props, aftermath stillness) while keeping prompts non-explicit.
- **Required injection marker for every entry** so Step 3 (`injectimg`) places each image accurately even if line numbers change:
  - `anchor`: a **short, unique, verbatim snippet** copied directly from the chapter Markdown (8–16 words from the exact paragraph or heading where the image belongs).
  - `placement`: `"after"` (places image right after the matched paragraph/heading block) or `"before"` (places image right before the matched block).
  - `line_hint`: approximate line number (e.g., `8`) used only as fallback if `anchor` is edited later.

### 3. Prompt Crafting Rules
Every `prompt` must follow these rules:
- **Length:** 40–75 words, comma-separated descriptive phrases.
- **Single camera composition:** one moment, angle, and location (never blend two rooms or inside/outside car views).
- **No character names:** describe people visually using the cast sheet.
- **Only visible details:** no scents, sounds, music, dialogue, or internal monologue.
- **No exact readable text or nested screens:** avoid clock digits, ledger numbers, band-shirt logos, or multi-photo phone galleries.
- **Framing consistency:** don't mention footwear/lower-body clothing in waist-up or close-up shots.
- **Avoid age-distortion words:** never use `"frail"`, `"gaunt"`, `"haggard"`, or `"skeletal"` for young/middle-aged characters (models drastically over-age them). Use explicit age + ordinary build (e.g., `"ordinary thin tired 39-year-old man"`).
- **Disambiguate 2-person scenes:** state hair color/build for *every* person in frame so traits don't bleed between characters (e.g., `"dark-haired stylist"` beside `"blonde client"`).
- **Use literal phrasing for tricky props/poses:** write `"elevated theater balcony seating box"` instead of `"opera box"`, and `"four extended fingers with thumb folded tightly against palm"` when finger count matters.
- **Style consistency:** strip trailing punctuation and append `STYLE_PROFILE` once at the end.

### 4. Output Manifest Schema (`OUTPUT_MANIFEST`)
Write a single valid JSON file matching this exact schema (directly consumed by `prompts2img` and `injectimg`):

```json
{
  "book_dir": "book",
  "images_dir": "book/images",
  "style_profile": "cinematic editorial photography, moody warm lighting, shallow depth of field, 35mm film grain, realistic textures",
  "negative_prompt": "blurry, low quality, deformed hands, extra fingers, distorted face, watermark, text, logo, oversaturated",
  "defaults": {
    "width": 768,
    "height": 480,
    "steps": 8,
    "cfg_scale": 1.0,
    "seed": -1
  },
  "characters": {
    "protagonist": "early 20s, lean build, tousled dark hair, tired expressive eyes"
  },
  "chapters": [
    {
      "chapter": 1,
      "title": "Chapter 1: Title",
      "source_file": "04-chapter-1-title.md",
      "images": [
        {
          "id": "ch01_01",
          "file": "ch01_01.png",
          "beat": "Short factual description used as alt text",
          "characters": ["protagonist"],
          "marker": {
            "placement": "after",
            "anchor": "# Chapter 1: Title",
            "line_hint": 8
          },
          "prompt": "single concrete visual description, <STYLE_PROFILE>"
        }
      ]
    }
  ]
}
```

### 5. Self-Audit Checklist Before Finishing
- Verify JSON parses cleanly.
- If `CHARACTERS_FILE` is set, reuse existing descriptions and save any newly introduced characters back to it so sequels stay visually consistent.
- Run `./injectimg <OUTPUT_MANIFEST> --check` to verify every `marker.anchor` matches its chapter file verbatim **before** spending GPU time.
- Verify zero leaked character names inside `prompt`.
- Verify zero `.,` punctuation artifacts before `STYLE_PROFILE`.
- Verify every chapter's image count fits its length and pacing.
- Do **not** modify any chapter `.md` files during Step 1.

---

## Starter Prompt

```text
Execute 01-md-to-prompts.md:
- BOOK_DIR: book
- IMAGES_DIR: book/images
- OUTPUT_MANIFEST: prompts.json
- IMAGES_PER_CHAPTER: 2

Complete inventory, character sheet, beat selection with verbatim injection markers,
and non-explicit narrative prompts. Run the self-audit checklist and report the summary.
```
