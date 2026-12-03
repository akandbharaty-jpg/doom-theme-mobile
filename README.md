# PROJECT DOOMSDAY — Latveria Command System
*Latveria above all.*

A Doctor Doom–styled customisation pack for the Xiaomi Redmi Note 12: companion app (Kotlin + Jetpack Compose), 17 adaptive icons, 5 working widgets and 3 wallpapers. Obsidian, emerald and gold. No root, no paid dependencies.

## ⚠ Honest status
- **This project has NOT been compiled or run.** It was written in an environment with no Android SDK, Gradle or network, so there is no tested APK. The resource files were checked for well-formed XML and for missing references; the Kotlin code was reviewed by hand only.
- Expect that the first build may need small fixes. Send me the build log and I'll fix it.
- The only things actually rendered and visually checked are the icon PNGs and wallpapers.

## Getting the APK (free)
**Option A: GitHub Actions (no PC toolchain needed)**
1. Create a free GitHub repo and upload the contents of this folder (keep `.github/workflows/build.yml`).
2. Open the **Actions** tab → *Build APK* → run it (it also runs on every push).
3. When it turns green, open the run → **Artifacts** → download `ProjectDoomsday-apk` → unzip → `app-debug.apk`.

**Option B: Android Studio** (Koala or newer): open this folder, let it sync (use Gradle 8.7 and JDK 17), then *Build → Build APK(s)*.

## Installing on the Redmi Note 12
1. Copy `app-debug.apk` to the phone and open it. Allow "install unknown apps" for your file manager or browser when asked.
2. If MIUI/HyperOS blocks it: Settings → Additional settings → Privacy → *Special permissions* → install unknown apps. A Play Protect warning is normal for sideloaded debug builds.
3. Open **PROJECT DOOMSDAY** and follow the COMMAND tab.

## Compatibility
- Redmi Note 12 ships with Android 13 (MIUI 14); some regions have HyperOS (Android 14). The app targets minSdk 26 / targetSdk 34. The COMMAND tab shows your device, Android version and detected launcher.
- **Stock Xiaomi/POCO launcher does not support third-party icon packs.** That is a launcher limitation, not something an app can switch on.
  - **What this project does instead:** the ICONS tab pins home-screen *shortcuts* that carry the Doom icon and open the real app.
  - **Limits:** originals are not replaced (move them into a folder or onto another page); app-drawer, Recents and notification icons stay stock; MIUI may require *Settings → Apps → Manage apps → PROJECT DOOMSDAY → Other permissions → Home screen shortcuts* (wording varies by version); badges and notification dots don't show on shortcuts.
  - **Full icon theming:** install a launcher with icon-pack support (e.g. Nova, free). The vector icons and the 512px PNGs in `icon_pack_export/` can be used for that; an `appfilter.xml` is not included.
- Widgets work on the stock launcher: long-press home → Widgets → PROJECT DOOMSDAY, or use the Add buttons in the WIDGETS tab (MIUI may not support the one-tap pin; the picker always works).

## Widgets
| Widget | Size | How it works |
|---|---|---|
| Doom Clock | 4×2 | System `TextClock`; the launcher draws the time, no wake-ups |
| Doom Date | 2×2 | `TextClock` formats; midnight rollover is automatic |
| Latveria Weather | 2×2 | Open-Meteo, city set in the app, refresh ≤ every 30 min |
| Power Core | 4×1 | Reads battery on update, plus plug/unplug and low/OK events |
| Command Centre | 4×2 | Time, date, power and weather combined |

MIUI battery managers can freeze background updates: set PROJECT DOOMSDAY to **No restrictions** (Settings → Apps → Battery saver) and allow Autostart if the battery or weather widget looks stale.

## Permissions
`INTERNET` (weather only), `SET_WALLPAPER` (wallpaper tab), `INSTALL_SHORTCUT` (legacy permission some MIUI versions check before allowing pinned shortcuts). No location, storage, contacts or notification access.

## Known limitations
- "Doom typography" is approximated with spaced, uppercase system serif. No proprietary or downloaded fonts are bundled.
- Icons are original simple glyphs, not brand logos. Chrome, Games and Discord are generic stand-ins.
- Games resolves to Xiaomi Game Center or Play Games if installed; unresolvable icons show as "not installed" and are skipped.
- Weather is Celsius only; the accent is the same for all widgets.
- The Avengers/Doom artwork wallpaper is the image you supplied; it is not mine to relicense.

## Layout
- `app/src/main/java/.../` — `MainActivity`, `ui/` (Compose), `widgets/`, `IconCatalog.kt`, `Weather.kt`, `Prefs.kt`
- `app/src/main/res/drawable/ic_fg_*, ic_doom_*` — vector and adaptive icons
- `icon_pack_export/` — SVG and 512px transparent PNG for every icon
- `tools/` — Python scripts that regenerate the icons (`gen_assets.py`, then `render_png.py`)
