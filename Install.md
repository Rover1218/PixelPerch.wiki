You need Windows 11, or Windows 10 version 2004 or later. There are two ways: the
Microsoft Store, or the setup file here on GitHub, which is free and stays free.
It is the same app. Pick one, not both: only one copy runs at a time, and each
has its own settings.

| Your PC | What to take |
|---|---|
| Windows 11 | the Microsoft Store, or [PixelPerch-Setup.exe](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-Setup.exe) |
| Windows 11 on ARM (Snapdragon) | [PixelPerch-Setup-arm64.exe](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-Setup-arm64.exe) |
| Windows 10, version 2004 or later | the Microsoft Store, or [PixelPerch-Setup.exe](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-Setup.exe) |

Not sure? Press Win+R and type `winver` for the version. The processor is in
Windows Settings, System, About.

**On Windows 10** there is no blur behind windows like ours, so the glass is a
see-through tint, and the fonts and icons are Windows 10's own. Windows 10 and
ARM64 are new in 1.4.0: please [tell us](https://github.com/Rover1218/PixelPerch/issues)
what doesn't work there.

## From the Microsoft Store

Open [PixelPerch in the Microsoft Store](https://apps.microsoft.com/detail/9P2959VB9726)
and click the button there. Windows shows no warning, and the Store keeps
it up to date. It costs **1.99 USD** once, for that convenience. It has the same
features and the same updates.

## With the setup file

1. Download
   [PixelPerch-Setup.exe](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-Setup.exe)
   (on ARM: [PixelPerch-Setup-arm64.exe](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-Setup-arm64.exe))
   and open it.
2. Windows may say "Windows protected your PC", because the file isn't signed
   with a paid certificate. Click **More info**, then **Run anyway**.
3. Choose a folder if you want another one, and click **Install**.
4. Windows asks for permission once. Say **Yes** if you want notifications in
   the island. With **No**, everything else still works, and you can allow it
   later in the Notifications tab.

That's all. PixelPerch starts right away, and again each time you sign in. You
can switch that off in Settings.

<img src="https://raw.githubusercontent.com/Rover1218/PixelPerch/main/docs/pictures/setup.png" width="520" alt="The setup window">

<details>
<summary><b>What is that one permission for?</b></summary>

Windows lets an app read notifications only if the app belongs to a *package*,
and takes a package only if it trusts the certificate that signed it.
PixelPerch carries a tiny package with its own certificate. Adding the
certificate to this PC's "Trusted People" needs an administrator's Yes. The key
behind the certificate signed this one package and was then destroyed, so
nothing else can be signed with it. Uninstalling takes both away again.

</details>

On PCs with **Smart App Control** switched on, Windows may block the setup
altogether, as it does with most small unsigned apps.

## Portable, without installing

Download
[PixelPerch-portable-x64.zip](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-portable-x64.zip)
(on ARM: [PixelPerch-portable-arm64.zip](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-portable-arm64.zip)),
unzip it anywhere and open `pixelperch.exe` inside. It is the same app: its
settings stay in a `data` folder beside it, and updates replace it where it is.
For notifications in the island, click **Set up** in the Notifications tab once.

## Updates

A new version comes about once a week, when there is something to fix or add.

**From the Microsoft Store:** the Store updates it. This can be a few days later,
because Microsoft checks each version first.

**With the setup file:** PixelPerch looks for a new version here on GitHub
every hour. When there is one, an **Update** button shows in the island.
One click puts it in place, and your settings stay. Nothing is installed without that click, and only
updates signed with this project's own key are accepted.

To look right now: **Settings, Data & about**. To switch it off: **Settings,
General**.

## Uninstall

**Windows Settings, Apps, Installed apps, PixelPerch, Uninstall.** You can keep
your settings and history, or delete them too. The copy from the Store always
takes them with it, screenshots too, so copy the ones you want to keep first.
