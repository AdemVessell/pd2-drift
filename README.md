# PD-2 · Drift Strip Engraver

**Still-image peripheral drift** (Fraser–Wilcox family). Look *beside* the plate — strips crawl, Ouchi floats, radial expands. No video. No AI art — pure algorithmic graphics.

**Live demo →** [ademvessell.github.io/pd2-drift](https://ademvessell.github.io/pd2-drift/)

## Patterns

| Family | Effect |
|--------|--------|
| **Drift strips** | Asymmetric luminance steps (the strong one) |
| **Ouchi float** | Orthogonal disk that slides on the field |
| **Radial expand** | Same steps in polar form — expands / contracts |

All patterns work **full-field** or as **image silhouette fill**.

## Image → silhouette

1. Drop a photo (full original aspect — no forced square crop)  
2. Auto subject mask (border + largest blob)  
3. **Paint brush** — size, hardness, paint in / erase out  
4. **Zoom/pan** mask editor (pinch, ⌘+scroll, two-finger pan, Space+drag)  
5. Floating windows — drag anywhere over the UI, resize ↘  

## Local

```bash
open index.html
# or
open -a Safari index.html
```

Single self-contained HTML. No build, no deps (optional Google Fonts).

## Provenance

Original Arkhē build. Inspired by Fraser–Wilcox / Kitaoka-style peripheral drift — **inspired-by, not a fork.** Algorithmic illusion engine, not generative AI.

## License

MIT
