# Chemistry Labs — Design Style Library

Named design styles we can pull from for posters, pages, reels and merch.
Rule zero: **brief and prompt with the style's real name**. "Hand drawn" gets you clip-art; "naïve design" gets you the look.

Sources: Instagram reel `DgLfFX8z6cp` (styles 1–3, broken down in detail) + 2026 trend roundups from Adobe, Vistaprint, Creative Bloq, DesignRush, Bubble, Webflow and Liquid Web (styles 4–22). Compiled 29 Nov 2026.

Our base tokens stay the same: `--paper #fdf8f0`, `--desk #172a12`, `--c-home #3F732B`, Helvetica Now Display, `Schoolbell` hand font, `--ease cubic-bezier(.16,1,.3,1)`.
The 2026 theme across sources: **a reaction against polished AI output**, back towards texture, imperfection and personality. That suits a community lab.

## Index

Fit: ★★★ use often · ★★ for specific moments · ★ one-off or special

| # | Style | Not this | Fit | Best Chemistry Labs use |
|---|---|---|---|---|
| 1 | **Naïve design** | "hand drawn" | ★★★ | Club, Sleepovers, Calendar posters |
| 2 | **Hyperbloom** | "colorful gradients" | ★★ | Event-night posters, Catalyst, tickets |
| 3 | **Computer-vision HUD** | "squares with writing" | ★★★ | Build Club / Practicals recaps, photo grids |
| 4 | **Blueprint** | "technical / grid lines" | ★★★ | Practicals, Build Club, how-it-works pages |
| 5 | **Scrapbook / designed-by-a-human** | "collage" | ★★★ | Room gallery, recaps, "way of life" pages |
| 6 | **Risograph / tactile craft** | "printed look" | ★★★ | Merch, printed posters, zines |
| 7 | **Elemental folk (Indian)** | "ethnic pattern" | ★★★ | Festivals, Haldi, Diwali, home-grown events |
| 8 | **Neo-brutalism** | "bold boxes" | ★★ | Tools, forms, sign-up pages |
| 9 | **Cute-alism** | "cartoony" | ★★ | Sleepovers, game night |
| 10 | **Kidcore** | "colourful kids' stuff" | ★★ | Club for younger members, workshops |
| 11 | **Type-collage / distorted cut** | "cut-out letters" | ★★ | Announcements, hype posters |
| 12 | **Punk-grunge zine** | "messy" | ★★ | Catalyst, gigs, open mics |
| 13 | **Grainy blur** | "soft gradient" | ★★★ | Website backgrounds, story cards |
| 14 | **Swiss / International Typographic** | "clean" | ★★★ | Base system, schedules, info pages |
| 15 | **Bento grid** | "tiles" | ★★★ | Home page, offering overviews |
| 16 | **Resonant stark / maximal minimalism** | "minimal" | ★★ | Big announcements, one-line launches |
| 17 | **Liquid / experimental type** | "wavy text" | ★★ | Hero headlines, reel intros |
| 18 | **Frutiger Aero** | "glossy / bubbly" | ★ | Nostalgia nights |
| 19 | **Dial-up / Y2K web** | "retro internet" | ★ | Game night, theme parties |
| 20 | **Retrofuturism** | "space / chrome" | ★★ | Hero art (we have `astronaut.jpg`), hackathons |
| 21 | **Acid graphics / liquid chrome** | "metallic" | ★ | Rave or party nights |
| 22 | **Future medieval** | "gothic" | ★ | Halloween, one-off drops |

---

## 1. Naïve design ★★★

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

## 2. Hyperbloom ★★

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

## 3. Computer-vision / surveillance HUD ★★★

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

## 4. Blueprint ★★★

**Feel:** engineering drawing. White line art on cyan or navy, dimension lines, callouts, handwritten notes. It's literally "lab".
- **Palette:** blueprint `#1E3A8A` / `#2563EB`, line white `#F0F6FF`, grid `rgba(255,255,255,.15)`, red-pen `#FF3B30` for notes
- **Type:** mono labels (`FIG. 03 / BUILD CLUB`), condensed sans headline, `Schoolbell` for margin notes
- **Texture:** fine grid, dashed construction lines, arrows, circled numbers
```css
.blueprint { background:#1E3A8A; color:#F0F6FF;
  background-image:linear-gradient(rgba(255,255,255,.15) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.15) 1px,transparent 1px),
    linear-gradient(rgba(255,255,255,.06) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.06) 1px,transparent 1px);
  background-size:80px 80px,80px 80px,16px 16px,16px 16px; }
.blueprint .callout { border:1px dashed currentColor; font:500 .75rem ui-monospace,monospace; text-transform:uppercase; }
```
**Prompt:** `blueprint style technical drawing, white line art on cobalt blue grid paper, dimension lines and callouts, mono labels, red handwritten annotations`

## 5. Scrapbook / designed-by-a-human ★★★

**Feel:** real photos taped down, polaroids, torn edges, handwriting, stickers. Proof that humans were in the room.
- **Palette:** our paper `#fdf8f0`, kraft `#C8A97E`, tape `rgba(255,240,180,.7)`, marker black, one accent
- **Type:** `Schoolbell` captions, Helvetica Now headline, typewriter dates
- **Layout:** photos rotated ±2–6°, overlapping, tape on corners, doodled arrows
```css
.polaroid { background:#fff; padding:10px 10px 36px; box-shadow:0 6px 18px rgba(0,0,0,.18); rotate:var(--r,-3deg); }
.polaroid::before { content:""; position:absolute; top:-12px; left:50%; width:90px; height:26px; translate:-50% 0; rotate:2deg;
  background:rgba(255,240,180,.7); }
```
**Prompt:** `scrapbook collage of candid event photos, polaroids with washi tape, torn paper edges, handwritten captions, doodled arrows, warm paper background`

## 6. Risograph / tactile craft ★★★

**Feel:** printed, not rendered. Two or three spot colours, slight misregistration, grain, overprint where colours overlap.
- **Palette:** fluoro pink `#FF48B0`, riso blue `#0078BF`, yellow `#FFE800`, green `#00A95C`, on paper
- **Type:** chunky grotesque or slab, printed slightly offset
- **Texture:** halftone dots, ink grain, overprint via `mix-blend-mode:multiply`
```css
.riso h1 { color:#0078BF; text-shadow:3px 2px 0 rgba(255,72,176,.85); mix-blend-mode:multiply; }
.riso img { filter:grayscale(1) contrast(1.3); mix-blend-mode:multiply; }
```
**Prompt:** `risograph print, two-colour fluoro pink and blue, slight misregistration, halftone grain, overprint, uncoated paper`

## 7. Elemental folk (Indian) ★★★

**Feel:** traditional marks in a modern layout. For us: Warli figures, Madhubani borders, Gond dot-fill, block-print motifs, set on a clean grid with Helvetica.
- **Palette:** indigo `#1F2A6B`, madder red `#B3261E`, turmeric `#E8A317`, leaf `#3F732B` (our home green), off-white
- **Type:** clean sans headline, folk motif as frame or divider, never a fake "ethnic" font
- **Rule:** use real motifs, credit artists when we commission them
**Prompt:** `modern poster with Warli folk figures dancing in a circle, clean Swiss grid, Helvetica headline, indigo turmeric and madder red, block print texture`

## 8. Neo-brutalism ★★

**Feel:** flat bright fills, thick black borders, hard offset shadows, buttons that look pressable.
```css
.nb-card { background:#F5EE23; border:3px solid #000; border-radius:12px; box-shadow:6px 6px 0 #000; }
.nb-btn:active { translate:4px 4px; box-shadow:2px 2px 0 #000; }
```
**Prompt:** `neo-brutalist UI, flat saturated colour blocks, thick black outlines, hard offset drop shadows, bold grotesque type`

## 9. Cute-alism ★★

**Feel:** brutalist structure with candy-coloured cartoon characters, googly eyes, blobs, stickers. Chaotic and charming.
- **Palette:** bubblegum `#FF8FCF`, lilac `#A78BFA` (our Sleepovers colour), mint `#8DF0C8`, butter `#FFE58A`, black outlines

**Prompt:** `cute-alism poster, brutalist grid with candy-coloured cartoon blob characters, thick black outlines, stickers, playful chaos`

## 10. Kidcore ★★

**Feel:** primary colours, crayon, stickers, smiley faces, alphabet blocks, rainbow. Louder and more nostalgic than naïve design.
**Prompt:** `kidcore design, primary rainbow colours, crayon scribbles, smiley stickers, alphabet blocks, 90s kids' TV energy`

## 11. Type-collage / distorted cut ★★

**Feel:** letters cut from different sources, ransom-note mix, torn strips, stretched and sliced type.
**Prompt:** `type collage poster, ransom-note letters cut from magazines, torn paper strips, sliced and stretched headline, high contrast`

## 12. Punk-grunge zine ★★

**Feel:** photocopy, xerox noise, staples, hand-lettered marker, black and white with one loud spot colour.
```css
.zine img { filter:grayscale(1) contrast(1.8) brightness(1.1); }
```
**Prompt:** `punk zine flyer, xerox photocopy texture, black and white with one neon red accent, hand-lettered marker headline, staples and tape`

## 13. Grainy blur ★★★

**Feel:** calm version of Hyperbloom. 2–3 soft colour fields, heavy blur, fine grain. Great as a background behind sharp type.
- **For us:** home green `#3F732B` + `#79BD59` + paper. Reuse the `.bloom` recipe with these colours, `blur(80px)`, grain opacity `.25`.

**Prompt:** `soft grainy blurred gradient background, green and cream, fine film grain, minimal, calm`

## 14. Swiss / International Typographic ★★★

**Feel:** strict grid, flush-left, huge sans, numbers as design, almost no ornament. Our default system already. Treat this as the base layer under the other styles.
- **Type:** Helvetica Now, tight tracking on display (`-.04em`), big size contrast (10:1)

**Prompt:** `Swiss international typographic style poster, strict grid, flush-left Helvetica, oversized numerals, red black and white`

## 15. Bento grid ★★★

**Feel:** mixed-size rounded tiles, each one an idea (photo, stat, quote, CTA).
```css
.bento { display:grid; gap:12px; grid-template-columns:repeat(4,1fr); grid-auto-rows:180px; }
.bento > * { border-radius:var(--r-md); overflow:hidden; background:rgba(253,248,240,.06); }
.bento .wide { grid-column:span 2; } .bento .tall { grid-row:span 2; }
@media (max-width:640px){ .bento { grid-template-columns:1fr 1fr; } }
```

## 16. Resonant stark / maximal minimalism ★★

**Feel:** one giant element and a lot of empty space. Minimal, but with feeling. Pantone 2026 is "Cloud Dancer", a soft white, which suits this.
**Prompt:** `stark minimal poster, single oversized word, vast soft white space, one small detail line, emotional and quiet`

## 17. Liquid / experimental type ★★

**Feel:** type that stretches, melts, morphs. Use variable-font axes or SVG filters.
```css
.liquid { filter:url(#goo); } /* feTurbulence + feDisplacementMap; animate baseFrequency subtly */
```
**Prompt:** `liquid experimental typography, melting stretched letters, chrome or flat black, dynamic motion`

## 18. Frutiger Aero ★

**Feel:** 2006 optimism. Glossy glass, bubbles, water, blue sky, green grass, aurora swooshes.
```css
.aero { background:linear-gradient(180deg,rgba(255,255,255,.7),rgba(255,255,255,.15) 50%,rgba(255,255,255,.35));
  border:1px solid rgba(255,255,255,.8); border-radius:20px; backdrop-filter:blur(12px); box-shadow:inset 0 1px 0 #fff,0 8px 24px rgba(0,80,160,.25); }
```
**Prompt:** `Frutiger Aero aesthetic, glossy glass bubbles, clear water, blue sky and green grass, aurora swooshes, mid-2000s optimism`

## 19. Dial-up / Y2K web ★

**Feel:** late-90s web chaos for Gen Z. Gothic or pixel fonts, marquee, under-construction GIFs, candy gradients, visitor counters.
**Prompt:** `Y2K dial-up web page, gothic and pixel fonts, candy gradients, under construction GIFs, visitor counter, chaotic layout`

## 20. Retrofuturism ★★

**Feel:** past visions of the future. Chrome, neon, space-age curves, astronauts, pixel art.
**Prompt:** `retrofuturist poster, 1970s space-age illustration, astronaut, chrome lettering, neon accents, airbrushed gradients`

## 21. Acid graphics / liquid chrome ★

**Feel:** rave flyer. Liquid metal type, wireframe 3D, tribal shapes, acid green and black.
**Prompt:** `acid graphics rave poster, liquid chrome 3D type, wireframe grid, acid green on black, tribal vector shapes`

## 22. Future medieval ★

**Feel:** blackletter, illuminated-manuscript borders, heraldry, mixed with chrome or digital gloss.
**Prompt:** `future medieval design, blackletter headline, illuminated manuscript border, heraldic emblem, chrome and gold, modern grid`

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
4. Pair any style with a Chemistry Labs offering's accent (`--c-club`, `--c-catalyst`, `--c-sleepovers`, `--c-calendar`) so it still reads as us.

## Sources (styles 4–22)
- https://www.creativebloq.com/design/graphic-design/texture-warmth-and-tactile-rebellion-the-big-graphic-design-trends-for-2026
- https://www.vistaprint.com/hub/graphic-design-trends
- https://www.adobe.com/express/learn/blog/graphic-design-trends-2026
- https://www.designrush.com/trends/state-of-design
- https://bubble.io/blog/web-design-trends/
- https://webflow.com/blog/web-design-trends-2026
- https://www.liquidweb.com/blog/website-aesthetics/
- https://digitalsynopsis.com/design/graphic-design-trends-2026/
