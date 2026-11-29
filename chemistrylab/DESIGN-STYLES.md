# Chemistry Labs — Design Style Library

Source: Instagram reel `DgLfFX8z6cp` ("AI design trends"), absorbed 29 Nov 2026.
The reel's point: say the real style name when you brief or prompt. Vague words get vague results.

| Say this | Not this | Best Chemistry Labs use |
|---|---|---|
| **Naïve design** | "hand drawn" | Club, Sleepovers, Calendar posters, community pages |
| **Hyperbloom** | "colorful gradients" | Event night posters, Catalyst, ticket pages, story cards |
| **Computer-vision / surveillance HUD** | "squares with writing" | Practicals, Build Club, demo-day recaps, "proof" photo grids |

Our base tokens stay the same: `--paper #fdf8f0`, `--desk #172a12`, `--c-home #3F732B`, Helvetica Now Display, `Schoolbell` hand font, `--ease cubic-bezier(.16,1,.3,1)`.

---

## 1. Naïve design

**Feel:** childlike, playful, deliberately rough drawings sitting on a strict Swiss grid. The contrast is the whole trick: chaos inside order.

- **Palette:** off-white `#F8F8F6`, cream `#F0EAD6`, primary red `#E63946`, ultramarine `#1D4ED8`, mustard `#EAB308`, forest `#15803D`, black `#000`
- **Type:** clean bold neo-grotesque headline (lowercase works, e.g. "dröm"), plus small mono or condensed captions in grid columns and margins
- **Layout:** editorial poster, asymmetric collage, lots of whitespace, scribbles overlapping the grid
- **Texture:** wax crayon, felt-tip marker, wobbly vector outlines, paper grain
- **Motion:** stroke draw-on (`stroke-dashoffset`), slight random wiggle (1–2°)
- **Fit:** strongest fit with us. We already have `paper` + `Schoolbell`.

```css
.naive { --bg:#F0EAD6; --ink:#000; --red:#E63946; --blue:#1D4ED8; --mustard:#EAB308; --green:#15803D;
  background:var(--bg) url(grain.png); color:var(--ink); }
.naive h1 { font:700 clamp(3rem,10vw,8rem)/.9 var(--face); letter-spacing:-.04em; text-transform:lowercase; }
.naive .caption { font:500 .75rem/1.3 ui-monospace,monospace; text-transform:uppercase; letter-spacing:.06em; }
.naive .doodle path { fill:none; stroke-width:3; stroke-linecap:round; stroke-dasharray:var(--len); stroke-dashoffset:var(--len);
  animation:draw 1.2s var(--ease) forwards; }
@keyframes draw { to { stroke-dashoffset:0; } }
```

**Prompt:** `naïve design poster, childlike crayon and felt-tip doodles, primary colours, strict Swiss grid typography, bold lowercase neo-grotesque headline, mono captions, cream paper grain`

---

## 2. Hyperbloom

**Feel:** saturated flower and organic shapes blurred into glowing light, with heavy grain on top. Big sharp type frames a soft blurry centre.

- **Palette:** sunset `#FF6B4A` / `#FF9E79`, indigo `#2E1065` / `#4338CA`, magenta `#EC4899` / `#F43F5E`, sky `#7DD3FC`, mint `#A7F3D0`
- **Type:** heavy, wide, all-caps sans for headlines; tight-tracked medium sans for details in stacked columns
- **Layout:** centred focal bloom, poster-card framing, info in the corners
- **Texture:** film grain, gaussian blur, radial bloom, halo glow, airbrush
- **Motion:** slow drift and "breathing" of the blobs (8–15s loops), grain shimmer

```css
.bloom { position:relative; isolation:isolate; background:#2E1065; color:#fff; overflow:hidden; }
.bloom::before { content:""; position:absolute; inset:-20%; z-index:-2; filter:blur(60px) saturate(1.4);
  background:
    radial-gradient(35% 40% at 50% 55%, #FF6B4A, transparent 70%),
    radial-gradient(30% 35% at 35% 40%, #EC4899, transparent 70%),
    radial-gradient(30% 30% at 65% 35%, #7DD3FC, transparent 70%),
    radial-gradient(25% 25% at 55% 75%, #A7F3D0, transparent 70%);
  animation:breathe 12s ease-in-out infinite alternate; }
.bloom::after { content:""; position:absolute; inset:0; z-index:-1; opacity:.35; mix-blend-mode:overlay;
  background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence baseFrequency='.9' numOctaves='3'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E"); }
.bloom h1 { font:900 clamp(2.5rem,8vw,6rem)/.95 var(--face); text-transform:uppercase; font-stretch:125%; letter-spacing:-.02em; }
@keyframes breathe { to { transform:scale(1.12) rotate(8deg); } }
```

**Prompt:** `hyperbloom poster, vivid blurred flowers glowing like light, radial bloom and halo, heavy film grain, sunset orange magenta indigo, heavy wide all-caps sans headline framing the blur`

---

## 3. Computer-vision / surveillance HUD

**Feel:** candid street or event photos read by a machine. Bounding boxes, confidence scores, CCTV timestamps, old-OS windows.

- **Palette:** electric blue `#0055FF`, signal red `#FF0033`, hazard yellow `#FFEE00`, black and white UI, desaturated photos
- **Type:** all-caps mono labels (`0.91 — person`); pixel or 8-bit font for one-off shouts
- **UI:** detection boxes with corner ticks, Win95 dialogs with progress bars and a "Done" button, ⚠ triangles, crosshairs, folder icons, `REC ● 13:01:18`
- **Layout:** layered mixed-media collage, HUD laid over photography
- **Texture:** halftone, scanlines, compression artefacts, hard flash
- **Motion:** boxes snap in with a fast spring (stepped), counters tick, scanline sweep
- **Fit:** made for event recaps: "detect" members in Build Club photos (`0.97 — builder`, `0.88 — first demo`)

```css
.cv { --blue:#0055FF; --red:#FF0033; --hazard:#FFEE00; font-family:ui-monospace,"OCR A Std",monospace; }
.cv img { filter:grayscale(.6) contrast(1.15); }
.cv .box { position:absolute; border:1.5px solid var(--blue); }
.cv .box::before { content:attr(data-label); position:absolute; top:-1.4em; left:-1.5px; padding:0 .35em;
  background:var(--blue); color:#fff; font-size:.7rem; text-transform:uppercase; white-space:nowrap; }
.cv .box.alert { border-color:var(--red); } .cv .box.alert::before { background:var(--red); }
.cv .scan { position:absolute; inset:0; pointer-events:none;
  background:repeating-linear-gradient(0deg, rgba(0,0,0,.18) 0 1px, transparent 1px 3px); }
.cv .win95 { background:#c0c0c0; border:2px outset #fff; font:12px "MS Sans Serif",Tahoma,sans-serif; }
.cv .win95 .title { background:linear-gradient(90deg,#000080,#1084d0); color:#fff; padding:2px 4px; }
```
```html
<div class="box" style="left:12%;top:20%;width:30%;height:55%" data-label="0.97 — builder"></div>
```

**Prompt:** `computer vision editorial collage, object detection bounding boxes with confidence labels, CCTV timestamp, retro Windows 95 dialog, halftone and scanlines, electric blue signal red hazard yellow, mono all-caps labels`

---

## Reel's own overlay style (for our Reels)

- Small white bold grotesque kicker on top ("AI design trends")
- Huge ultra-condensed heavy word in neon yellow `#FFE600` with a thin black outline, centred
- White captions, active word highlighted in `#FFE600`
- Images pop in with spring overshoot; captions slide up
- Ours: swap the yellow for `--c-club #F5EE23`. It's already nearly the same.

## Rules

1. One style per surface. Don't mix Hyperbloom and HUD on one page.
2. Base tokens (paper, desk, Helvetica Now) carry the brand. The style is the costume.
3. Respect `prefers-reduced-motion`: stop the bloom breathing, doodle drawing and box snapping.
