![The dock](https://raw.githubusercontent.com/Rover1218/PixelPerch/main/docs/pictures/dock.png)

Off at first. Switch it on in **Settings, Taskbar**, and it takes the place of
Windows' taskbar:

- your pinned apps, running apps, and live previews of their windows
- a button for each browser profile
- with several screens: all apps on each dock, or only the ones open there
- tray icons (on the main screen or on every one), battery, microphone, and a
  clock if you want one
- unread notifications counted on the apps
- at the bottom, top, left or right, on one screen or all
- hanging from the edge like the island, or floating
- hidden while a window is maximised, always, or never; an app that flashes for
  attention brings it out for a few seconds

With **Tray icons** set to **Main screen**, only the date and time follow
the apps on other docks. Choose **Every screen** for all system controls.

Right-click PixelPerch's tray icon to switch between the Windows taskbar
and PixelPerch's dock.

Drag apps to reorder them. Drop a file on an app to open it there.
Right-click the Start button for Windows' quick links menu (as Win+X), and an
app for its recent files and tasks, plus **End task** when it is on in Windows' settings. To get
Windows' own taskbar back, right-click the dock or PixelPerch's tray icon.
Right-clicking the dock also gives Windows' Task Manager, Settings, Pause
notch, Restart and Quit,
so the tray icon can be switched off in **Settings, General** while the dock
is on; with the dock off the icon stays, since it is then the way to Settings
and Quit. If PixelPerch
ever stops unexpectedly, Windows' taskbar comes back by itself.

## Handy switches

All in **Settings, Taskbar**:

| Switch | What it does |
|---|---|
| Unread badges | Counts an app's new notifications on its icon |
| Windows go under the dock | With Auto-hide off, maximised windows fill the screen |
| Network speed always shown | Down and up beside the icon, every second |
| Sound on the dock | Shows the level; a click opens the volume, the wheel turns it |
| Volume with the wheel | Scroll anywhere over the dock to turn the volume |
| Keyboard language | Shown when you have more than one; a click switches |
| IME mode | For Chinese, Japanese and Korean keyboards: whether they type their own letters or English |
| Show desktop | A thin strip at the end of the dock |
| Apps on each screen | With more than one screen: all apps, that screen's with your pins, or only open ones |
| Icons on a side dock | Centred, or from the top |
| Tray icons | With more than one screen: on the main one, or on every one |
| Icon zoom | Icons grow under the pointer |
| Size, Icon size, Gap from edge | How thick the dock is, how large its icons are, and its distance from the edge |

## The order beside the clock

The tray icons, battery, clock and the others can have your own order. Write it
in `config.toml` (**Settings, Data & about** opens its folder), under `[taskbar]`:

```toml
status_order = ["tray", "mic", "language", "network", "sound", "quick", "battery", "clock"]
```

What you leave out follows in the usual order.
