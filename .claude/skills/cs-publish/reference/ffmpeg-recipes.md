# ffmpeg recipes

Mechanical media reshaping — no permission needed. Requires `ffmpeg` + `ffprobe` (`sudo apt-get install -y ffmpeg`). Write outputs to `./media/`.

## Probe first (dimensions, duration)

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0 input.mp4
ffprobe -v error -show_entries format=duration -of csv=p=0 input.mp4
```

## Cut a clip by timecode (Stage 3 output → clip files)

Re-encode for **frame-accurate** cuts (transcript-snapped in/out points):

```bash
ffmpeg -ss 00:01:12.400 -to 00:01:48.900 -i input.mp4 \
  -c:v libx264 -c:a aac -movflags +faststart -y clip-01.mp4
```

## 16:9 → 9:16 center-crop (Reels / TikTok / Shorts)

```bash
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920,setsar=1" -c:a copy -y out-9x16.mp4
```

## Image set → 9:16 slideshow video (4s per slide)

Files must be zero-padded and ordered (`slide_01.jpg`, `slide_02.jpg`, …):

```bash
ffmpeg -framerate 1/4 -i "slide_%02d.jpg" \
  -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1" \
  -pix_fmt yuv420p -r 30 -y carousel-video.mp4
```

## Extract a thumbnail frame

```bash
ffmpeg -i video.mp4 -ss 00:00:03 -vframes 1 -q:v 2 -y thumbnail.jpg
```

## Notes

- `-c:a copy` keeps audio untouched when only reframing video (faster, lossless audio).
- `-movflags +faststart` puts the moov atom up front so uploads stream/preview cleanly.
- Prefer JPEG for thumbnails (`-q:v 2` ≈ high quality).
- For square (1:1) or portrait (4:5) targets, swap the crop expression: `crop=ih:ih` (1:1) or `crop=ih*4/5:ih` (4:5).
