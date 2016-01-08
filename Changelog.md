###v0.3.4b

Features
- New Window on startup that asks for a project path.

Fixes
- Windows Path issues. Now prefixes Windows directory paths with '//?/' in order to support paths longer that 255 characters.


###v0.3.2b
- Fixed a bug with exporting due to a timestamp issues on some platforms.

###v0.3.1b
- Fixed a bug with loading the compression slider
- Fixed a bug with loading images
- Fixed the overall path bug that tried to combine the project path with the absolute path

###v0.3.0b
- Fixed a bug that stopped compressing from working
- Added ability to add scripts (python, bash, or bat) that will execute after exports
- A few minor bug fixes

###v0.2.9b
- Fixed a bug that causes the command line version of Web2Exe not to export anything
- Fixed some exporting issues with the cmd version.

###v0.2.8b
- Fixed a bug that caused grayed out fields when icons were misplaced upon opening a project

###v0.2.7b
- Added ability for exporting Mac apps to use uncompressed folders

###v0.2.6b
- Fixed issue with not treating trust anchors as a list

###v0.2.5b (Windows Only)
- Hopefully fixed windows 10 issues
- Added ability to specify a url to resources

###v0.2.4b
- Added persistent user data so that the installer works properly for Windows

###v0.2.3b
- Unicode Support!
- Fixed a bug that was causing certian builds to bring up the nwjs default window
- Fixed a bug with OS X menus not updating previous projects
- .desktop file generation for linux builds

###v0.2.2b
- Fixed a few bugs with image loading
- Added icns viewing support when adding OS X icons.

###v0.2.1b
- UPX Compression to executables
- UI rework for future additions
- Open project moved to file menu
- Output folder moved to export options
- Recent files can be viewed in the file menu

###v0.2.0b
- Kiosk mode + emulation
- Project name separate from manifest name
- Better error detection (per field)
- Info.plist is updated to reflect app name and version
- Bug fixes!

###v0.1.17b
- Support for nwjs 0.12.0!! 

###v0.1.16b
- Fixed an issue with copying files on windows

v0.1.15b
- Fixed some issues with copying external files

###v0.1.12b
- Added new options that were requested and made the window wider to accommodate.

###v0.1.11b
- fixed a bug that overwrote the index.html path if it was not in the root directory

###v0.1.10b
- added the ability to specify an icon for both mac and windows export applications

###v0.1.9b
- made UI more compact for small screens
- fixed Mac issue with not loading! Yay!

###v0.1.8b
- added an "Open to export folder" button that makes things a little easier to navigate to.
- attempted to fix Mac OS X issues with crashing

###v0.1.7b
- added better download management so there is no redownloading things. Also a bunch of bugs were fixed up.

###v0.1.6b

- added the ability to get newer NodeWebkit versions automatically from the changelog of node-webkit. Also fixed compatibility with 0.10.X.

###v0.1.4b

- fixed an issue where index.html would be found with absolute path, which would cause a "require not found" error

###v0.1.3b

- Added the ability to choose node-webkit versions if 0.9.2 is not what you want*
- Modified the UI slightly for people with smaller monitors
- Added a force-download option to overwrite files

*Note: If you have already downloaded, say, 0.9.2 of webkit, then you select 0.8.5, you will have to select "Force download" in order to update the files properly. I'm not sure how to reliably/efficiently detect and store multiple versions of the node-webkit files.

###v0.1.2b

- Fixed an issue with icon copying
- Fixed a bug that overwrote existing package.json files.