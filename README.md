# Scroll Meter by Taalvo (beta)

See how much you scroll, and stop when you meant to. A free extension for Chrome,
Edge, Brave and other Chromium browsers.

- **How much you watch:** Shorts, videos and reels of the last 24 hours
- **Daily limit** for Instagram reels, with a reminder beside the reel
- **Hide Shorts** and ads on YouTube, gambling streams and banner ads on Kick
- Glow, a soft colour filter and quality that fits your screen

Everything stays on your device: [privacy policy](PRIVACY.md).

## Install on Windows with one command

1. Press the Windows key, type `PowerShell`, open it, paste this line and press Enter:

   ```powershell
   $d="$HOME\ScrollMeter"; $z="$env:TEMP\scroll-meter.zip"; irm https://github.com/narayan451/reel-meter/releases/latest/download/scroll-meter.zip -OutFile $z; Expand-Archive $z $d -Force; Set-Clipboard $d; "Ready: $d"
   ```

2. Open `chrome://extensions` in your browser (Edge: `edge://extensions`) and switch on **Developer mode**.
3. Click **Load unpacked**, paste the folder path (it is already copied) and press **Select Folder**.
4. On the page that opens, click **Agree and start**, then reload your YouTube, Instagram and Kick tabs.

The command downloads the zip from this page, unpacks it to the folder `ScrollMeter` in
your user folder and copies the folder's path. A browser does not let a command switch an
extension on, so steps 2 and 3 are yours.

## Install by hand

1. Download [scroll-meter.zip](https://github.com/narayan451/reel-meter/releases/latest/download/scroll-meter.zip) (not "Source code").
2. Unpack it into a folder you will keep. Deleting the folder removes the extension.
3. Go on with step 2 above and choose that folder.

## Update

Run the same command again (or unpack the new zip over the old folder), then press the
round arrow on Scroll Meter's card in `chrome://extensions`. It does not update by itself.

## Remove

Press **Remove** on its card in `chrome://extensions`, then delete the folder.

## Good to know

This is a beta. If a count looks wrong, write to datasender112@gmail.com.
Not affiliated with YouTube, Google, Instagram, Meta or Kick.
