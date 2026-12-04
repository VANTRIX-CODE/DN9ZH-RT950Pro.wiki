### 📍 Live Maidenhead Locator & Target Bearing HUD (Toggleable)

In addition to the lossless RGB565 fullscreen bootscreen, both setup scripts (`rt950_complete_setup_backup_flash.ps1` and `rt950_complete_setup_backup_flash.sh`) automatically patch `crates/ferrite-app/src/screens/home.rs` with a toggleable **Maidenhead Grid Locator & Bearing HUD**:

* **Toggle On / Off:** Press and hold **`0`** (~1 second) on the main home screen. A toast notification confirms **`Locator & Bearing: ON`** or **`OFF`**.
* **What it shows:** Displays your live 6-character Maidenhead grid square (e.g., `JO31aa`) and compass bearing (`N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW`) to the active channel's coordinates or your configured *Fixed position* — even while tuning in VFO mode.
* **Non-intrusive:** Disabled by default on boot; leaves `#` (keypad lock), `*` (quick menu), and PTT keys completely untouched.