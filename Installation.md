# Installation

## Stores
You can get Cosmic Comics from Github of course, but you can also get it from the Microsoft Store (Windows), the SnapCraft store (Linux), and the Flathub store (Linux).

<a href="https://www.microsoft.com/store/apps/9NFN9CG8TGP7?cid=storebadge&ocid=badge" ><img src="https://developer.microsoft.com/store/badges/images/English_get-it-from-MS.png" alt='English badge' width="284" height="auto" /></a>

<a href="https://snapcraft.io/cosmiccomics">
  <img alt="Get it from the Snap Store" src="https://snapcraft.io/static/images/badges/en/snap-store-black.svg"  width="284"; height"auto"/>
</a>

## GitHub

1. Download the installer for your operating system and architecture under the [Release](https://github.com/Nytuo/CosmicComics/releases) section of GitHub.<br>
2. Install the application by opening the installer.<br>
3. Open the application like any other.<br>
4. At launch the app will ask you to download some (optional) dependencies like :
   - PDFium - for PDF support
   - A custom AI model - Runs locally for the guided reading (Smart Panel), this is for manga and comics only.

## MacOS Troubleshooting
### Launching on MacOS
Since I do not posses a Apple Developper Account, the app is not signed, therefore you may need to allow it in System Preferences > Security & Privacy > General and / or if macos tells you the app is damaged and cannot be opened, open a terminal and run:
```bash
xattr -d com.apple.quarantine /Applications/CosmicComics.app
```