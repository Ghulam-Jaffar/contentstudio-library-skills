# Intake — getting assets onto disk

Pure `curl` — no `gdown`/`rclone` required (they're optional upgrades). We always fetch to **local disk** because transcription and ffmpeg need the file locally, even when `media:upload --url` could import a public URL server-side.

Work in `./media/`. Detect type after download and rename to the right extension.

## Google Drive — folder

`https://drive.google.com/drive/folders/<FOLDER_ID>`

```bash
mkdir -p ./media
html=$(curl -sL "$FOLDER_URL")
# The folder page embeds a JSON file list. Pull 33-char file-ID candidates, drop the folder's own ID.
ids=$(printf '%s' "$html" | grep -oE '"[A-Za-z0-9_-]{33}"' | tr -d '"' | sort -u | grep -v "$FOLDER_ID")
i=0
for id in $ids; do
  i=$((i+1))
  curl -sL "https://drive.google.com/uc?export=download&id=$id" -o "./media/raw_$i"
done
```

## Google Drive — single file

`https://drive.google.com/file/d/<FILE_ID>/view` → download endpoint. Large files return an HTML "virus-scan" interstitial; grab the confirm token and retry.

```bash
FILE_ID=...  ; COOKIE=/tmp/gc_$$
url="https://drive.google.com/uc?export=download&id=$FILE_ID"
curl -sL --cookie "$COOKIE" --cookie-jar "$COOKIE" "$url" -o ./media/raw
if file --brief --mime-type ./media/raw | grep -q 'text/html'; then
  token=$(grep -oE 'confirm=[A-Za-z0-9_-]+' ./media/raw | head -1 | cut -d= -f2)
  [ -n "$token" ] && curl -sL --cookie "$COOKIE" --cookie-jar "$COOKIE" \
    "${url}&confirm=${token}" -o ./media/raw
fi
```

## Plain HTTPS URL / local path

```bash
curl -L -o "./media/$(basename "$URL")" "$URL"   # HTTPS
cp "$LOCAL_PATH" ./media/                          # local
```

## Identify type + preserve order

Files downloaded by ID have no extension. Detect and rename:

```bash
for f in ./media/raw*; do
  case "$(file --brief --mime-type "$f")" in
    video/mp4)   mv "$f" "$f.mp4" ;;
    video/quicktime) mv "$f" "$f.mov" ;;
    image/png)   mv "$f" "$f.png" ;;
    image/jpeg)  mv "$f" "$f.jpg" ;;
    audio/*)     mv "$f" "$f.mp3" ;;
  esac
done
```

For **numbered/ordered** files (slide1, slide2, clip ordering), sort by the numeric prefix so carousels and sequences stay in order.

## Private / gated sources

If a download comes back as `text/html` (a login wall) rather than media, the source is private. **Ask the user once** to either set sharing to "Anyone with the link" or drop the files locally, then continue. Don't retry silently.

## Optional robustness upgrade

For large or paginated folders, `pip install gdown` handles folders and confirm-tokens natively:

```bash
gdown --folder "$FOLDER_URL" -O ./media       # folder
gdown "https://drive.google.com/uc?id=$FILE_ID" -O ./media/asset   # single file
```

`python3` is present, so this is installable — but it's an extra dependency, so the curl path stays the default.
