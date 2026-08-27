# Flora+ — 3D Pixar/Disney Style Animated Song Ad

**Format:** 9:16 vertical | **Runtime:** 5:30 (audio locked, in CapCut) | **Deliverable:** visuals only
**Image gen:** Nano Banana Pro | **Video:** Kling 3.0 (image-to-video)
**Style:** Polished Disney/Pixar 3D animated feature look

---

## 📁 Project Structure

| File | Purpose |
|------|---------|
| `README.md` | This file — overview + how we work |
| `00-character-bible.md` | Locked character descriptions + reference approval status |
| `01-style-bible.md` | Style token, negative prompts, technical setup |
| `02-timing-shot-map.md` | Timing estimates + shot count per scene |
| `03-production-tracker.md` | ✅ Live status of every scene (prompted / generated / approved) |
| `scenes/scene-XX.md` | Per-scene: copy + direction + keyframe prompts + Kling motion |

---

## 🔄 Workflow (per scene)

1. **Keyframe** — generate still(s) in Nano Banana Pro (9:16) using the locked character ref image + `[character]` block + `[STYLE]`.
2. **Approve** — check character consistency vs the reference. Mark status in `03-production-tracker.md`.
3. **Animate** — image-to-video in Kling 3.0 using the approved keyframe + the shot's motion prompt.
4. **Approve video** — confirm, then move to next scene.

## ✅ Approval Legend
- ⬜ Not started
- 📝 Prompts written
- 🎨 Image generated
- ✔️ Image approved (consistency OK)
- 🎬 Animated in Kling
- ⭐ Final approved

---

## 🚦 Current Status
- **Phase 1 — Foundation:** ✅ Done
- **Phase 2 — Character Lock:** ✅ DONE — Maya, Marcus, Simone all locked
- **Phase 3 — Scenes:** Scenes 2–6 prompts ready 📝 | now generating keyframes | Scenes 7–16 pending
- **Next action:** Generate Scene 2 keyframes in Nano Banana Pro (attach Maya refs), approve, then animate in Kling 3.0.
