#Updating

This page will help you on updating Cosmic Comics

## Store
If you got Cosmic Comics from a third-party store (Microsoft Store, Snapcraft, flathub), the update process depends on them.

## Electron
Electron has 2 update systems.
The first one get the latest version of the "master" branch each time you launch Cosmic Comics. That's way you are always up to date.
The second one is for updating Electron itself, such as the modules, chromium version and Node. This second update is set to be downloaded and installed automatically by Electron (you may receive a notification about the update).

## Script
The script version will perform an auto update and get the latest version from the "master" branch.

## Cloning
You will have to manually perform a git fetch and git pull and, if modules are updated since the last time, a npm install/ npm rebuild.