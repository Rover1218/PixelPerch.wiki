PixelPerch 1.4.0 brings Windows 10, ARM64 and the ideas and fixes of many people. Thank you!
[Download it](https://github.com/Rover1218/PixelPerch/releases/tag/v1.4.0) · [All versions](https://github.com/Rover1218/PixelPerch/releases) · [[What was new in 1.3.0|New-in-1.3.0]]

## New
**Windows 10 and ARM64**
- **Windows 10**, version 2004 or later, with the same setup file, and in the Microsoft Store. Windows 10 has no blur, so the glass is a see-through tint. This is the first version for it and it needs your help: [tell us what doesn't work](https://github.com/Rover1218/PixelPerch/issues). Thanks @rajaabdurrafay for trying it on a real Windows 10 PC, and @zombiek731 for a version of it (#295)
- **ARM64** (Snapdragon laptops) with a setup of its own: `PixelPerch-Setup-arm64.exe`. A first version too. Thanks for the idea and the groundwork in #289

**Island**
- **Choose what stands beside the time** on the closed island: the weekday, the date, Windows' short date, or only the time (#163)
- **Clock size**: make the closed clock up to 150% bigger, in Settings, Appearance. Thanks @Omer-Gever (#239, #62)
- **Keep the island on your other screen**, not only on the main one (#184)
- **Scrolling glides** in every list. Thanks @tanishrajh (#157)
- **Space on a folder** shows what is in it, and a click goes in. Thanks @toanvc0910 (#178)
- **Click to open** the island instead of pointing at it, and a key that opens it from any app. Thanks @Omer-Gever (#257)
- **Lyrics on the closed island**, line by line. Thanks @Omer-Gever (#256)
- **Switch between players**: when two or more have music or a video, dots in the Music tab show the next one (#261)
- **The clock can stay in fullscreen.** Thanks @MiniFullC (#246)
- **Drag the AI tab's tiles** into your own order. Thanks @MiniFullC (#266)
- **Search brings an open app forward** instead of starting it again. Thanks @MiniFullC (#250). Editors, browsers, File Explorer and Terminal open a new window; open windows are listed below the app, and **+** opens one more

**Search**
- **Paste a path** and Enter opens that file or folder. Thanks @Lawhoer (#283)
- **Windows' own tools**: Device Manager, Disk Management, Environment variables and more, also by names like regedit and services.msc (#288)
- **Ctrl+Backspace** deletes the last word, here and in every other one-line field. Thanks @marc6310 for the idea (#306)

**Dock**
- **A hidden dock slides out** for a few seconds when an app flashes for attention (#293)
- **A button for each browser profile**, even when only the browser is pinned. Thanks @toanvc0910 (#179)
- **Only open apps**: each screen's dock can show just the apps open there (#185)
- **The icons under "^" show their names** when you point at them (#177)
- **A side dock's icons can start at the top.** Thanks @ifroute (#233)
- **Docks without the tray** keep just the clock beside their apps. Thanks @JaxhLee (#213)
- **IME mode**: 中 or 英 on the dock for Chinese keyboards, and the same for Japanese and Korean (#274)
- **Back to the dock** from the tray icon's menu, after switching to Windows' taskbar. Thanks @JaxhLee (#214)
- **Your own order** for the items beside the clock, with `status_order` in the config file. Thanks @Omer-Gever (#254)

**Task Manager**
- **A tile for the NPU** on PCs that have one. Thanks @cehojac (#296)

**Quick Controls**
- **Mute one app** with the button beside its volume. Thanks @Omer-Gever (#241)

**Backup**
- **Export and Restore** in Settings, Data & about: your settings, notes, tasks and reminders in one file, for a new PC or a fresh Windows. Thanks @joseorteha for the idea (#154)

**Languages**
- **Hebrew**, written right to left. Thanks @yosef-chai (#188, #192)

## Fixed
**Dock**
- An app clicked while Start is open over a fullscreen game stays in front of it (#304)
- PixelPerch's own Settings window always has its icon (#261)
- The Show desktop line stands in the middle of its light, and turning it on turns Show desktop on
- No window stays on top of everything after Show desktop or Win+D (#194, #197)
- Windows of programs run as administrator get their button, and open again after being minimised. Thanks @casual1st (#160, #234)
- UAC prompts and other windows that only flash get their button (#205)
- Pinning an app or dragging a pin no longer makes the dock stall (#183)
- A window left off-screen comes back with one click. Thanks @June0821 (#210)
- The close button on window previews works every time. Thanks @JaxhLee (#215)
- A floating dock stays out while the pointer crosses the gap to it. Thanks @JaxhLee (#211)
- Tray icons added while Windows was starting keep up with their apps (#162, #170)
- The tray buttons' backgrounds line up. Thanks @JaxhLee (#217)
- Changing the dock's size, shape or side no longer shows Windows' taskbar for a moment. Thanks @ifroute (#232)
- A click anywhere on the dock closes an open menu (#187)
- Each keyboard language shows once. Thanks @Omer-Gever (#240, #237)
- File Explorer's and Zalo's windows join their pins. Thanks @toanvc0910 for Zalo (#171, #176)
- Start opens over fullscreen apps and windows run as administrator. Thanks @casual1st (#235, #209)
- A click on PixelPerch's own dock icon opens Settings. Thanks @Fearfull12 (#231, #223)
- Windows' Search is no longer cut off beside a dock on the side (#277)

**Island**
- **The portable copy can show notifications**: "Set up" in the Notifications tab did nothing there (#253). Update, then click it once more
- Spotify from its website, and other players that are only in the Start menu, get their button in the empty Music tab (#261)
- PixelPerch starts again by itself when the graphics driver restarts (#189)
- Muting the microphone also mutes the one used for calls. Thanks @pasqualezicchillodev (#202)
- The volume slider works with players whose sound comes from a helper program, such as Spotifast (#236)
- The time bar can be dragged only when the player allows it (#244), and players that don't report a song's length say so. Thanks @MiniFullC (#247)
- No volume popup while a voice-typing tool lowers the sound by itself. Thanks @MiniFullC (#248)
- The sound output and app volume lists scroll. Thanks @aloneangel45 (#181)
- The brightness percentage shows with several screens too (#191)
- Brightness of a second monitor no longer says "Not adjustable" (#273)
- Marking an area for a screenshot is smooth on large screens (#263)
- Long event titles are no longer cut. Thanks @joseorteha (#158)
- The mouse wheel works over the Music tab's volume. Thanks @Omer-Gever (#255)
- Clicks beside a popup reach the window behind it (#275)
- The lights on the music and shelf buttons have the right shape. Thanks @Lawhoer (#268, #270, #272)
- Notification popups show the message too, and a click goes to the app's open window (#284)
- The island's date is in the right order in Chinese, Japanese and Korean
- Settings says so when a change can't be saved (#279)
- A minimised window comes back when you click its preview. Thanks @Kozkan03 (#285)
- Calendars that couldn't be read are tried again after a minute, not half an hour (#294)
- The weather asks which place you mean when several have the same name (#294)
- The island opens again after a fullscreen app, and when the pointer comes straight back. Thanks @aloneangel45 (#182)

## Also
- A YouTube button in Settings, Data & about

## Smaller and lighter
The app is now about 2.7 MB, gives memory back soon after the island closes, and checks the tray icons with much less work.
