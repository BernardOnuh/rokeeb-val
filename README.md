# 🌙 Rokeeb x Khadijah Valentine

## Setup

```bash
npm install
npm run dev
```

## 🎵 Adding Music

Place these MP3 files in the `public/` folder:

1. **`ask-song.mp3`** — Ed Sheeran "Thinking Out Loud" (plays on ask/confirm pages)
2. **`accepted-song.mp3`** — Aurora "Runaway" / "Take Me Home" (plays on yaay page)

You can download from YouTube using:
```bash
# Install yt-dlp if needed: brew install yt-dlp
yt-dlp -x --audio-format mp3 -o "public/ask-song.mp3" "https://www.youtube.com/watch?v=lp-EO5I60KA"
yt-dlp -x --audio-format mp3 -o "public/accepted-song.mp3" "https://www.youtube.com/watch?v=d_HlPboLRL8"
```
