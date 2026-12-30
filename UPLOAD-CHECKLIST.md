# Narrow Path Visuals: Photo & Video Upload Checklist (HYROX 2027 site update)

Everything below is optional to go live (pages hide empty slots automatically), but each slot you fill makes the pages stronger for Google.

## How the slots work
- **Photos:** drop JPGs into the folder shown, with the EXACT file name. They appear automatically. No code needed.
- **Videos:** upload to YouTube (set to **Public**), copy the video ID, and paste it into **one file: `video-config.js`**. That file feeds every page.
- **Photo specs:** JPG, sRGB, landscape 3:2, long edge 1600 px, under 300 KB each. (Export from Lightroom at 1600 px / quality 75-80, or run through squoosh.app.)
- **Video specs:** YouTube. Horizontal (16:9) for `main`, vertical (9:16) Shorts/Reels for `reel1-3`.

## 1. Photos
**Nashville: DONE (10 photos in).** Nothing more needed.

**Anaheim: DONE (9 photos in).**

**Boston: DONE (6 photos in).** Best are vertical (portrait) shots, since that's how the gallery displays. About 9-10 per event; one of each station if you have it (SkiErg, Sled Push, Sled Pull, Burpee Broad Jumps, Rowing, Farmers Carry, Sandbag Lunges, Wall Balls) plus a finish-line or happy-athlete shot. Claude renames and resizes them.

## 2. Videos
DONE. Singles/Doubles Shorts for Nashville and Anaheim, one Short for Boston, DC and NYC are all in. Nothing to upload.

## 3. One-off image
| File | Goes in | Size | Used on |
|---|---|---|---|
| `not-banned-instagram-post.jpg` | `images/` | screenshot of your Instagram post, about 800 x 1000 (4:5) | the "We're Not Banned" box on all 5 upcoming event pages and the 2027 schedule page. Hidden until uploaded. |

## 4. Housekeeping on files already in your repo (page speed)
- Your six homepage hero photos (`1D7A4225.jpg`, `1D7A4624.jpg`, `1D7A6809.JPG`, `268A1002.jpg`, `268A9288.jpg`, `268A9540.jpg`) are probably full-size camera files. I could not see their sizes from here. **Resize each to 1600 px wide and compress to about 250 KB.** This is the single biggest speed win on the site.
- `about.html` uses `andy-action.jpg` and `andy-headshot.jpg`; keep those in the repo root as they are.
- Upload the whole package (the zip) to the repo root, keeping the `images/` folder.
