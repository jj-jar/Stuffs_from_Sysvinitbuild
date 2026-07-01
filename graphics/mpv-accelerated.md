# ─── SECTION 3: ACCELERATED VIDEO & STREAMING PROTOCOLS ───
- **Media Playback Engine:** MPV Player linked to native 32-bit NVIDIA GBM DRM acceleration (`nvidia-drm_gbm.so`)
- **Streaming Script Engine Core:** `/home/jelly/.local/bin/yt`
- **Video Extraction Handler:** Standalone Linux Binary `/usr/local/bin/yt-dlp`

### 📺 Standalone "yt" Quote-Stripping Script Implementation:
```bash
#!/bin/bash
export PATH="/home/jelly/.local/bin:/usr/local/bin:/usr/bin:/bin:\$PATH"
clean_url=\$(echo "\$1" | sed "s/'//g; s/\"//g; s/\\\\//g" | tr -d '[:space:]')
mpv --ytdl-path=/usr/local/bin/yt-dlp --vo=gpu --hwdec=auto "\$clean_url"
```

### 🛠 Piped Stream Format Error Resolution:
- **Bug:** `Failed to recognize file format` caused by `cache-file` properties active inside `mpv.conf` breaking un-seekable standard input data pipes (`mpv -`).
- **Permanent Fix:** Re-architected streaming profile to drop standard input pipes completely and pass the sanitized URL string argument directly to `mpv` via the `--ytdl-path` parameter array hook.
