# Brand Logo Overlay

Every finished or rebuilt video can carry the channel logo, burned into the frame during the final narration mix.

## Settings (`.env`)

```
BRAND_LOGO_PATH=C:\path\to\ganesh-panda-icon.png
BRAND_LOGO_POSITION=top-right
BRAND_LOGO_HEIGHT=72
BRAND_LOGO_MARGIN=24
BRAND_LOGO_OPACITY=0.85
```

| Setting | Default | Allowed |
|---|---|---|
| `BRAND_LOGO_PATH` | off | Path to a PNG or JPG. A transparent PNG looks best. |
| `BRAND_LOGO_POSITION` | `top-right` | `top-right`, `top-left`, `bottom-right`, `bottom-left` |
| `BRAND_LOGO_HEIGHT` | `72` | 16–400 pixels |
| `BRAND_LOGO_MARGIN` | `24` | 0–200 pixels from the edges |
| `BRAND_LOGO_OPACITY` | `0.85` | 0.05–1 |

Invalid values fall back to the defaults. If `BRAND_LOGO_PATH` is unset or the file is missing, videos render without a logo exactly as before.

**Restart the agent** after changing these settings.

## What it applies to

- New videos from the generation pipeline
- Videos rebuilt in Scene Repair Studio

Videos rendered before the logo was configured keep no logo until they are rebuilt.

## How it works

`utils/brand-overlay.js` reads the settings and builds an FFmpeg filter. `addAudioToVideo` in `utils/ai-video-generator.js` overlays the scaled logo while muxing the narration. With a logo the video stream is re-encoded (libx264); without one it is copied unchanged.

## Also use YouTube's watermark

YouTube Studio → **Customization → Branding → Video watermark** adds the logo to every video on the channel, including ones filmed on camera, and acts as a subscribe button.
