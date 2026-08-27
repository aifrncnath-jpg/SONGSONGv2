# 01 — Style Bible & Technical Setup

## `[STYLE]` — paste into EVERY image prompt
```
[STYLE]
Polished Disney/Pixar-style 3D animated feature film frame, major-studio western CG
animation look, cinematic 3D character render, very large expressive eyes with glossy
detailed irises and bright catchlights, long defined eyelashes, smooth flawless skin with
warm subsurface scattering AND glossy specular highlights, warm key light + cool
complementary fill + rim light, ray-traced global illumination, vibrant saturated color,
gentle cinematic depth of field, high detail, 9:16 vertical composition.
```

> ⚠️ If Nano Banana Pro filters "Disney/Pixar," swap the FIRST line only for:
> `Polished 3D animated feature film frame, major-studio western CG animation look`
> Keep everything else identical.

## `[NEG]` — universal negative prompt
```
anime, chibi, 2D cartoon, plastic toy surface, dull flat matte skin, dead eyes,
extra fingers, deformed hands, mutated limbs, text artifacts, watermark, logo,
low detail, uncanny stiff face
```
> Do NOT add "glossy skin" or "blurry background" to negatives — they're load-bearing for this look.

---

## ⚙️ Nano Banana Pro (keyframes)
- Generate at **9:16**.
- Attach the **locked character reference image** + paste the `[character]` block for consistency.
- Two-person shots: attach both refs.

## ⚙️ Kling 3.0 (animation)
- **Image-to-video** off the approved keyframes (never text-to-video — breaks consistency).
- 5s = punchy cuts, 10s = held emotional beats.
- Motion prompts = camera + subtle performance, not scene rebuilds.
- **Motivated camera every shot:** slow push-ins, tracking, parallax, rack focus. Vary per scene, never repeat the same move back-to-back.

---

## 🎨 Sensitive-content handling (locked creative rules)
- **Intimate beats (Scenes 8, 15, 16):** tasteful + implied — faces, silhouettes, embraces, warm light, covered by sheets/lingerie. No explicit nudity. Passes generators AND Meta/TikTok.
- **Anatomical b-roll (Scenes 6, 11, 13):** stylized **Pixar science-viz** — glowing microbes, good vs bad bacteria characters, pH meters, moisture droplets, cellular micro-worlds. Never literal graphic anatomy.
