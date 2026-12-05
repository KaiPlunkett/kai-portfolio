# Kai Plunkett — GitHub Pages portfolio starter

A responsive, multi-section portfolio built in plain **HTML, CSS and JavaScript**, with a dedicated case study. No frameworks, subscriptions or build steps required.

## Publish it on GitHub Pages

1. In the **KaiPlunkett** account, create a **public** repo named **`kaiplunkett.github.io`** (GitHub treats the username as case-insensitive).
2. Upload **the contents of this folder**, not the containing `kai-portfolio-starter` folder, to the root of the repository. Commit to `main`.
3. Go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**. Select `main` and `/(root)`, then save.
4. Wait for the deployment to finish and visit **`https://kaiplunkett.github.io/`**. This URL is a target URL, not a live site verified during creation.
5. Check every button, audio player and link on desktop and mobile.

## Publish the game as a separate project site

The existing `twine-campus-life-the-case-of-the-missing-locket` repository already contains `index.html` and `resources/`.

1. In **that** repository, navigate to **Settings → Pages** and select `main` / `/(root)` as the publishing source.
2. Once deployed, verify the game URL is `https://kaiplunkett.github.io/twine-campus-life-the-case-of-the-missing-locket/`.
3. Test it on another device and browser. **Make sure its image and audio references are relative to the game location**, e.g. `resources/image.webp`, rather than local machine paths or root-relative `/resources/image.webp`. Check names and capitalisation match exactly.
4. The original README contains tutor evaluation and mentions broken external image paths. Replace that README's lead with a concise *project overview*, setup instructions, screenshots, Kai's individual contribution, tools and credits; the academic evaluation can be archived under documentation if he wants to retain it.
5. Remove the "Setup reminder" paragraph on `projects/campus-life.html` when the demo is verified.

## Where are the artefacts?

- **Game**: project site hosted from the game repository; linked from the portfolio case study.
- **Music**: four embedded MP3 previews pointing to existing files in `custom-created-music-tracks` (using the `raw.githubusercontent.com` URL), including the level success and level failure cues.
- **Sound effects**: four M4A previews pointing to existing files in `sound-effects-library` (using the raw file URL).
- **Header branding**: the site header now uses Kai's GitHub avatar (`https://github.com/KaiPlunkett.png`) as the top-left brand icon.
- **Personal statement**: the About section now opens a Safari-compatible modal styled like the rest of the website. It fetches the **latest** `README.md` from `KaiPlunkett/personal-statement` on `main` whenever opened (rather than embedding a copy), formats headings, paragraphs, lists and basic emphasis safely, and links to the source if the fetch fails. The trigger is a real button, not an external link; with JavaScript disabled, a separate fallback GitHub link appears.
- **CV**: no direct link on the website; the Contact section asks visitors to email Kai to request a copy.

The audio links are real paths based on the repository filenames, **but runtime playback has not been verified**. For reliable media playback, copy selected files to `assets/audio/`, change each `<source src="...">` to the local path, then test Safari, Firefox and Chrome. Converting preview files to optimised MP3 may be helpful for compatibility. Keep the source repositories as the authoritative complete libraries and link to them from each media section. Do not upload huge uncompressed masters to the portfolio.

## Improve the site before showing it to universities or employers

- Replace the styled mock game art on the homepage and case study with **actual gameplay captures**. Use 16:9 WEBP thumbnails (where suitable) and descriptive alt text.
- Add a **30–60 second gameplay video** and a **short game-audio showreel** once produced. YouTube/Vimeo embeds reduce hosting bandwidth.
- Rewrite the case study's placeholder reflection **in Kai's own words**. Make it clear what he personally made, especially if it was a group project. The README was used as an information source, not treated as independent evidence of all claims.
- The CV link has been removed from the homepage, but the existing public CV repository may still be discoverable directly through GitHub. If the CV is intended to be shared only on request, review its repository visibility. Add a suitable contact email to the website before publishing; no email address has been assumed or added. Never publicly expose a home address or personal phone number.
- Verify copyright permissions for music, samples, game screenshots and external assets; credit teammates and sources appropriately.
- If targeting **Audio Programmer** roles, add a future project showing a small audio system in Unity/Unreal with FMOD or Wwise, an annotated code snippet and a short video. Don't claim those skills until demonstrated.
- Edit `index.html`, `projects/campus-life.html`, and `assets/css/styles.css` to personalise copy, layout and colour.
- Add appropriate accessible focus styles, subtitles/captions on video, and user-controlled audio (this starter has no auto-play).

## Files

```text
index.html                 Main landing page
projects/campus-life.html  Twine game case study
assets/css/styles.css      Responsive visual theme
assets/js/main.js          Filter controls + copyright year + GitHub README modal
.nojekyll                  Prevent unintended Jekyll processing
```

## Sources

- GitHub profile: https://github.com/KaiPlunkett
- GitHub Pages guide: https://docs.github.com/en/pages/quickstart
- GitHub Pages project/user sites: https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages

## Live personal statement pop-up

- Clicking **Read personal statement** in **About Me** opens the matching dark-themed dialog and fetches `https://raw.githubusercontent.com/KaiPlunkett/personal-statement/main/README.md` in the browser.
- Changes committed to that README on `main` become visible the next time the pop-up opens; the portfolio itself does not need a new deployment.
- The README must remain publicly accessible. If the repository, branch, or filename changes, update `statementSource` in `assets/js/main.js` and the source links in `index.html`.
- The modal supports keyboard focus trapping, Escape and backdrop-click to close, and restoring focus to the opener. The overlay does not rely on native Safari `<dialog>.showModal()` support. Its contents are created with safe DOM text nodes, not raw HTML injection.
- GitHub may temporarily rate-limit or fail; the modal displays an error message with a link to the original README. A network connection is needed to load the content.
- For local preview, use a local web server rather than opening `file://` directly; test the remote README in Safari as well as Chrome.

## V5: Safari modal and hero artwork cleanup

- Replaced the external `Read personal statement` hyperlink with a `<button type="button">`. Safari can no longer navigate to the README when that control is clicked. The original GitHub link remains in the modal footer for manual use.
- Replaced the native `<dialog>` dependency with a matching fixed-position accessible overlay that works without browser-specific `showModal()` support. Background scrolling stops while open; the modal supports Escape, backdrop click, focus trapping and focus restoration.
- Fetches the current public `README.md` live from GitHub; if the raw source is inaccessible, it attempts the GitHub REST API. The text is rendered safely without injecting GitHub Markdown as HTML.
- Changed stylesheet and script URL references to `?v=5` on both pages, which helps Safari refresh its cached code after deployment.
- Removed `01 / 04`, `MAKE IT INTERACTIVE` and the arrow caption below the hero audio waveform, preserving the waveform artwork and the text at its top. The waveform is made with HTML/CSS, not a separate raster image.
- **To install:** Replace the contents of the Pages repository with everything from this ZIP's root (do not nest in a new directory), commit changes, and allow GitHub Pages to deploy. In Safari use **Option–Command–R** to reload without cache if an earlier version persists.

## V6: waveform caption / caching verification

The original minimalist homepage is unchanged, except for stronger protection against
older, cached versions of the waveform caption. `index.html` contains no caption
markup or text (`01 / 04`, `MAKE IT INTERACTIVE` or the bottom-right arrow).
`styles.css` additionally hides any old `.art-caption` element if a browser loads
a mismatched older HTML file. Assets now use `?v=6` to refresh Safari's cache.
The Safari-compatible Personal Statement modal has **not** been changed.

**Important:** Downloading or opening the new ZIP does not update files already
published to GitHub Pages. Extract and upload its **contents** into the root of
the portfolio GitHub Pages repository, replacing all files, and commit. If the
text is still visible, use Safari View Source (`Option` + `Command` + `U`) and
search for `MAKE IT INTERACTIVE` and `styles.css?v=6`. If the caption is in View
Source or `v=6` is missing, the browser is opening an old page or the wrong
published location. Check your GitHub Pages publishing branch and folder.
Try a private browsing window or a forced reload after redeploying.


## V7: preserve personal statement paragraphs on iPhone Safari

- `assets/js/main.js` renders **each non-empty prose line in Kai's public `personal-statement/README.md` as a separate HTML `<p>`**, instead of combining lines into large paragraphs. Kai's currently published statement uses one physical line per intended paragraph, with blank lines separating three sections. This preserves the author's 11 paragraphs, including in iPhone Safari.
- The modal visually separates source sections with a little extra space, and its scroll area is explicitly configured for touch scrolling (`min-height:0`, `-webkit-overflow-scrolling:touch`).
- Mobile paragraph font size is set to 16px for comfortable reading; the original dark theme and working Safari modal button are preserved.
- Both pages reference CSS and JavaScript with `?v=7` to reduce stale mobile-Safari caching.
- Content is still fetched **live from GitHub** whenever the dialog opens. If the README is later rewritten with manually wrapped lines, note that each non-empty line will be displayed as a separate paragraph; for the current README, this matches the authored paragraphs.
- To deploy: replace the entire contents of the GitHub Pages publishing directory and commit. On an iPhone, close old Safari tabs, reopen the page, and verify all 11 paragraphs are separate and the modal scrolls to the end.

## V8: GitHub contact button layout

- Keep the 'Find me on GitHub' label and its arrow together on a single horizontal line in desktop Safari.
- Scope the layout change to the contact section so the iPhone layout and other buttons remain unchanged.
- Version the stylesheet and script references to `v=8` to reduce stale-cache issues after deployment.

## V9: Curated sound effects gallery

Replaced the previous three-track SFX sample (which included Wind) with five portfolio samples. All audio is streamed from files already present in the public `KaiPlunkett/sound-effects-library` repository, and no source files are removed from that repository.

1. **Footsteps on wood** — `Footsteps On Wood V1.m4a` (Foley / movement)
2. **Heartbeat** — `Heartbeat V1.m4a` (tension / atmosphere)
3. **Voices cutting through static** — `Voices Cutting through Static.m4a` (processed / atmospheric audio)
4. **Gasp** — `Gasp V1.m4a` (vocal / character reaction)
5. **Box dropping** — `Box Dropping V1.m4a` (physical object Foley)

The selection was made from the real repo filename inventory for coverage of different game-sound use cases; the actual waveforms could not be auditioned or technically evaluated in this environment. Check playback and loudness on Mac Safari and iPhone Safari before publishing. CSS and JS are referenced with version `v=9` to reduce cache issues.

## V10: Four sound effects in the portfolio

Removed **Voices cutting through static** from the portfolio showcase (the original sound remains in the separate GitHub SFX repository). The four currently displayed samples, in order, are:

1. Footsteps on wood
2. Heartbeat
3. Gasp
4. Box dropping

Track numbers are consecutively `01`–`04`, and both pages reference stylesheet and JavaScript `?v=10` for cache refresh. All V9 improvements are retained. The five-sample selection above under V9 is historical context, not the current displayed selection.

## V11: exclusive audio playback

- Starting one audio preview automatically pauses any other currently playing `<audio>` preview on the page. This applies across **both Music and Sound Effects** panels, not just within a panel.
- Uses native HTML media `play` events in the capture phase, so the existing browser audio controls and seek behavior are unchanged, including in Safari on macOS and iPhone.
- Paused tracks keep their positions and can be resumed; no automatic restart or autoplay is introduced.
- Both HTML pages reference `?v=11` for CSS and JavaScript to avoid stale Safari caching. All V10 visuals, modal behavior, audio selection and responsive fixes are retained.

After deployment, test: play Song 1, then Song 2, then Footsteps, then Heartbeat. Only the latest track should keep playing. Repeat on Mac Safari and iPhone Safari.


## V15 — real gameplay screenshots and game-background gallery

- The featured homepage game card now displays real **desktop and mobile gameplay screenshots**, taken from the game repository's `resources/screenshots/` directory. Click either screenshot to view its full original image.
- The game case-study page now displays both real screenshots, rather than the old mock browser illustration.
- A new **Explore the game world** section features eight selected backgrounds from the game's `resources/backgrounds/` directory. The images load on demand from GitHub's public raw-content URLs, so the originals remain in the game repository and future reuploads at the same paths are reflected here.
- The gallery opens images in a dark pop-up matching the site, with next/previous, Escape to close, click outside, keyboard support, touch swipe, and a link to the original file.
- The old `Stylised preview — replace with a real gameplay capture` text and related case-study placeholder art have been removed.
- Local optimized previews are in `assets/images/`. Full desktop and mobile screenshots are packaged locally for reliable display, independent of the GitHub raw image host.
- `?v=15` on the CSS and JS references helps prevent browser caching of old styles and interaction handlers.

### Verified game repository locations

- Desktop screenshot: `resources/screenshots/case-of-the-missing-locket-desktop-example.jpg`
- Mobile screenshot: `resources/screenshots/case-of-the-missing-locket-mobile-example.jpg`
- Artwork folder: `resources/backgrounds/`

The selected gallery artwork depends on GitHub Raw being accessible to visitors. If you want to eliminate this external dependency, copy those eight WebP files into `assets/images/backgrounds/` and change the image URLs in `projects/campus-life.html` to local paths.


## V17 — Artwork and visual design gallery

The homepage includes a dedicated **Artwork** section, plus a featured Artwork project card and navigation entry. The gallery displays six assets from the public [kai-artwork repository](https://github.com/KaiPlunkett/kai-artwork) on its `main` branch:

- First Iteration.png
- Second Iteration.jpeg
- Shape Theory.png
- Clothing Design.png
- Trousers Design.png
- Miscellaneous Design.png

Visitors can filter the gallery by iterations, clothing concepts, and design studies. Clicking an image opens the existing accessible fullscreen image viewer, including arrow navigation, Escape to close, and swipe on touchscreens. The viewer uses the same styling as the *Campus Life* image gallery. Artwork opens its own image group and does not mix with game backgrounds.

**Hosting and performance:** Artwork image URLs point directly to the original public GitHub repository via `raw.githubusercontent.com`, so the package does not duplicate large originals. Images load lazily below the fold. This keeps the portfolio ZIP small, but first-time visitors still need to download each image they view. For better performance on mobile, consider generating optimized local WebP thumbnails in a later update. After uploading to GitHub Pages, verify the GitHub images load in desktop Safari and iPhone Safari.

## V18 case-study cleanup

Removed the public-facing setup reminder and README disclaimer from the Campus Life case-study page. No other website content or functionality was changed.

## V19: macOS files

The root `.gitignore` ignores `.DS_Store` files anywhere in this repository. If a `.DS_Store` was already committed, remove it from Git tracking with `git rm --cached .DS_Store` (adjust the path if it is in a subfolder), then commit the removal. The local file is not deleted by that command.

## V20: Accessible visited-link colours

- Previously visited hyperlinks now use a light, high-contrast colour instead of turning black against the dark site background.
- Accent links stay lime, and primary lime-background buttons retain their dark text for contrast.
- CSS and JavaScript references are versioned `v=20` so Safari refreshes its cached assets after publication.

## V21 — Screenshot button text contrast (Mac Safari)

The "View full image ↗" controls in the game case study are HTML `<button>` elements, not hyperlinks.
Unlike visited links, their text colour must be set explicitly to avoid inheriting black from Safari's native button styling.
V21 sets an ivory foreground (`#f1f0e9`) on the capture controls and gallery captions in all relevant states and bumps the CSS/JS query-string version in both HTML pages. No image, gallery, or playback behaviour has changed.

## V22

Removed the public-facing “Recommended additions” placeholder from the Campus Life case-study page. No other site content or styling was changed.


## V24: Twine editor screenshots under “Under the hood”

The Campus Life case-study page now has a **separate three-image gallery** beneath
**Under the hood** featuring the actual CSS, JavaScript and game-logic screenshots
merged into the game repository's `main` branch. The gallery uses the site's
existing lightbox (previous/next, keyboard, touch/swipe and close controls) and
keeps these screenshots separate from the gameplay and background-art galleries.

Images load lazily from these verified original repository files:
- `resources/screenshots/case-of-the-missing-locket-twine-css-example.png`
- `resources/screenshots/case-of-the-missing-locket-twine-jscript-example.png`
- `resources/screenshots/case-of-the-missing-locket-twine-logic-example.png`

These are remote GitHub-hosted images, not copies included in this ZIP. Loading
and viewing them requires an internet connection; their URLs are static to avoid
GitHub API limits or additional JavaScript downloads. This update keeps all
other portfolio sections unchanged.


## V25 — subtle Ken Burns background

- Both pages now use a full-viewport, non-interactive background with a very slow 54-second CSS zoom-and-pan animation.
- Background artwork is a cropped, slightly softened **real Campus Life screenshot** at `assets/images/ambient-campus-gate.webp` (no unrelated stock images). It excludes the screenshot's title/caption.
- The animation is translucent and darkened behind all text, projects, audio controls and image galleries, preserving the original minimalist charcoal design. Cards and controls do not move.
- Animation uses only `transform` (no scroll listeners or JavaScript) and remains static when `prefers-reduced-motion: reduce` is enabled.
- To adjust strength, edit `.ambient-scene { opacity: .29; }` in `assets/css/styles.css`; try `.18` for even more subtlety. To change speed, edit `54s` in its `animation` rule.
- Both pages use `styles.css?v=25` and `main.js?v=25` to reduce browser caching issues during redeployment.


## V26 — Artwork repository restructure and WebP migration

Updated the Artwork section for the current `KaiPlunkett/kai-artwork` repository's
nested WebP paths on `main`. The site now lists all **11 available WebP images**:

- `campus-life/barc/` — one Barc character design
- `campus-life/rafa/` — five Rafa character images and studies
- `forgotten-icons/malcolm/` — four Malcolm character and clothing designs
- `shape-theory/` — one shape theory study

Replaced obsolete root-level PNG/JPEG artwork links and updated the Artwork cover
image to the Rafa WebP headshot. Filters now correspond to the three project areas:
Campus Life, Forgotten Icons, and Shape Theory. The full-size viewer continues
to support keyboard arrows, swipe, and category-limited image navigation.
Gallery thumbnails use `object-fit: contain` so character artwork isn't cropped.

The previously mentioned Malcolm second full-body iteration isn't currently present
on `main`, so it is not linked. Artwork still loads remotely from GitHub, not from
a duplicate bundled in this website ZIP. Both pages use `?v=26` asset versions.
