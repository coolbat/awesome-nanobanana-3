# Contributing

Thanks for helping grow this curated list of public Nano Banana 3 use cases.

## What belongs here

We welcome **use cases** — image edits, layer / transparent-background workflows, product mockups, interactive 3D / WebGL demos, avatars, games, and short creative films — that were built with or prominently feature **Google Nano Banana 3**.

We generally **do not** list:

- Posts that only say Nano Banana / Nano Banana 2 / Nano Banana Pro / NB2 / NB Pro without naming **3**
- Pure product launch announcements with no original demo
- Prompt-leak dumps or unverifiable “made with AI” posts

## How to add an entry

Open a pull request that updates both:

1. `README.md` — add a bullet under the right section
2. `data/usecases.json` — append a matching object (keeps the list machine-readable)

### Required fields

| Field | Description |
| --- | --- |
| **title** | Short, descriptive name of the use case |
| **url** | Primary link (GitHub repo, article, or original X post) |
| **description** | One sentence: what it is and why it is interesting |
| **source** | One of: `github`, `x`, `web`, `official` |

### Optional fields

| Field | Description |
| --- | --- |
| **demo_url** | Live / playable URL when one exists |
| **stars** | GitHub star count at time of addition (integer, or omit) |
| **notes** | Extra context (X handle, companion blog, etc.) |
| **category** | One of: `official`, `editing`, `layers-transparency`, `product-brand`, `interactive-3d`, `avatars-games`, `creative`, `videos`, `showcase` |
| **author** | Creator handle (e.g. `@handle`). Required for `videos` entries sourced from X |
| **video_type** | For `videos` entries: `layer-demo`, `interactive-3d`, `avatar`, `product-mockup`, `parallax`, `creative`, `editing`, or `comparison` |

### `data/usecases.json` shape

```json
{
  "id": "kebab-case-slug",
  "title": "Demo Title",
  "url": "https://github.com/org/repo",
  "demo_url": "https://example.com/live",
  "source": "github",
  "category": "interactive-3d",
  "stars": 42,
  "notes": "Optional context",
  "added": "2026-12-09"
}
```

Use `null` for `demo_url` or `stars` when unknown.

### Video entries from X

The **Videos (from X)** section lists video works made with Nano Banana 3. Each entry must link the creator's original post (`https://x.com/<handle>/status/<id>`), whose text makes clear Nano Banana 3 was used and which carries a video (or links directly to the video work). Add `"category": "videos"`, `"author": "@handle"` and a `video_type`, credit the author in the README bullet, and list the same video only once (keep the original creator's post, not reposts or quotes).

```md
- [Title](https://x.com/handle/status/123) — @handle — One-sentence description.
```

### README bullet style

```md
- [Title](https://github.com/org/repo) — One-sentence description. [Live demo](https://example.com).
```

Keep descriptions in complete English sentences. A short Chinese subtitle on the project is fine elsewhere; list entries stay English-first.

## Evidence rules

- The linked source must **explicitly** name Nano Banana 3 (or an unambiguous spelling such as `NanoBanana3` / `Nanobanana 3` / `gemini-nano-banana-3`).
- Do not infer version 3 from “the new Nano Banana”, product screenshots alone, or neighboring models.
- Prefer the original creator's post over quote-tweets and commentary posts that reuse their media.

## PR checklist

- [ ] Link resolves and clearly relates to Nano Banana 3
- [ ] Entry is not a duplicate of an existing item
- [ ] `README.md` and `data/usecases.json` stay in sync
- [ ] Live demo URL included when publicly available
- [ ] Source (`github` / `x` / `web` / `official`) is accurate

## License

By contributing, you agree your additions are released under [CC0 1.0](LICENSE) (same as the rest of this list).
