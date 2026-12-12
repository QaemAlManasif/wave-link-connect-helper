# Set up Wave Link Connect with the Wave Link Connect Helper

> The latest version of this guide is at **[qaemdev.com/guides/wave-link-connect-setup](https://qaemdev.com/guides/wave-link-connect-setup)**.

Wave Link Connect puts Elgato Wave Link's mixer on your XENEON EDGE: a fader, mute and live meter for every channel, both mixes, the output you listen on and your microphone. Wave Link only talks to Elgato's own software, so the widget reaches it through the Wave Link Connect Helper, a free app for your PC. No account, nothing to copy.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE with iCUE 5.49 or newer, on Windows.**
> - **Elgato Wave Link 3** (or Wave Link 2) on this PC.
> - **The Wave Link Connect Helper**, QaemDev's free helper app. Step 1 installs it.

## Step 1: Install the Wave Link Connect Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Wave Link Connect Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/wave-link-connect-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper starts with Windows and runs in the background, with no window and no tray icon: open **Wave Link Connect Helper** from the Start menu to see whether it's running, or quit it.

If you used Wave Link Connect before, your settings carry over: they live in `%LOCALAPPDATA%\QaemHub\data\wavelink`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from Wave Link Connect's listing on the Elgato Marketplace.
2. Double-click the file. iCUE picks it up and imports it.
3. If nothing happens, open iCUE, go to the **Widgets** panel for your EDGE, use the **+** button and choose the file.

## Step 3: Place it and pick its design

Drag **Wave Link Connect** onto a screen area of your EDGE. It lays itself out for any tile, from the smallest to full width, landscape or portrait. In the widget's settings, pick a design:

| Design | What it shows |
| --- | --- |
| Console | A strip per channel: picture, name, a tall fader with its live meter, the level and a mute button. |
| Rows | A line per channel with a long fader. |
| Pads | A big square per channel. Tap to mute, slide the fader along the bottom to set the level. |
| Monitor | The Personal and Stream mixes, the output you listen on and your microphone's mute. |

Then pick the mix the faders set (**Personal Mix** or **Stream Mix**) and which channels show. Add the widget more than once to give each copy its own design, mix and channels.

## Step 4: Start Wave Link and let iCUE reach the helper

Open Wave Link. The widget connects as soon as Wave Link is running; if it isn't, the widget says so and offers a button to start it.

The Wave Link Connect Helper holds no passwords or keys, so it lets the widget straight in: there's nothing to allow in the helper.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the Wave Link Connect Helper on your own PC.

## Good to know

- **Faders move only when you slide them**, never on a tap. **Show only** keeps a stray touch from changing a level at all.
- **Privacy.** Wave Link Connect talks only to the helper on your own PC, and the helper only to Wave Link on the same PC. Nothing is sent anywhere else.

## Troubleshooting

### "Qaem Hub isn't running"

The Wave Link Connect Helper isn't running. Open **Wave Link Connect Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### "Switch on Wave Link in Qaem Hub"

The widget can't find the Wave Link Connect Helper. Install it as in Step 1, or open it from the Start menu if it's installed but not running.

### "Update Qaem Hub"

Your Wave Link Connect Helper is older than the widget. Download the newest installer from [Releases](https://github.com/QaemAlManasif/wave-link-connect-helper/releases/latest) and run it.

### Wave Link is closed or not installed

Start Wave Link, or tap the widget's button to start it. If Wave Link isn't installed, install Elgato Wave Link 3 (or Wave Link 2) first.

Wave Link Connect is an independent widget by QaemDev. It isn't made, endorsed or supported by Elgato or Corsair; Wave Link is a trademark of Elgato.
