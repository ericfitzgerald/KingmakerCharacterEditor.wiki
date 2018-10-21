# Welcome to the **KingmakerCharacterEditor** wiki!

See the [Release Pages](https://github.com/ericfitzgerald/KingmakerCharacterEditor/releases)
![Releases](https://i.imgur.com/sPPVILl.png)

If you want changes to master you will need to "Build" it yourself.

## Windows instructions for building for Newb's

`Yes, you have to compile it yourself.
Download the newest code via clone/download zip. Unzip.
![download master](https://i.imgur.com/n0oAuWu.png)
Download nodejs from https://nodejs.org/en/ and install it.
Run nodejs command prompt as administrator (!). Don't use the node.exe in the program folder. Instead, type cmd in your start menu/start screen (depending on win version), then it should pop up. right click, run as admin.

There should be a console active. Use "cd.." and "cd" to where you unzipped the new code. Unless you changed the name, the folder should be called kingmakercharactereditor-master. Cd into that. Cd into the subfolder with the identical name. (Or skip that step by taking the files our of the subfolder into the main folder. There isn't anything else inside it). You can always type "dir" to see whats in the currently active folder.



Now, type "npm install". If you did everything right, this should start a process of extracting quite a bit of things and also some downloads from github, so you need internet connection. If you get an early failure notie, you did something wrong. Probably you didn't run as admin (everything connected to "access/process denied") or you are in the wrong folder ("package.json there is no such file etc.").

Even with a correct install you will probably get some warnings, which shouldn't matter. 

When the installation is finished, type npm run build to start the editor.

Whenever you want to run it again afterwards, you don't have to install again, but you still have to access it via console, maneuvering to the right location, type npm run build. `

[#23 thanks MischaZe](https://github.com/ericfitzgerald/KingmakerCharacterEditor/issues/23)

## Build Instructions for Mac (by Others)
## Build Instructions for Linux (by Others)