# Installation

You can get Cosmic Comics from Github of course, but you can also get it from the Microsoft Store (Windows), the SnapCraft store (Linux), and the Flathub store (Linux). These versions use Electron.

If you want PDF support, you will need to install both [ImageMagick](https://imagemagick.org/script/download.php) and its dependency [GhostScript](https://ghostscript.com/releases/gsdnld.html).

## Stores

<a href="https://www.microsoft.com/store/apps/9NFN9CG8TGP7?cid=storebadge&ocid=badge" ><img src="https://developer.microsoft.com/store/badges/images/English_get-it-from-MS.png" alt='English badge' width="284" height="auto" /></a>

<a href="https://snapcraft.io/cosmiccomics">
  <img alt="Get it from the Snap Store" src="https://snapcraft.io/static/images/badges/en/snap-store-black.svg"  width="284"; height"auto"/>
</a>

## Electron
*I’m just a simple man, trying to make my way into the universe.*

Installation difficulty: 😴

The Electron version is recommended for most people.<br>
You get a dedicated view instead of your browser.
The server is attached to the program, so the server close when you close the window.
#### Steps to install the electron version :
1. Download the installer for your operating system and architecture under the 'Release' section of GitHub.<br>
2. Install the application by opening the installer.<br>
3. Open the application like any other.<br>

## Script
*This is where the fun begins.*

Installing difficulty: 🙂

This option could afraid some people.
This will install only the server (and needed dependencies), you will just need a browser.

### Steps to install the script version (Windows):
1. Download the script from the GitHub repository. (script_win.ps1)<br>
2. Create a directory where you want to install the application.<br>
3. Put the script into it.<br>
Right-click on the script and select 'Run with PowerShell'. If you get a warning type 'y'<br>
Or, Open a PowerShell Terminal in this directory. (Right-click or SHIFT+Right-click > open PowerShell window here)<br>
Run the script.
`./script_win.ps1`
4. When prompted for the beta version, you must say 'no' until you want to get the latest features but stuff may break.
5. If you say 'yes' when asked for the portable version, the data of the application will be in the same directory as the script.<br>If not the server will create a directory under the user's AppData folder.<br>
6. The server launches automatically when all it's done<br>

Creating a shortcut is very recommended.
### Creating a shortcut (Windows):
1. Where you want to create the shortcut, right-click and select 'New' > 'Shortcut'.<br>
2. In the popup, type `powershell.exe -noexit -ExecutionPolicy Bypass -File <location_to_script_win.ps1>` in the box. Where <location_to_script_win.ps1> is the location of the script (absolute path).<br>
3. Click 'Next', name the shortcut, and click 'Finish'.<br>
4. You can change the icon, and color of the terminal under 'Properties'.<br>
Note that you will need to launch the script each time you want to launch the server.
If you want to close the server press CTRL+C in the terminal or close the window.

### Steps to install the script version (Linux):
1. Update your package manager (apt-get update / pacman -Suy / equivalent).<br>
2. Download the script from the GitHub repository. (script_linux.sh)<br>
3. Create a directory where you want to install the application.<br>
4. Put the script into it.<br>
5. Open a Terminal in this directory.<br>
6. Run the script. You may need to allow the execution with `chmod a+x ./script_linux.sh`<br>
7. When prompted for the beta version say 'no' until you want to get the latest features but stuff may break.<br>
8. The server launches automatically when all it's done<br>

## Cloning
*UNLIMITED POWER!!*

Installing difficulty: 😭

Wow, you must be a developer to go this far...<br/>
### pre-requisite
- Git
- Node.js
- NPM (included in Node.js for Windows)
- Python (for compiling some Node.js modules)
- Visual Studio Build Tools (for compiling some Node.js modules) (for windows)
- make (for Linux)
- Build-essential (for ubuntu)
- dev tools (for arch-based distros)
- A terminal
- A browser
 
Assuming you have all the prerequisites installed, clone the repository in a new directory with Git:<br/>
`git clone https://github.com/Nytuo/Cosmic-Comics.git`

Then install the dependencies with 
`npm install --production`.<br/>
Then run the app with `node server.js`.<br/>
You will have access to all the features of the app, directly in your browser.