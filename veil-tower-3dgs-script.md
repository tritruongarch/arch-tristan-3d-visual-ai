# Veil Tower — Production & 3DGS Script

## Concept
A blue-glass tower wrapped in a flowing white veil over diagonal mint ribbons, rising above a wet city street at dusk. Tagline: **FROM COSMOS TO SKYLINE**.

## Deliverables
- Interactive 3DGS viewer: https://tritruongarch.github.io/veil-tower-3dgs/
- Long film (124.5s, 2160×3840): https://photos.app.goo.gl/FcHbbUA4zMXLzG426
- Hero still: `images/glass-veil-tower.jpg`

## DNA Lock (never change)
- Translucent white fabric-like veil wrapping the tower in sweeping diagonal folds
- Blue-green glass curtain wall glowing warm from inside
- Mint/teal diagonal ribbon bands beneath the veil
- Wet street with mirror reflections, pedestrians and cars at the base
- Overcast blue-grey dusk sky, warm interior light contrast

## Long Film Structure (124.5s, vertical 9:16, 30fps)
1. **Cosmic Opening (0–12s)** — nebula vortex resolves into the tower silhouette.
2. **Form Genesis (12–31.5s)** — DNA merge: blue glass + mint ribbons + white veil grow over the massing.
3. **Construction Process (31.5–88.5s)** — SketchUp-style build sequence, structure to facade to veil.
4. **Skyline Tour (88.5–124.5s)** — orbit/pan/zoom honoring crown, veil folds, podium and wet-street reflection; hero lock on the final frame.

Narration and on-screen titles in English only. Audio normalized to −14 LUFS.

## 3DGS Pipeline
1. Generate locked multi-view plates from the approved hero frame (16 locked views).
2. Train splatfacto (Nerfstudio) on Colab GPU, 20k iterations.
3. Audit gates: silhouette IoU, edge retention, void/alpha-hole probes, hero camera lock.
4. Compress to SOG (payload budget 25 MB), publish viewer on GitHub Pages.
5. Record a slow cinematic tour from the viewer for the long film.

## Verification Gates
- Frame-0 / hero lock PSNR measured with PIL against the approved plate
- Exact duration and frame count (30fps)
- Contact-sheet eye check at act boundaries
- Audio −14 ± 0.5 LUFS, true peak ≤ −1 dBTP
- Honest limits disclosed: simulated parallax where a flat plate is used; gates recorded PASS / CONDITIONAL as measured

## Negative Prompt
No geometry drift, no veil removal, no color shift of the mint ribbons, no extra towers, no readable faces, no text or logos in frame.
