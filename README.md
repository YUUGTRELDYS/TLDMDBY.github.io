# TLDMDBY.github.io

Official site and mod folder for **TLDMDBY** - a mod loader for the Godot version of The Long Drive.

Site address: https://tldmdby.pages.dev

- `index.html` - bilingual (English default, RU toggle) tabbed site in TLDMDBY's dark/orange style.
- `assets/` - icons, screenshots, fonts.
- `update.json` - Ed25519-signed update feed used by the installer and launcher auto-update.
- `mods/` - official mod archives, signed `index.json`, and `icons/` shared by the site cards and the TLDMDBY program: https://github.com/YUUGTRELDYS/TLDMDBY.github.io/tree/main/mods
- `community/` - community catalog published by the Panel (kept in sync separately, never wiped by site sync).
- `CNAME` - custom domain for GitHub Pages.

Download the Windows installer (`TLDMDBY-Setup.exe`) and encrypted release artifacts from the GitHub Releases page:
https://github.com/YUUGTRELDYS/TLDMDBY.github.io/releases/latest

The installer verifies the signed `update.json`, downloads and decrypts the `TLDENV01` encrypted build, and installs TLDMDBY. Official mods are installed through the program. The game's native Developer tools can be toggled in the launcher settings.
