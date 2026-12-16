# Inventory: offline copy of dta-gamedev.squarespace.com

Captured 2026-12-16. Status is one of: captured, missing, needs Dong.

## Pages (6)

| Page | Text | Desktop shot | Phone shot | Status |
|---|---|---|---|---|
| Home `/` | content/home.md | ✓ | ✓ | captured. "Get in Touch." should use d.ta12112001@gmail.com (replaces placeholder) |
| Lunar Sword `/lunar-sword` | content/lunar-sword.md | ✓ | ✓ | captured |
| Somniphobia `/somniphobia` | content/somniphobia.md | ✓ | ✓ | captured |
| PCG Shooter `/pcg` | content/pcg.md | ✓ | ✓ | captured |
| GOAP `/goap` | content/goap.md | ✓ | ✓ | captured |
| Gunship `/gunship` | content/gunship.md | ✓ | ✓ | dropped: unlinked, not on the new site. Files kept as archive. |
| Header and footer | content/_site-shared.md | in every shot | in every shot | captured. Phone and home address dropped at Dong's request. |

All 12 screenshots still show the old footer with the phone and address. They were taken before Dong removed them, and the images are left unedited. Don't publish the screenshots.

Screenshots are in reference/screenshots/. Style notes are in reference/style.md.

## Images (14), at original size

| File | Used on | Status |
|---|---|---|
| assets/images/home/vr-mech-game-header-capsule.png | home banner bg | captured |
| assets/images/home/pcg-thumbnail.png | home banner bg | captured |
| assets/images/home/goap-thumbnail.png | home banner bg | captured |
| assets/images/home/lunar-sword-thumbnail.png | home banner bg | captured |
| assets/images/home/somniphobia-thumbnail.png | home banner bg | captured |
| assets/images/home/dong-ta-portrait.jpg | home intro | captured |
| assets/images/lunar-sword/engine-screenshot.png | Engine | captured |
| assets/images/lunar-sword/entity-deserialized.gif | Entity Deserialized | captured (14.6 MB, consider shrinking for the web) |
| assets/images/lunar-sword/telemetry-system-screenshot.png | Telemetry System | captured |
| assets/images/somniphobia/playthrough-video-thumbnail.png | Playthrough thumbnail | captured |
| assets/images/pcg/gallery-1.png … gallery-4.png | gallery | captured (4 files) |
| Logo | none on site | n/a (title is text) |
| Favicon | Squarespace default | n/a (not Dong's) |

## Files

| File | Status |
|---|---|
| assets/files/PiercesonNikfard_HaoranWang_DongTa_VariationOfGOAP.docx | captured. It was hosted on Squarespace and is linked from the GOAP page. |

## Videos

| Video | Where | Status |
|---|---|---|
| YouTube rKNuIqVXT74, "Unreal Engine C++ - Action List System" | home | captured (link only, stays on YouTube) |
| YouTube 0J_I7oNGbl4, Somniphobia playthrough | somniphobia | captured (link only) |
| YouTube nSb92YjHEgE, "Gunship Prototype" | gunship | dropped with the page |
| Lunar Sword trailer, 1:09, Squarespace-hosted | lunar-sword | needs Dong: YouTube links to come. Backup in assets/videos/lunar-sword-trailer-video.ts and -audio.ts. |
| Somniphobia trailer, 1:30, Squarespace-hosted | somniphobia | needs Dong: YouTube links to come. Backup in assets/videos/somniphobia-trailer-video.ts and -audio.ts. |
| Two empty video blocks | home (PCG and Somniphobia banners) | n/a. No video was ever set. |

The .ts files play in VLC. To merge one into a single mp4, use free ffmpeg: `ffmpeg -i X-video.ts -i X-audio.ts -c copy X.mp4`. They total about 70 MB, so keep them out of the GitHub Pages repo if you can.

## Outside links

| Link | Page |
|---|---|
| https://github.com/dta12112001/ProgrammingPortfolio | home |
| https://www.linkedin.com/in/dong-ta-00a99b276 | header |
| https://store.steampowered.com/app/3606150/Somniphobia/ | somniphobia |
| https://dta12112001.github.io/PCG/ | pcg |
| https://dta12112001.github.io/GOAP/ | goap |
| Dropbox LunarSword_setup.exe | lunar-sword |
| Dropbox PCG.zip | gunship (dropped) |
| mailto:d.ta12112001@gmail.com (replaces the email@example.com placeholder) | home "Get in Touch." |
| mailto:d.ta12112001@gmail.com | footer |
| Phone and home address | footer, dropped (removed at Dong's request) |

## Not copyable / not present

- Forms: none on the site, so there are no form settings or submissions to save.
- Members-only areas, blog or shop: none (/cart is the empty system cart).
- SEO: no site description or social share image was set.
- Section dividers (slanted edges on home) are a Squarespace effect. Recreate them with CSS clip-path.
