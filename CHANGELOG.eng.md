# Lets Play Changelog

## 0.2.5 (2026-12-30)

- **Music island (Windows):** a compact two-theme player with volume controls, pinning and drag-to-detach, plus quick access to favorites, playlists and My Wave with cover art.
- **Background automatic downloads (Android):** new tracks from a trusted PC download over unmetered Wi-Fi after approval on both devices. Locally removed files are not downloaded again; automatic downloads never delete PC files.
- **Automatic download controls:** each device has its own menu control and a badge shown only when enabled. Android confirms changes to its single PC source without changing the selected device for manual sync.
- **Wi-Fi and VPN:** library downloads can use a VPN running over unmetered Wi-Fi if it allows local access to the paired PC; cellular transfers remain excluded.
- **Synchronization:** improved integrity checks, transfer reliability and interruption recovery; protected folder selection, concurrent imports, favorites and playlists.
- **Playback:** restore track, position and queue without autoplay; improve rapid switching from the Android notification shade and playback handoff between devices.
- **New features:** sleep timer, Play Next, recent history of 100 tracks, multi-select and Windows crossfade (2–12 seconds).
- **Interface:** cleaner light theme, remembered theme and section, improved selection highlights, animations and dropdowns; waveform progress restored in fullscreen and side players.
- **Windows:** volume remains accessible when the side player is hidden; taskbar thumbnail controls are more reliable.

## 0.2.4 (2026-12-29)

- **Windows:** fixed upgrades from previous versions with long file paths. The installer stages the complete new application before safely replacing the old one and retaining a backup.
- **Windows:** removed unnecessary Android files from the installer, reducing its size and preventing legacy-uninstaller path failures.
- **Interface:** fixed update notification action and dismiss buttons.

## 0.2.3 (2026-12-29)

- **Windows:** the installer gracefully closes only Lets Play from the selected installation path, including tray instances, and saves playback state before updating. Fixed misleading close-app messages and copy retries.
- **Windows — opening files:** added Open with support, temporary playback without copying, and correct selection of imported copies. Drag-and-drop indexes selected files instead of rescanning the entire library.
- **Android and library:** fixed large playback queues, recovery of large embedded artwork, and incomplete-scan catalog protection. Separate artwork previews and bounded cache.
- **Performance:** persist queue and position separately, and limit memory use during My Wave analysis.

## 0.2.2 (2026-12-29)

- **Windows — music import:** two drag-and-drop zones for files and folders, to the library or a playlist. Folder structure and originals are preserved; unsupported files and duplicates are skipped.
- **Cross-device playback:** hand off the current track, queue, playback position, shuffle, repeat and playlist context between Windows and Android.
- **Android — background availability:** optional connection to a paired PC, automatic local-network reconnect and controls through a system notification.
- **Android Auto (experimental):** improved system audio routing and playback context restoration; removed diagnostic logging.
- **Windows — floating player:** stable controls, dragging and pinning across track changes; position persists across restarts.
- **Music sharing:** fixed the Share dialog reopening after cancellation and stale device-discovery responses.

## 0.2.1 (2026-12-28)

- **Playback handoff:** fix mismatched track and play/pause state, stale commands during device switching and short connection interruptions. The open audio-output list updates automatically.
- **Collections:** badges for favorites, playlists, artists and albums; dismiss to return the queue to the whole library without restarting the current track.
- **Sorting:** reverse sorting by pressing the active chip again in favorites and playlists; red playlist creation buttons in every theme.
- **Windows:** configurable keyboard shortcuts and gamepad buttons in the active window for play/pause, stop, track switching and ten-second seeking. Optional audio ducking after 1.5 seconds of other sound.
- **Interface:** more space between titles and tabs on Windows and Android, subtler artwork parallax and rotation.

## 0.2.0 (2026-12-28)

- **Sync:** up to five devices, Windows ↔ Android and Android ↔ Android music transfers, QR pairing, transfer confirmation and nearby single-track sharing. Improved speed, progress and connection recovery.
- **Library:** edit track titles, artists and albums locally without changing original files; reliable library and favorites recovery.
- **Playback:** equalizer with presets and graph, volume normalization on Windows, persistent shuffle and playback position, improved audio-output switching.
- **Android Auto (experimental):** browse the library, favorites, playlists and My Wave, control playback and optionally export diagnostics. Head-unit compatibility is still being tested.
- **Windows:** configurable close-to-tray behavior, compact tray menu player and updated floating mini-player.
- **Android:** adaptive 4×2, 4×1 and 2×2 widgets, notification controls, smooth bottom navigation and correct return from the full-screen player.
- **Interface and settings:** unified Windows and Android design, Russian and English languages, reorganized settings, simplified effects mode and unified update checks.
- **Stability and performance:** load artwork as you scroll, optimize large libraries, background work and memory; fix search, dialogs and connection-state issues.

## 0.1.5 (2026-12-25)

- Reorganized settings with a shared header, three sections, interactive rows with subtle hover and a shared glass theme menu, library statistics and cache, adaptive sync states, device menu and expandable changelog.
- Unified update checking automatically chooses signed OTA or the required APK; app and interface versions remain separately visible.
- Android: 2×2 widget with cover art, title and artist, progress and playback controls; content adapts to available height.
- Windows: signed interface OTA updates without a new installer, compatibility validation, activation on restart and rollback after failed startup.
- Fixed clipped keyboard focus rings on settings tabs; in-app release notes show only the current version.

## 0.1.4 (2026-12-25)

- **My Wave:** mood collections with cover collages, independent track ratings, saving as playlists, refreshing all waves with progress, and exiting the active wave using its badge.
- **Windows:** track-change mini-player overlay with smooth animation, pinning, dragging, seeking and shared controls; open it manually from docked and fullscreen players.
- **Interface:** aligned headers and device badges, adaptive sidebar, favorite and playlist sorting, equal transport button spacing, improved scrolling and fullscreen player.
- **Memory and performance:** virtualized large track lists, sized artwork thumbnails, deduplicated and bounded disk cache, inactive list and overlay cleanup, fewer unnecessary blur and animation computations.
- **Synchronization and reliability:** update only changed data, preserve the queue and current track, and fix initial layout after reload.
- **Android:** signed web OTA update from 0.1.3 to 0.1.4 without reinstalling the APK. The 0.1.4 APK is available for fresh installs.

## 0.1.3 (2026-12-24)

- **Updates:** signed Android web interface OTA updates without installing another APK, integrity checks and automatic rollback; separate APK and interface versions.
- **Interface:** update banners with progress on Windows and Android, smooth scrolling header on Android, new launcher icons and a compact brand mark.
- **Performance:** faster library indexing, filtering and metadata synchronization; reduced idle/background work, optimized favorites and My Wave analysis.
- **Windows reliability:** local state and preference backups, automatic renderer recovery, reconnection and audio output checks after resume.
- **Playback:** deleting the current track advances to the next queued track; deleting other tracks does not interrupt playback.

## 0.1.2 (2026-12-24)

- Fixed standalone Windows and Android playback after disconnecting: stale remote mode no longer blocks the local library; pairing and files are preserved.
- Android falls back to the system audio output if the selected route is unavailable, without interrupting track startup.

## 0.1.1 (2026-12-24)

- **Interface:** responsive resizable Windows panels, full and bottom players, consistent Liquid Glass styling, and saved window geometry.
- **Library and search:** unified artist and album tabs and cards, typo-tolerant and transliterated search, smoother scrolling and filtering without layout jumps.
- **My Wave:** shared app background, unified fullscreen player, mood switching and queue.
- **Android:** swipe down to minimize, swipe between covers, hide-on-scroll navigation, improved keyboard search, refreshed app icon and a fix for the blank startup screen.
- **Playback and devices:** two-way audio output selection on paired Windows and Android devices, consistent controls, improved performance and stability.

## 0.1.0 (2026-12-24)

- **Player and design:** responsive full-screen and mini-player, Liquid Glass styling, themes, playback settings, media keys and audio output selection.
- **Library:** local folders, albums, artists, favorites, playlists and My Wave with mood presets and on-device analysis.
- **Device sync:** optional QR pairing, authenticated two-way transfers, metadata updates, favorites and playlists, playback handoff and confirmed deletion.
- **Android:** native background playback, three home-screen widgets, media notification controls and experimental Android Auto support.
- **Reliability and updates:** verified file transfers, lighter artwork caching, smoother progress and volume, local recovery and GitHub update support.
