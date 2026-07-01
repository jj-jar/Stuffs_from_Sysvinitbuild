# ─── SECTION 2: AUDIO INTERACTION ENGINE & PIPELINES ───
- **Audio Architecture Host:** Pure ALSA Kernel Interface (No Pulse/PipeWire)
- **Hardware Routing Addresses:**
  * Motherboard Analog Speakers: `CARD=Generic_1` / `plughw:Generic_1`
  * Headset Device Line: `Razer Kraken Ultimate` / `plughw:Ultimate`

### ⚠ Pure ALSA Single-Stream Exclusive Hardware Lock Rules:
- **Behavior:** The hardware device layout allows exactly ONE active audio application lock at a time.
- **Troubleshooting:** If a game or player launches completely silent, verify background process locks via `fuser -v /dev/snd/*` and use `pkill -9 mpv` to free the card channel.

### 🔊 Motherboard Hardware Mute/Auto-Mute Override:
- Run `alsamixer -c 1`, hit `F6` to swap from NVIDIA HDMI outputs to `HD-Audio Generic`.
- Navigate to the **Auto-Mute Mode** column and change its status toggle to **Disabled** to prevent the Realtek amplifier from automatically muting physical desktop speaker lines when USB accessories are active.
