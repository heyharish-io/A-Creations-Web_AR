# A Creation AR Card

WebAR experience for the A Creation (Branding Company) visiting card. Point a phone camera at the **back** of the card.
The gold "A" emblem, a header and six service panels appear over the card; tap a panel for details.
Call, WhatsApp, Instagram, Email and Location buttons sit at the bottom of the screen.

## Files

- `index.html`: the whole experience (A-Frame 1.5.0 and MindAR 1.2.5, loaded from a CDN). Brand, contacts and service text are in the `BRAND` and `SERVICES` blocks near the top of the script.
- `targets.mind`: compiled image target, one image: the card back (index 0). Compiled from `a-creation-card-back.jpg` resized to 1000 px wide, with MindAR 1.2.5's compiler.
- `a-creation-card-back.jpg`: the card back artwork (the tracking image).
- `a-creation-logo.glb`: the 3D gold "A" logo (about 480 KB, ~34k triangles). Optimised from Harish's Golden_A.glb (4.9 MB, 201k triangles) with gltf-transform 4.5.1: one mesh, simplified (error 0.0003), quantized (KHR_mesh_quantization, no decoder needed). Turns slowly; speed = `BRAND.logoSpin`.
- `a-creation-emblem.png`: flat gold "A" cut from the card front; shown only until the 3D logo loads, or if it fails.
- `vercel.json`: response headers (camera permission policy, caching).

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

- Tested only in headless Chrome with a simulated camera showing the card-back image (portrait 390x844 and landscape 844x390): card found in about 2.3 s, panels, details and contact buttons shown, no script errors.
- NOT yet tested on a real phone (Android or iPhone) or with the printed card.
- Service descriptions in the details panels are draft text: confirm with the client.
