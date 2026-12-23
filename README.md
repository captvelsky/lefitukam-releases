# Lefitukam

Switches Wi-Fi automatically whenever you move to another desktop (Space) on your Mac. Requires macOS 13 or later.

## Install

1. Download the zip for your Mac from the [latest release](https://github.com/captvelsky/lefitukam-releases/releases/latest): `Lefitukam-apple-silicon.zip` (M1 or later) or `Lefitukam-intel.zip`.
2. Unzip it and move Lefitukam to the Applications folder.
3. Open it once. macOS blocks it because it is not notarized by Apple.
4. Go to System Settings > Privacy & Security and click **Open Anyway**.

After that, Lefitukam offers new versions by itself.

## If it says "can't be opened"

Make sure you have the right zip for your Mac: check Apple menu > About This Mac. "Chip: Apple M…" needs `apple-silicon`, "Processor: Intel" needs `intel`. Delete older copies of Lefitukam first.

If it still doesn't open, run this in Terminal. It removes the macOS download block for Lefitukam only:

```sh
xattr -dr com.apple.quarantine /Applications/Lefitukam.app
open /Applications/Lefitukam.app
```

Lefitukam has no Dock icon; look for it in the menu bar.
