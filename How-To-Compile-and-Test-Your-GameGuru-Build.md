**Overview and Prerequisites**

GameGuru Dev Kit requires a Windows PC (7 or above) with a dedicated graphics card (DX11 2GB) and sufficient storage (ideally SSD) and at least 4GB of system memory. It also requires a Steam account with access to the latest release version of GameGuru on Steam.  The computer will need to be connected to the internet for access to the online repositories and submissions.

In addition, the following free software is required:

* Visual Studio Community Edition 2015
* DirectX SDK (June 2010) Installed
* Windows Kits 8.0, 8.1 and 10.0 SDK Installed
* Autodesk FBX SDK 2016.1.2 Installed
* SourceTree for GitHub Client (uses Git LFS) 
* Ensure the above items have been installed on your system before you start the downloading of the repositories in the Installations section. 

**Installation**

From a fresh install of Windows (Windows 7 will need the latest service pack installed), you can proceed to set up the system for regular Steam gaming, which means installing the Steam client and downloading and running GameGuru, which will install some dependencies automatically (such as Win32 and DirectX runtime dependencies).  Once the above prerequisites have also been installed, you can proceed to clone this GitHub repository (use the F:\GameGuruRepo if possible):

_GameGuruRepo = https://github.com/LeeBamberTGC/GameGuruRepo_

You will require collaborator access to be able to change the above repository, which you can get by emailing the owner of the GitHub account (lee@thegamecreators.com) having first created your own GitHub account and created an account username. If you are a freelancer, send this username to the above email address to get collaborator access permissions.

Once you have been invited and have accepted access to the repository, you can click the green CLONE button to obtain the URL required by the GitHub client tool of your choice (SourceTree is a good GitHub client IDE) which makes the administration of pulling and pushing commits to the repository much easier.

With the installation of the repository completed as described above, you should have a directory structure that looks similar to this:

_F:\GameGuruRepo\_

_GameGuru_

_GameGuru Core_

_GameGuru IDE_

_Internal Docs_

Drive F is chosen as it allows you to configure an SSD drive letter dedicated to fast compiling and allows projects that may contain absolute paths for debugging purposes to continue to work even if another user has not restored use of absolute paths back to relate.

**Compiling and Testing**

Before you proceed to compile, you need to make some manual changes to the files you checked out (to get around the issue of SourceTree hiding BIN, DEBUG and RELEASE folders). Navigate to the following folders and rename them by removing the '(renameinsteadofbuild)' portion of the folder name. This means you do not have to compile the LIBs manually:

1. `GameGuruRepo\GameGuru Core\SDK\DirectXTex\DirectXTex\Bin(renameinsteadofbuild)`
2. `GameGuruRepo\GameGuru Core\SDK\DirectXTex\DirectXTex\Bin\Desktop_2015\Win32\Debug(renameinsteadofbuild)`
3. `GameGuruRepo\GameGuru Core\SDK\DirectXTex\DirectXTex\Bin\Desktop_2015\Win32\Release(renameinsteadofbuild)`

With the above dev kit folder created, you can proceed to perform the following tasks:

Compiling Guru-MapEditor.exe (found in the root GameGuruRepo\GameGuru folder):
* Open GameGuru.sln via Visual Studio (from GameGuruRepo\GameGuru Core folder)
* Ensure the RELEASE profile is selected in Solution Configurations
* Right-click Guru-MapEditor and select REBUILD
* All associated LIBs will be compiled, then the Guru-MapEditor.exe will be compiled and created

Compiling Guru-Lightmapper.exe (found in the root GameGuruRepo\GameGuru folder):
* Open GameGuru.sln via Visual Studio (from GameGuruRepo\GameGuru Core folder)
* Ensure the RELEASE profile is selected in Solution Configurations
* Right-click Guru-Lightmapper and select REBUILD
* All associated LIBs will be compiled, then the Guru-Lightmapper.exe will be compiled and created
* Compiling GameGuru.exe (found in the root GameGuruRepo\GameGuru folder)

Open GameGuru IDE.sln via Visual Studio (from GameGuruRepo\GameGuru IDE folder):
* Ensure the RELEASE profile is selected in Solution Configurations
* Right-click GameGuru and select REBUILD
* The IDE element GameGuru.exe will be created in the root folder (as above)

Testing the GameGuru Dev Build (found in the root GameGuruRepo\GameGuru folder):
* Double-click GameGuru.exe in the root folder and wait for the IDE to finish booting
* Drop in any static entity from the library then press Test Game
* When in Test Game, press F2 to cause the lightmapping process to start
* If the entity has been lightmapped, the main software executables are functioning normally

**More Media**

For existing GameGuru users, you will notice that the repository is lacking most of the entities from the library. To restore them, simply copy them from your Steam installation. For freelancers, make sure you don't check these files into the repository unless they have been fixed or improved.  The cleanest option is to create a copy of the GameGuru folder outside of the repository local copy for media and level testing.

**Permitted Usage**

It should be made clear that this is NOT an open source project and all material is copyright The Game Creators, and any work submitted to the repository is automatically given over to TGC to use for any purpose and all I.P and copyright transferred over to TGC. You may use this repository to help improve GameGuru, to work on freelance contracts from TGC and also to modify and improve GameGuru for your own game. It is expressly forbidden to use this source code to create any kind of maker product (i.e. game maker, app maker, level maker). If there are any doubts about the usage rights, you can contact us directly at lee@thegamecreators.com

**Reporting Issues**

This repository is very new and there will be many issues to resolve before it runs smoothly. Please report issues directly to Lee at lee@thegamecreators.com (while this notice is in effect) so we can resolve them quickly.