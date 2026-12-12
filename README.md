# MindTrove Quiz — V4 · Folded Colour

Complete visual asset kit. Extract the ZIP first. The primary identity is the faceted M with a navy / gold wordmark, and the white tile is used for app and social icons. Covers share a spacious teal-blue centre and restrained paper folds in all four corners.

## Ready-to-upload files

| Platform | File |
|---|---|
| Apple app icon | `02_app_icons/ios_app_store_1024.png` |
| Google Play store icon | `02_app_icons/google_play_512.png` |
| YouTube profile | `03_social/youtube_profile_800.png` |
| YouTube banner | `03_social/youtube_banner_2560x1440.png` |
| YouTube watermark | `03_social/youtube_watermark_150.png` |
| Facebook profile | `03_social/facebook_profile_1024.png` |
| Facebook cover, compact upload | `03_social/facebook_cover_851x315_upload.jpg` |
| Facebook cover, high resolution | `03_social/facebook_cover_1702x630.png` |
| Facebook cover, taller alternative | `03_social/facebook_cover_1640x720.png` |
| Instagram profile | `03_social/instagram_profile_1080.png` |
| Web favicon | `06_web/favicon.ico` or `favicon.svg` |

YouTube's title/tagline/tile fit within the centre 1544 × 422 safe region. Crop guides are review files, never upload assets. Facebook device crops vary; use the provided approximation to inspect and use the platform crop preview before publishing. No Instagram profile cover exists. The icon PNGs are full square images so each platform applies its own mask; Android adaptive foreground and background are included separately. App icon artwork is not an installed Xcode/Android resource catalog.

## Contents

- **01_logos:** transparent SVG / PNG, horizontal, tile lockup, wordmark, stacked, monochrome, symbol, light and dark variants. `for_dark` means the white-and-gold version for use on a dark surface. `for_light` means the navy-and-gold version for use on a light surface.
- **02_app_icons:** primary, light and dark app icons, store icons, adaptive layers.
- **03_social:** final platform-specific images, not mockups.
- **04_backgrounds:** clean paper-folded backgrounds without the wordmark, square app mosaic, plain navy-teal gradient.
- **05_motion:** seven actual animated SVGs. `PLAY_ANIMATIONS.html` provides replay controls. The 16:9 sting includes real vector outline stroke drawing, eight individually staggered moving facets, tile zoom and settle, divider and wordmark reveal. Separate path-only, facet-placement and zoom-only assets are included. The combined logo animation is transparent. The 16:9 sting uses the matching textured background. Preview GIF and MP4 are 768 × 432, not 1080p video masters; the SVG itself is 1920 × 1080. Motion lasts about 2.5 seconds plus a still hold. GIF loops; SVGs play once on load. SVG CSS animation requires browser support; Safari/Chromium/Firefox behaviour and third-party editor support may differ. Reduced-motion users get the completed identity. PNG assets stay static.
- **06_web:** favicon SVG, ICO and PNG sizes.
- **07_preview:** actual export contact sheet, crop guides, motion storyboard sampled from real SVG playback.
- **08_editable:** SVG compositions containing an editable outlined vector mark and wordmark over a linked raster folded-paper background. Keep the folder structure intact. Editable Sora text templates are also supplied.
- **brand_colours.json:** HEX palette.
- **asset_manifest.json:** file sizes, hashes and image dimensions.

## Important typography note

Sora is the intended brand typeface (Bold 700; Medium 500). Exact Sora font files were not available during this export. The finished PNG/SVG logos use outlined lettering reconstructed from the previously shown Sora-style reference artwork, not a verified render of the actual Sora font. This preserves the visual reference without a font dependency. For typography requiring exact Sora, install it from https://fonts.google.com/specimen/Sora and open the live Sora SVG templates in 08_editable. No font binaries are included. Cover background texture is raster, not a fully editable vector illustration. Logo geometry and lettering in the standard static SVG logo masters are vector paths. The logo is a design proposal and has not been checked for trademark clearance.

## Validation

SVG files parsed as XML. The combined sting was rendered at timed animation checkpoints in Chromium and converted into GIF / MP4. Image dimensions and PNG/JPEG readability were checked. The preview is made from actual exported files. Actual platform upload was not performed.

## Platform references

- YouTube: https://support.google.com/youtube/answer/10456525
- Meta: https://www.facebook.com/help/125379114252045
- Google Play: https://support.google.com/googleplay/android-developer/answer/9866151
- Apple: https://developer.apple.com/design/human-interface-guidelines/app-icons
