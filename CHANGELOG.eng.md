# Lets Play Changelog

## 0.1.0 (2026-12-24)

- The Android page background extends beneath the status bar without a separate strip. The open drawer stacks above the mini-player, with safe-area spacing and accessible Settings.

- The Settings page keeps one persistent title above its tabs, matching the Lets Todo layout.

- General settings provide local music folder selection without pairing; both platforms operate independently, with sync optional.

- Made updater listener initialization non-blocking, added recovery from a validated native media catalog and protection against unverified empty indexes. Sync notifications are shown only during active operations.

- Widget controls and output badge are translucent; the built-in speaker consistently reads Phone during playback and pause.

- Track deletion supports local-only and explicitly confirmed paired-device deletion. Tombstones are scoped to exact SHA-256 and paired devices; sync suppresses deleted content, changed files are preserved, and Windows uses the recycle bin. Android media service persists active playback when closing the task and saves position for a system service restart.

- Added separate 4×1 and 2×2 home widgets: background artwork and five controls, without title, time, or device picker. All three widgets control the same active player.

- Unified settings tabs for General, Sync, and Application. Prepared GitHub update flows for Windows and Android with explicit download/install and Android APK integrity and signer validation; publication remains pending device tests.

- Handle rejected Android routes by rolling back the preference and retrying after media preparation. Added a native system audio-output switcher fallback in the app and widget.

- The Android widget uses a stationary wave with advancing progress and a straight line on pause, removing phase jumps between widget refreshes.

- The player and Android widget list available local audio outputs, including speaker, Bluetooth, headphones, USB, and supported routes. Windows uses an app-specific sink; Android requests a preferred device and shows the actual route when available.

- Added an output picker in the widget top-right corner: native dialog over the home screen, PC availability, and authenticated pause-before-transfer handoff.

- Added an Application page with version, update availability, temporary cache size and safe cleanup, and changelog. GitHub releases are not connected yet.

- Redesigned the home widget with shaded artwork, title and artist, wave progress and elapsed/total time; shuffle, previous, Play/Pause, next and favorite controls. Shuffle follows the selected device and highlights when active.

- Removed the extra Android adaptive-icon background and inset the original dimensional Play button into the launcher mask safe zone.

- The Android widget remembers the selected PC and checks its state after app closure instead of starting local audio. Switching to PC releases the native local player; the hub pauses unexpected secondary playback.

- Android seek replaces the mini-player border, hides the thumb, and thickens on touch. Remote volume streams while dragging, wakes the PC immediately, coalesces obsolete values and smoothly ramps the audio level.

- Android mini-player seek uses a plain filled line at the glass panel top edge without time or wave; fullscreen progress is unchanged.
- Android mini seek stays inside the bottom bar, and Play expands into a wider pill when space permits.
- The seek wave smoothly forms during Play and flattens on pause to the same thickness as the remaining line; period 1.6 seconds.
- Slowed the decorative seek wave to a two-second period without changing playback position.
- Mini wave seek is visible on compact layouts; shuffle state and accent are shared across both transports.
- Android home-screen widget with artwork, title, previous, Play/Pause, next and favorite; cold play starts My Wave. Favorites from media session and notification are persisted until synchronization; QR scanner follows device orientation.
- Windows migrates embedded artwork from the JSON index to a separate local cache and delivers URLs on demand. Mini player now has a favorite button instead of queue and the animated wave seek.
- Unified the mini and fullscreen transport styling; the volume track now fills up to its thumb.
- Reduced renderer workload with metadata-only IPC, lazy artwork, visible-page-only rendering and active-track highlighting without rebuilding the list. Analysis yields longer during playback.
- Favorites and playlists now automatically reconcile between paired devices alongside acoustic analysis; audio files still transfer only on request.
- A My Wave preset starts its selection immediately; removed the empty right column in narrow Windows layouts.
- Removed the separate artwork backdrop from active My Wave, retaining the app background.
- Refined My Wave: when started it shows the responsive cover and playback controls with mood presets underneath; the recommendation queue is not displayed.
- Acoustic analysis for the entire library syncs automatically by stable audio identity between paired devices without retransferring audio; starting My Wave transitions into a selectable queue.
- My Wave analysis continues through the full available library rather than stopping at the first batch, showing total and skipped counts.
- Added mood preset cards and a full-page gradient to My Wave. Mood uses approximate acoustic features rather than guaranteed emotional labels.
- My Wave: on-device recommendations using favorites, listening history and approximate sound features (energy, rhythm, dynamics), bounded cached analysis without audio uploads; rounded wave caps and expanding Play/Pause.
- Playback progress interpolates local and remote positions between snapshots, with higher slider precision; Android APK builds only upon explicit request.
- New tactile orange Play icon for Windows and Android; artist and album detail headers with artwork and contextual playback. Seamlessly looping wave, inactive line only on the remaining portion, simplified volume slider.
- Updated adaptive fullscreen player with blurred artwork, animated wave seek, Escape, device popover, albums by artist and Android glass system areas. Library network badge opens Sync, where the folder can be selected. F5 refreshes data without reloading the window while playing; improved authoritative track display during shuffle.
- Shared local Windows (Electron) and Android (Capacitor) music player: selected-folder library, artists, favorites, playlists, queue, ID3 artwork, play/pause, previous/next, shuffle, repeat, volume and seeking.
- Recursive audio indexing with discovery and indexing progress and a reusable index cache; sync never deletes tracks merely because they are absent on the other device.
- QR pairing on the same network, AES-GCM encrypted requests and SHA-256 file integrity checks, paired-PC rediscovery and availability status. Manual synchronization from either device, transfer progress, offline copies, and revision-based favorites/playlist merging.
- UI using Let's Todo and Let's to Day design tokens: gradient, flat liquid-glass header and footer, sticky library header, drawer with blurred dismissible backdrop, full player and swipe gestures. Official Lucide icons and an explicit circular synchronization action.
- Windows starts with existing local Electron tooling without reinstalling it; visible window, single-instance protection and GPU cache workaround.
- Local protocol and metadata merge tests and wide/mobile Electron UI checks passed; Android debug APK built. Physical-device testing was performed later (see the summary below).
- Wide layout keeps the full player on the right and widens the left menu; compact layout uses the bottom player.
- Removed the window width cap; the right player adapts to the screen and centers uncropped cover art.
- Android: system, light and dark themes with matching system bars; swipe right for the menu, left for the player. Select a destination folder through Android file picker, recursively index existing music, skip SHA-256 duplicates, preserve subfolders and protect existing files.
- The compact Android player’s Play button remains perfectly circular.
- Disabled native tap highlights and selection of interface labels; track titles and text inputs remain selectable.
- Fixed seeking: Windows and Android serve correct byte ranges and the slider no longer jumps during dragging. The player opens leftward and closes rightward; Android Back returns to the library before minimizing the app.
- Android: cover art is stored separately so the WebView index stays small; native playback service with seeking, background playback, media notifications and experimental Android Auto media browsing (vehicle verification pending). Both platforms use an exponential volume curve for finer low-volume control.
- Scrolling down collapses the library header to its title on Liquid Glass; scrolling up restores folder, sync, search and shuffle actions.
- Added library comparison before transfer, a shared context menu via right-click/ellipsis, and confirmed removal on the current device. The volume readout has a fixed width and displays only the number.
- Windows: replaced the default Electron menu with a draggable glass title bar and minimize, maximize and close controls matching Let’s Todo.
- The library restores immediately from its saved index, with folder changes checked in the background. Last track, position, queue and modes persist across launches without autoplay. F5 remains the Windows reload shortcut.
- Local cross-device playback for paired Windows and Android: output selection, handoff of the active track and position, shared transport, queue and volume controls. Handoffs require the track to already be available on the target. Maximized Windows uses the bottom player with a full-screen player action.
- Android QR scanner opens in landscape; connection badge remains in the library header while scrolling. Distinguishes network presence from remote playback readiness, with readable missing-track and outdated-app errors without the IPC prefix.
- Every Windows window size uses the bottom player bar; the expand icon opens a full-workspace player with a top-right close button.
- Track changes immediately preview the new cover on the initiating device; confirmed playback state then updates other devices without reverting the artwork.
- Windows bottom-player volume uses a compact button, upward-opening vertical slider, mouse wheel control and a numeric volume hint.
- Android landscape keeps the library and bottom player without a right sidebar. In a short full-player viewport on Windows and Android, artwork sits left and track information and controls sit right.
- Android restores system-bar color and icon contrast on theme, orientation, focus and resume changes. Restored tracks create a paused media session without autoplay, and media controls are republished when returning to the app.
- Fixed Windows-to-Android transfer: native bridge accepts integer JSON file sizes and chunk offsets regardless of Integer/Long representation, preserving integrity and size checks. Also fixes numeric seek and volume arguments.
- Native Android foreground data-sync service keeps transfers independent of the WebView while the screen is locked, with a bounded wake lock. Separate lock-screen sync notification shows connectivity, current artist/track, completed file count, total percentage and speed; library header displays a thin progress line. Partial files are cleaned on interruption, verified files and index are retained; chunk requests can use up to 1 MiB.
- Android folder export writes a temporary document, validates SHA-256 before renaming it to the final name, and cleans only its own incomplete document after interruption.
- Reverse synchronization: a separate Copy to PC action on both platforms transfers only tracks missing by SHA-256 into a “С телефона” subfolder of the selected Windows library, preserving all Android sources and existing PC files; imported files are indexed immediately.
- Windows media keys and taskbar thumbnail controls (previous, Play/Pause, next, Stop) work with the selected playback device. System MediaSession receives position and transport actions.
- MP3 comparison recognizes ID3-only changes without retransferring audio. Only tags/artwork are sent; existing local audio bytes remain unchanged and the updated file is SHA-256 verified before replacement, preserving favorites and playlist references. Metadata updates have a separate count.
- Android media notification projects the active PC session instead of a paused local copy. Native polling updates position and routes lock-screen transport to the PC, labels the playback source, and reports a disconnected PC.

- Fixed Next from Android media controls when playing on PC: search no longer shrinks the playback queue to one result; manual skip from a singleton queue expands to the library. If only one track exists, Next no longer restarts it.

### Test summary, 2026-12-24

- All 11 automated Node.js tests passed, as did Electron UI and Windows startup checks; JVM checks covered Android numeric types, MP3 audio-byte preservation, and projected playback position. The Android APK was built, signature-verified, and the latest build installed on a physical phone.
- On physical devices, the user confirmed startup, Android library recovery, PC-to-Android playback control, successful Windows-to-Android transfer, reverse import into “С телефона”, and updating a renamed/retagged MP3.
- Locked-screen background transfer and the updated media notification's position/source still require a physical-phone check; Android Auto remains experimental and requires an in-car test.

### Planned

- Windows updates through GitHub Releases: version check, changelog, and signed build installation. No public release has been published.
- Extend metadata-only recognition to other audio formats; currently the safe metadata-only replacement supports MP3.

