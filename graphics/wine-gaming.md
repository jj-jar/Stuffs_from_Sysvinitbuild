# ─── SECTION 4: UNIFIED GAMING METRICS & SUBSCRIPTION HUB ───
- **Unified Games Vault Repository:** `/home/jelly/Games/`
- **Multilib Staging Engine Stack:** Kron4ek Staging-TKG 11.10 `/sources/wine-11.10-staging-tkg-x86/`

### 🎮 Skyrim (32-bit LE) Native LFS Setup Resolution:
- **Strategy:** Avoid copying installations from external distributions to stop configuration path cross-wiring. Run setup natively inside the LFS prefix environment to build clean, localized registry parameters.
- **Launcher Graphic Options Override:** Run `SkyrimLauncher.exe` to enforce native display ratios, uncheck "Windowed", and modify `SkyrimPrefs.ini` width/height dimensions.
- **Execution String Blueprint:**
  `WINE_RENDER_DRIVER=opengl WINEPREFIX=~/.wine_skyrim wine "/home/jelly/Games/Skyrim-Fresh/TESV.exe"`

### 📰 Unblockable Native Python Subscription Scraper Cockpit:
- **Location:** `/home/jelly/.local/bin/yt-feed`
- **Strategy:** Bypasses Google's web scraping captcha firewalls and broken legacy XML endpoints by running automated queries against direct search terms via `yt-dlp`, filtering for exactly item index 1.
- **Select Menu Hook:** Renders selections directly to an interactive terminal matrix index that forwards the target watch string cleanly to the `yt` standalone sanitizing execution engine.
