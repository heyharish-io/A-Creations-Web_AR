# A Creation AR Card

WebAR experience for the A Creation (Branding Company) visiting card. Point a phone camera at the **back** of the card.
The gold "A" emblem, a header and six service panels appear over the card; tap a panel for details.
Call, WhatsApp, Instagram, Email and Location buttons sit at the bottom of the screen.

## Files

- `index.html`: the whole experience (A-Frame 1.5.0 and MindAR 1.2.5, loaded from a CDN). Brand, contacts and service text are in the `BRAND` and `SERVICES` blocks near the top of the script.
- `targets.mind`: compiled image target, one image: the card back (index 0). Compiled from `a-creation-card-back.jpg` resized to 1000 px wide, with MindAR 1.2.5's compiler.
- `a-creation-card-back.jpg`: the card back artwork (the tracking image).
- `targets-alt.mind`: optional A/B target, only loaded with `?target=alt`. Same card back, shadows lifted (gamma 0.6, greyscale) before compiling: 33 tracking points vs 25-30. In simulator tests it locked faster at steep angles and under glare, but it is not yet proven on the printed card. If it wins on real phones, rename it to `targets.mind`.
- `a-creation-logo.glb`: the 3D gold "A" logo (about 480 KB, ~34k triangles). Optimised from Harish's Golden_A.glb (4.9 MB, 201k triangles) with gltf-transform 4.5.1: one mesh, simplified (error 0.0003), quantized (KHR_mesh_quantization, no decoder needed). Turns slowly; speed = `BRAND.logoSpin`.
- `a-creation-emblem.png`: flat gold "A" cut from the card front; shown only until the 3D logo loads, or if it fails.
- `vercel.json`: response headers (camera permission policy, caching).

## Tracking settings

Defaults in `index.html` (`CFG`), each can be overridden in the URL for on-device tuning:

| Setting | Default | URL | Why |
|---|---|---|---|
| Camera stream | 1280x720 | `res=720` / `res=1080` / `res=auto` | Phones give 640x480 when no size is asked; at 640x480 the card was never found when it filled 20% of the frame, at 720p it was found in about 0.7 s. |
| warmupTolerance | 3 | `warm=` | Frames of agreement before the card counts as found: lower = appears sooner. |
| missTolerance | 20 | `miss=` | Frames the card may be missed before it counts as lost: holds the hologram through short misses (glare, shake). |
| filterMinCF / filterBeta | 0.0005 / 100 | `cf=` / `beta=` | One-euro filter: steadiness vs lag. |

Add `debug=1` to see render/track fps and jitter on screen.

## Recompile the target (only if the card artwork changes)

Open https://hiukim.github.io/mind-ar-js-doc/tools/compile , upload the new card-back image, download `targets.mind`, and replace the file here.
Update `BRAND.cardAspect` in `index.html` if the card shape changes (height / width).

## Run locally

The page needs a camera, so serve it over HTTPS or from `localhost`. From this folder:

```
npx serve .
```

Open the printed `http://localhost:...` address.

## Deploy

Static site, no build step. On Vercel: framework preset "Other", empty build command, output directory = root.

## Test status

- Tracking settings (720p, warm 3, miss 20) measured in headless Edge with a synthetic camera (the card artwork drawn in perspective, with tilt, distance, glare, dim light + noise, hand shake). Against the old settings: card at 20% of frame width never found -> found in 0.7 s; dim + noisy 37% tracked -> 100%; 55 degree tilt found in 7.9 s -> 1.9 s. Simulator only: real phones, real print and real glare may differ.

- Tested only in headless Chrome with a simulated camera showing the card-back image (portrait 390x844 and landscape 844x390): card found in about 2.3 s, panels, details and contact buttons shown, no script errors.
- NOT yet tested on a real phone (Android or iPhone) or with the printed card.
- Service descriptions in the details panels are draft text: confirm with the client.
