# Step 3: Inject Images Into Chapters (`03-inject-images.md`)

Dedicated task specification for safely inserting rendered image links into chapter Markdown files using [injectimg](injectimg) and the verbatim `marker` anchors stored in `prompts.json`.

> **Safety gate:** This is the **only** step that modifies your chapter `.md` files. Always complete the preview/review checklist and get explicit approval before running without `--dry-run`.

---

## Configuration Variables

```yaml
MANIFEST: "prompts.json"              # Produced by Step 1 (01-md-to-prompts.md)
REL_PREFIX: "images"                  # Link prefix written inside chapter Markdown
```

---

## Task Instructions for the AI

### 1. Pre-Flight Review
1. Confirm all intended images exist in `IMAGES_DIR` and look right in `<IMAGES_DIR>/gallery.html`.
2. Validate every marker anchor against its chapter file:
   ```bash
   ./injectimg prompts.json --check
   ```
   **Stop and warn** if any marker fails (`[FAIL]`) before proceeding.
3. Run a dry-run preview to see every planned insertion and line number:
   ```bash
   ./injectimg prompts.json --dry-run
   ```
4. Present a brief summary (total links to insert, skipped, missing images, missing markers) and **wait for explicit user approval** before mutating any `.md` files.

### 2. Inject Links
Once approved:
```bash
./injectimg prompts.json --rel-prefix images
```

### 3. Post-Injection Check
- Verify zero missing markers and zero broken `images/*.png` links.
- Remind the user that rollback is always available using the same manifest:
  ```bash
  ./injectimg prompts.json --remove --dry-run
  ./injectimg prompts.json --remove
  ```

---

## Starter Prompt

```text
Execute 03-inject-images.md:
- MANIFEST: prompts.json

Run --check and --dry-run first, summarize the planned edits,
and wait for my confirmation before modifying any chapter markdown files.
```
