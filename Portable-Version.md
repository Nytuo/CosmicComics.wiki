# Portable Version

> [!NOTE]  
> In portable mode, the data folder will be placed in the app's parent folder.

Download a setup version depending on your architecture and operating system. Make the install location be the folder you want it in, it will create a CosmicComics folder in the location selected containing the uninstaller (can be safely deleted) and the main executable.
In order to have a Portable version, you will need to create a text file named "portable.txt" alongside the executable.
At first launch, the new CosmicData folder will be created in the parent folder.

- CosmicComicsWrapper (select this folder on the installer)
   - CosmicComics (created by the installer)
      - CosmicComics.exe
      - Portable.txt
   - CosmicData (created by CosmicComics in portable mode)

## Updating
While the app has built-in updater, it will install system-wide, we recommend you to download the latest version out of GitHub like the installation and update manually by selecting the wrapper folder again.
Make sure to save/not remove the CosmicData folder.

## Deleting
Delete the folder