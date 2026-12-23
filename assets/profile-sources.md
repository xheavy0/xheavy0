# Profile sources

Project list and toolbox updated on 2026-12-23. The README remains one self-contained SVG. Source files are read for descriptions and branding; they are not executed.

## Design

The initial palette came from the dark tokens in [ThreadMap](https://github.com/xheavy0/Threadmap), `packages/viewer/src/styles.css`. The user subsequently requested livelier colors, so the current version uses deeper graphite, brighter coral and blue accents, and the colored Thread icon-system reference they supplied.

| Role | Color |
| --- | --- |
| App / sidebar | `#151715` / `#0d1211` |
| Card / sunken / raised | `#252b29` / `#191f1d` / `#303a35` |
| Strong / body / muted / faint text | `#faf9f5` / `#e8e6dc` / `#c2c0b6` / `#9c9a92` |
| Coral / cool highlight | `#ff9866` / `#78c9ed` |
| Spectrum glow | `#ff9866` / `#ffc489` / `#82dce5` / `#65afff` |
| Canvas dots | `#788b81` |

Fonts: Inter for body text, Source Serif 4 for headings, JetBrains Mono for annotations. The same self-hosted WOFF2 files used by ThreadMap are embedded in the SVG. Their OFL licenses are in `font-licenses/`. No external font requests are needed.

The technology toolbox opens the page. Security Tool Development follows with Aegis GRC, Trellis, Aegis Helpdesk and Aegis Website. The Thread ecosystem includes four featured apps and 18 additional projects. Two Stream Deck plugins follow, AI Usage and WoW Control. The background glow and card highlights respect reduced-motion preferences.

## Project inventory

The four featured apps are Threadforge, Threadnote, ThreadVoice and ThreadToolbox. The catalog continues with Threadforge Mobile, ThreadCalendar, Threadplan, ThreadMail, ThreadStorage, Threadshot, ThreadAura, Threadlendar Dock, Thread Releases, ThreadMap, ThreadAccount, ThreadBots, ThreadStorage Android, ThreadLens, ThreadPlay, ThreadGrab, ThreadCode and ThreadFolio.

The new cards use the projects' own artwork. ThreadPlay and ThreadGrab descriptions come from their GitHub READMEs. ThreadCode and ThreadFolio were checked against the local READMEs, application manifests and GitHub descriptions. Titles follow the repository names.

| Project | Icon source |
| --- | --- |
| ThreadPlay | `ThreadPlay/src-tauri/icons/128x128.png` |
| ThreadGrab | `ThreadGrab/src-tauri/icons/128x128.png` |
| ThreadCode | `ThreadCode/public/brand.png` |
| ThreadFolio | `ThreadFolio/src-tauri/icons/128x128.png` |

Trellis is described only as a GRC project for a private company with development ongoing in parallel, based on the user's statement. `trellis-logo.svg` recreates the supplied reference as eight rounded diagonal bars; it contains no phone screenshot, company name or invented product features.

Threadplan now mentions Android and Windows; its README documents the Tauri Windows foundation. Threadforge Rust and Aegis-2 remain excluded as requested.

## Logos

The supplied icon sheet provides the colored marks for the matching Thread products. Aegis retains its own logo. `thread-icon-system-reference.png` is a byte-for-byte project copy, SHA-256 `1ace78cf3d604c90df6832ea18e652089cb5ca417303afc46972cc6067444776`.

The SVG embeds the reference once and uses clipped SVG viewports for each icon. The original PNG is not cropped, resampled, repainted or otherwise edited. Labels and neighboring icons are excluded from the icon viewports. Aegis keeps its eagle asset and Trellis keeps its lattice mark. The supplied AEGIS tile is intentionally unused.

| Current project | Supplied icon |
| --- | --- |
| Threadforge / Mobile | TF orange-red / FM amber |
| Threadshot / Threadnote / Threadplan | TS pink-red / TN yellow / TP green |
| ThreadVoice / ThreadCalendar | TV purple / TC blue |
| ThreadMail / ThreadStorage including Android | TM blue / TS cyan |
| ThreadAura / Threadlendar Dock | TA purple / TL blue (ThreadLander tile) |
| ThreadToolbox / Thread Releases | TB orange (ThreadBox tile, shared with the download hub) |
| ThreadAccount / ThreadBots | TA pink (ThreadAccounts tile) / TB purple |
| ThreadMap | TM amber-orange |

ThreadLens uses its current approved lilac **TL** master from `F:/coding/Github_Repos/ThreadLens/public/brand/threadlens.svg`, copied unchanged to `threadlens-logo.svg` and embedded with namespaced SVG IDs. ThreadAlert and ThreadDiscovery are not added as projects: the sheet supplies icons but no project descriptions, and neither is part of the inspected project inventory.

AI Usage and WoW Control use the original `imgs/plugin/category-icon@2x.png` files from their Stream Deck plugin packages. Their descriptions reflect the actions in each plugin’s `manifest.json`.

### Repository assets used before the supplied branding

The prior audit below records the repository assets that were checked before the user's newer icon sheet superseded the matching Thread logos. The unlisted project marks above and Aegis still use their existing assets.

| Project | Asset |
| --- | --- |
| Aegis GRC / Helpdesk / Website | `public/aegis-eagle.png`; remote GRC, remote Helpdesk and local Website files have matching SHA-256 hashes |
| Threadforge | `public/threadforge-emblem.webp`, referenced by `APP_LOGO` |
| Threadforge Mobile | `app/src/main/res/drawable-nodpi/threadforge_logo.png` |
| Threadnote | 128px PNG in `resources/icon.ico`, generated from the same logo used by `BrandMark` |
| ThreadVoice | `src/renderer/logo-symbol.png`, referenced by its main and overlay interfaces |
| ThreadCalendar | `src/renderer/assets/calendar-logo.png`, the current renderer asset |
| Threadplan | 128px PNG in `src-tauri/icons/icon.ico`; current supplied calendar/ribbon logo validated for Android and Windows |
| ThreadMail | `public/app-icon.png`, identical to the active `app-logo.png` blob |
| ThreadStorage / Android | `src-tauri/icons/128x128.png` |
| Threadshot | 128px PNG in `build/threadshot.ico`, generated from `build/threadshot-logo.png` |
| ThreadAura | `src-tauri/icons/128x128.png`, packaged from the current logo |
| ThreadToolbox | `build/icon.png`, generated from the current `public/branding/toolbox.png` |
| ThreadAccount | 128px PNG in `public/assets/app-icon.ico`; the active app uses the matching PNG, rather than the placeholder SVG |
| ThreadBots | `src-tauri/icons/128x128.png`, generated from `src/assets/logo.png` |
| ThreadMap | `packages/desktop/build/icon.svg`; internal SVG IDs are namespaced |
| ThreadLens | Superseded magnifying-glass mark; now uses the approved lilac TL master documented above |
| Thread Releases | Uses the Toolbox catalog icon as a distribution-hub illustration, not a separate claimed application logo |

Threadlendar Dock uses the supplied ThreadLander tile. Aegis Website's remote repository is unavailable, so its local interface asset was checked instead.

The historical Phosphor MIT license is retained in `font-licenses/`; the profile now uses ThreadLens's branded TL master.

## Additional languages and scripting

The toolbox now groups 24 languages and scripts above a separate row of 11 development tools. Java, TypeScript and PowerShell moved from the original tool strip into the language grid. HTML and CSS cover web interfaces. The inventory is based on application code, database migrations, shaders and support scripts. It excludes dependencies, design references and generated build files.

| Language / format | Evidence |
| --- | --- |
| JavaScript | `ThreadLens/server/index.mjs`, `ThreadFolio/src/main.js` |
| Rust | `Threadstorage/src-tauri/src/settings.rs`; `ThreadAura/src-tauri/src/winrt.rs` |
| Kotlin | Threadforge Mobile `app/src/main`; Threadplan `modules/threadplan-system/android/src/main/java/com/threadplan/system/WidgetModel.kt` |
| Go | `ThreadstorageAndroid/mobile-engine/peerclient/client.go` |
| Swift | `ThreadstorageAndroid/src-tauri/mobile-runtime/ios/Sources/ExamplePlugin.swift` implements native storage and transfer functions |
| Lua | `Elvui-Heavys ui/HeavysUI.lua` |
| Python | `Threadforge/scripts/package-vscode.py`; `Threadplan/scripts/generate-theme-assets.py` |
| Bash | `cee-grc-tool/deploy/release.sh` |
| HTML / CSS | ThreadLens `index.html`, `src/styles.css`; Thread web interfaces |
| C / Objective-C | Audio output controls in `host/audio/output.c` and macOS virtual display support in `host/virtual_display/mac.m` |
| C++ / C# | Windows virtual camera in `vcam/TvaliCam.cpp` and widget drawing code in `windows/AIUsage/Draw.cs` |
| HLSL / Metal | HDR conversion in `host/capture/dxgi/hdr.hlsl` and video rendering in `metal/video.metal` |
| SQL / PL/pgSQL | PostgreSQL schema migrations and the function in `db/changelog/274-tenant-rls.sql` |
| PowerShell / Batch / VBScript | Packaging in `package.ps1`, the `ThreadAccount.cmd` launcher and the `ThreadMeter.vbs` tray launcher |
| NSIS | Windows installer hooks in `Threadbots/src-tauri/nsis/hooks.nsh` |

C, C++ and C# use the original [Skill Icons](https://github.com/tandpfun/skill-icons) SVGs (`C.svg`, `CPP.svg` and `CS.svg`). Objective-C, HLSL, Metal, SQL, PL/pgSQL, Batch, VBScript and NSIS use custom vector marks. The remaining tiles reuse the existing artwork. All icons are embedded in the profile SVG. The Skill Icons MIT license is at `font-licenses/skill-icons-MIT.txt`. Claude's starburst uses `#D97757`, matching the existing `Threadforge/public/providers/claude-color.svg` asset; its original outline is retained.
