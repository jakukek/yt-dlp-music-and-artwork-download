# yt-dlp config  
This is WIP, more features and options will follow.  
  
What it does?
- Extracts cookies from Firefox (feel free to edit to your browser)
- Utilizes sleep to avoid getting flagged
- Downloads the video in the highest available quality  
- Converts to mp3 320k 44.1khz using ffmpeg  
- Extracts metadata and artwork embeding it into the mp3 file
  
```
# yt-dlp config — 320k MP3 | square artwork | organized folders
# Single tracks  → current directory
# Playlists/channels → subfolder named after playlist/channel

# --- Output ---
# Default: single track in current directory
--output "%(artist,uploader)s - %(track,title)s.%(ext)s" 
# Playlist/channel: video goes into a named subfolder
--output "pl_video:%(playlist_title,uploader)s/%(artist,uploader)s - %(track,title)s.%(ext)s"

# --- Audio quality ---
--format bestaudio/best
--extract-audio
--audio-format mp3
--audio-quality 320k
--postprocessor-args "ExtractAudio+ffmpeg:-ar 44100"

# --- Metadata & artwork ---
--embed-metadata
--convert-thumbnails jpg
# Square crop: YouTube thumbnails are 16:9 so height is the short side.
# crop=ih:ih:(iw-ih)/2:0  →  square, center-cropped, no min() needed.
--ppa "ThumbnailsConvertor+ffmpeg:-vf crop=ih:ih:(iw-ih)/2:0"
--embed-thumbnail

# --- Cookies ---
--cookies-from-browser firefox

# --- Reliability ---
--ignore-errors
--no-overwrites
--continue
--retries 10
--fragment-retries 10
--file-access-retries 10
--sleep-requests 1
--sleep-interval 2
--max-sleep-interval 5
```
