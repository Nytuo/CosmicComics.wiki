# Installation

CosmicComics is divided in two parts : a server and a web interface. In most case you install both, but you can choose to just install server or web interface if you want to.

You can get Cosmic Comics from Github of course, but you can also get it from the Microsoft Store (Windows), the SnapCraft store (Linux), and the Flathub store (Linux). These versions use Electron.

If you want PDF support, you will need to install both [ImageMagick](https://imagemagick.org/script/download.php) and its dependency [GhostScript](https://ghostscript.com/releases/gsdnld.html).

## Stores (All in one)

<a href="https://www.microsoft.com/store/apps/9NFN9CG8TGP7?cid=storebadge&ocid=badge" ><img src="https://developer.microsoft.com/store/badges/images/English_get-it-from-MS.png" alt='English badge' width="284" height="auto" /></a>

<a href="https://snapcraft.io/cosmiccomics">
  <img alt="Get it from the Snap Store" src="https://snapcraft.io/static/images/badges/en/snap-store-black.svg"  width="284"; height"auto"/>
</a>

## Electron (All in one)
*I’m just a simple man, trying to make my way into the universe.*

Installation difficulty: 😴

The Electron version is recommended for most people.<br>
You get a dedicated view instead of your browser.
The server is attached to the program, so the server close when you close the window.
#### Steps to install the electron version :
1. Download the installer for your operating system and architecture under the 'Release' section of GitHub.<br>
2. Install the application by opening the installer.<br>
3. Open the application like any other.<br>

## Docker (Server only)
*I'm Docker, Server/Browser relations. And you are ?*

Installation difficulty: 

1. Install Docker and Docker Compose following these tutorials:
- https://docs.docker.com/compose/install/
- https://docs.docker.com/engine/install/

You can also use the Docker Desktop application but I will not cover it on this tutorial.

2. After installing Docker create a file somewhere (on it own folder) named docker-compose.yml and paste the following into it
```yml
version: "3.0"
services:    
  cosmiccomics:
    image: nytuo/cosmic_comics:2.0.0 #Modify the image with the latest version
    container_name: cosmiccomics
    command: npm run serv
    volumes:
      # Add here all the path of the folders you want to find on the Cosmic Comics's Docker server.
      - /path/to/library/on/pc:/path/to/library/on/docker
      - /path/to/config/on/pc:/home/node/.config/CosmicComics/CosmicData # This is the path to the config folder containing the profiles       and .env file.
      # Don't touch the following
      - .:/usr/app
      - /usr/app/node_modules
    ports:
      - 4696:4696 # Change the port by the one you wanted to use on your computer. The right port is the host one, the left one is the docker one (which needs to be exactly the one configured on Cosmic Comics)
    restart: unless-stopped
```

3. Run the following command in the folder you have created the docker-compose.yml
```bash
docker-compose up -d
```
Note: You may need to run it as root user on Linux.
4. The server is running, on your favorite browser just go to ```http://localhost:4696``` and voilà!
If you modified the ports on the docker-compose file adapt your URL port to it.
Make sure, on the first time setup, to enter the correct port (4696 by default or the docker port if you changed it). 
Unless your installation will be broken and you will need to delete the Docker container (```docker container rm cosmiccomics``` and rerun the ```docker-compose up -d``` command. (A solution to edit the configuration file exist but needs more commands)

## Script (deprecated)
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

### Prerequisite

- Git
- Node.js (18)
- NPM (included in Node.js for Windows)
- Python (for compiling some Node.js modules)
- Visual Studio Build Tools (for compiling some Node.js modules) (for windows)
- make (for Linux)
- Build-essential (for ubuntu)
- dev tools (for arch-based distros)
- A terminal
- A browser

### Steps

1. Clone the repo

   ```sh
   git clone https://github.com/Nytuo/CosmicComics
   ```
2. Install Node modules via NPM or YARN
   ```sh
   npm install
   ```
   or 
   ```sh
   yarn install
   ```
3. Launch the script to get the last version of the Back and Front End (BFE)
   ```sh
   npm run get-bfe
   ```
   or 
   ```sh
   yarn get-bfe
   ```
4. Relaunch the install of Node modules to get the Back-end ones
   ```sh
   npm install
   ```
   or 
   ```sh
   yarn install
   ```
5. a. Start electron with update the BFE at each launch
   ```sh
   npm run start
   ```
   or 
   ```sh
   yarn start
   ```
   b. Start electron without updating the BFE each time
   ```sh
   npm run no-update
   ```
   or 
   ```sh
   yarn no-update
   ```

6. The app will start the server and the interface in parallel.

For more info, please see the [contribution guidelines](https://github.com/Nytuo/CosmicComics/blob/master/docs/CONTRIBUTING.md)
