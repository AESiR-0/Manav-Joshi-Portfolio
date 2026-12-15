# How to add or swap a video

There is no build step. You edit the page file directly and save. That is the whole process.

The four pages that have videos:

```
host/weddings.html
host/corporate.html
host/concerts.html
host/shows.html
```

(`host/private.html` has no video yet.)

Each page has **one hero video** at the top, and a **row of rectangular video cards**
below it. Tapping a card opens the story-style player.

Most clips are YouTube. A few are self-hosted `.mp4` files in `assets/video/`.

## Ignore the tools/ folder

`tools/process_videos.py` and `tools/gen_host_pages.py` still exist, but they are dead.
They were written in July and the pages have been hand-edited many times since.
**Running `gen_host_pages.py` would wipe your current pages.** Don't run either one.

## Swap the hero video

1. Open the page.
2. Search for `class="hv-`.
3. You'll find one line — a YouTube iframe inside either `hv-vert` (tall clip) or `hv-land` (wide clip).
4. Replace the video ID in the iframe URL with the new one.
5. If the new clip's shape changed, change `hv-vert` to `hv-land` (or the other way round).

The video ID is the bit after `/embed/` and before the `?`.
In `youtube.com/watch?v=tgPvrbvz-AU`, the ID is `tgPvrbvz-AU`.

## Swap a card's video

1. Search the page for `const HL=` — it's near the bottom.
2. It's one line, a list of clips, in the same left-to-right order as the cards.
3. Change the `yt` value to the new video ID, and the `label` to the new caption.
4. Add `"orient": "portrait"` if the clip is tall. Leave it out if it's wide.

One entry looks like this:

```
{"yt": "ltkBIOz7mfc", "label": "NRI Beach Wedding", "orient": "portrait"}
```

A self-hosted file looks like this instead:

```
{"src": "../assets/video/concerts-h3.mp4", "label": "Gotilo, 10k Voices"}
```

Then update the card itself — search for `class="hl"` and find the matching card.
Change the `aria-label`, the `hl-name` text, and the thumbnail `img src`.

## Get the card thumbnail

Every card shows a jpg from `assets/video/`.

For a YouTube clip, download the thumbnail from:

```
https://i.ytimg.com/vi/VIDEOID/maxresdefault.jpg
```

If that 404s, use `sddefault.jpg` instead.

Save it into `assets/video/` and point the card's `img src` at it.

## Add a new card

1. Add a new entry to the end of the `const HL=[...]` list.
2. Copy the last `class="hl"` card line and paste it below itself.
3. On the new copy, bump `data-hl` to the next number — the list starts at 0, so the fourth card is `data-hl="3"`.
4. Update its `aria-label`, `hl-name` and `img src`.

`data-hl` must match the position in the `HL` list, or the wrong clip opens.

## Adding a self-hosted mp4

Only do this if the clip isn't going on YouTube. Video files are large and bloat the repo.

1. Put the `.mp4` in `assets/video/`.
2. Use `{"src": "../assets/video/yourfile.mp4", "label": "..."}` in the `HL` list.
3. Still make a jpg thumbnail for the card.

## Going live

Save the file, then push to GitHub. The site updates itself from the repo.
