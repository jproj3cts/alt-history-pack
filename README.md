# Alt-History mod pack

## Install (Windows)

**[Download the installer](https://github.com/jproj3cts/alt-history-pack/raw/main/installer/AltHistory-Setup.exe)**,
run it, then open Alt-History from the Start menu or desktop. No admin rights needed.
You need Minecraft (Java Edition) and, to play with friends over Steam, Steam running.

The launcher keeps itself and the mods up to date every time it starts, so you only
install once. If Windows SmartScreen warns about an unknown publisher, click
"More info" then "Run anyway".

## Install (Linux)

1. Install Java 21 (for example `sudo apt install openjdk-21-jre` on Ubuntu or Debian).
2. Download the `AltHistory-*.jar` file from the
   [launcher folder](https://github.com/jproj3cts/alt-history-pack/tree/main/launcher).
3. Run it: `java -jar AltHistory-0.3.4.jar` (use the name of the file you downloaded).

It keeps itself and the mods up to date from then on, like the Windows version. To join or
host over Steam, have Steam running and signed in first. Steam installed from Valve or your
distro's packages works best; the Flatpak or Snap version may not be found. Without Steam,
use Direct connect. Only 64-bit x86 Linux is supported.

## For the maintainer

Published automatically from the Alt-History project. The launcher reads `pack.toml`
and `launcher/latest.json` from this repo on every start. Don't edit by hand.
