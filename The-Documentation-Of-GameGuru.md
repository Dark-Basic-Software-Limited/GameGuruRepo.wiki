# Introduction

GameGuru has a basic user manual built into the software and can be found by clicking the Help menu from the IDE and selecting Read User Manual. This manual will guide you through the basics of using the software and creating a very simple game. Only after using the software for some short time will you start to ask questions that may not have immediately apparent answers, and when this happens, the GameGuru forum is a great place to get those answers. In addition to the fountain of knowledge that is the forums ([https://forum.game-guru.com/](https://forum.game-guru.com/)) and it's amazingly helpful community, we have additional resources to help you listed in the next section. Even so, you may still have questions, and so we have created this supplementary documentation Wiki to collect and categorize information that is deemed popular and frequently sought.

# Current GameGuru Help Resources

## Twitch Broadcast Help

We have created a series of Twitch broadcasts which covered a wide range of topics for GameGuru, and you can find them all here at [https://www.game-guru.com/live-streams](https://www.game-guru.com/live-streams). We've cherry-picked some of the more useful ones for you to try:

* Broadcast #4: Using Character Creator in Game Guru ([https://www.youtube.com/watch?v=fYDnnMHko0k](https://www.youtube.com/watch?v=fYDnnMHko0k)) 
* Broadcast #7: Getting your own 3D Models Into GameGuru ([https://www.youtube.com/watch?v=g81EfiWibSs](https://www.youtube.com/watch?v=g81EfiWibSs)) 
* Broadcast #8: How to customize the menu screens ([https://www.youtube.com/watch?v=T8rOhDTQaOI](https://www.youtube.com/watch?v=T8rOhDTQaOI)) 
* Broadcast #11: AI Scripting walkthrough ([https://www.youtube.com/watch?v=U8xMLVq1ADE](https://www.youtube.com/watch?v=U8xMLVq1ADE)) 
* Broadcast #12: Cut / intro scenes ([https://www.youtube.com/watch?v=fXuoTIOWcV8](https://www.youtube.com/watch?v=fXuoTIOWcV8)) 
* Broadcast #13: Third Person Controls and Scaling ([https://www.youtube.com/watch?v=J57atVb5YNg](https://www.youtube.com/watch?v=J57atVb5YNg)) 
* Broadcast #15 : Making A Character Quest ([https://www.youtube.com/watch?v=FePcAt9NgZE](https://www.youtube.com/watch?v=FePcAt9NgZE)) 
* Broadcast #18 : How To Make A Cave Game ([https://www.youtube.com/watch?v=bYgStQGBIEg](https://www.youtube.com/watch?v=bYgStQGBIEg)) 
* Broadcast #20 : An Introduction to HUD Graphics ([https://www.youtube.com/watch?v=bg7RG1sRY_A](https://www.youtube.com/watch?v=bg7RG1sRY_A)) 
* Broadcast #22 : All About Playing Sounds ([https://www.youtube.com/watch?v=xP0sL4GTxZ0](https://www.youtube.com/watch?v=xP0sL4GTxZ0)) 
* Broadcast #26 : Making Interactive In-game Menus ([https://www.youtube.com/watch?v=T41vERR29Zw](https://www.youtube.com/watch?v=T41vERR29Zw)) 
* Broadcast #29 : Learn About the Dynamic Music System ([https://www.youtube.com/watch?v=Yr3ZqN-OpcE](https://www.youtube.com/watch?v=Yr3ZqN-OpcE)) 
* Broadcast 33: "lil car" game PART ONE ([https://www.youtube.com/watch?v=KhHepGg9PL0](https://www.youtube.com/watch?v=KhHepGg9PL0)) 
* Broadcast #33: "lil car" game PART TWO ([https://www.youtube.com/watch?v=CC50B4jaP4Y](https://www.youtube.com/watch?v=CC50B4jaP4Y)) 
* Broadcast #36 : Player And Entity Health Types ([https://www.youtube.com/watch?v=jJmjugyY0dY](https://www.youtube.com/watch?v=jJmjugyY0dY)) 
* Broadcast #38 : A Closer Look At Editing ([https://www.youtube.com/watch?v=lOQOhuG51qg](https://www.youtube.com/watch?v=lOQOhuG51qg)) 
* Broadcast #42 : Create a quest and quest giver level ([https://www.youtube.com/watch?v=JS4u5dhs14A](https://www.youtube.com/watch?v=JS4u5dhs14A)) 

## Doc Files Help

In addition to the video help, which becomes a little time consuming, we have some highly condensed documentation for the more advanced users who want to get very close to the engine. You will find these documents in the installation of GameGuru under the folder 'GameGuru\Docs'. Amongst them, you will find:

Building Editor Guide.pdf - A guide to using the Building Editor (Builder) that creates simple structures
How To Convert An Old Isaac Newton.txt - A quick step by step on how to convert old FPSC characters to GameGuru
Importing models into GameGuru.docx - A guide written by an artist on how to import models manually
Scripting With LUA.pdf - A simple introduction to getting started with LUA scripting for GameGuru
Terrain Palette.pdf - A guide to the texture usage of the 16 slot terrain texture painter
The Music System.pdf - A simple guide to using the dynamic music system built into GameGuru

## Full LUA Scripting Steam Guide

Based on the original guide by Joel Segal, this guide is hosted on the Steam Guides for GameGuru and is a pretty exhaustive tour of the scripting system and how to use it.  You can find it using this [link](https://steamcommunity.com/sharedfiles/filedetails/?id=398177770). In addition to this guide, for information on specific LUA commands and what they do, the most up to date source is the global.lua file which you can find in the GameGuru installation under the folder 'GameGuru\Files\scriptbank'. This file contains all the master globals for the GameGuru system at the top, common functions in the middle and a complete list of internal commands at the bottom.

# Additional Help by Category

## Minimum and Recommended System Specifications

MINIMUM:
OS: 7, 8, 10
Processor: Intel Dual-Core 2GHz or AMD Dual-Core 2GHz
Memory: 2 GB SYSTEM RAM
Graphics: NVIDIA GeForce 400 series or AMD Radeon HD 6000 series, 2GB Video Card (Minimum Shader Model 5.0)
DirectX: Version 11
Storage: 15 GB available space
Sound Card: DirectX Compatible Sound Card with latest drivers

RECOMMENDED:
OS: 7, 8, 10 - (64 Bit)
Processor: Intel Quad-Core (i5 2300) or AMD Octo-Core (FX 8150)
Memory: 4 GB RAM
Graphics: NVIDIA GeForce 660Ti or greater, AMD Radeon HD 7950 or greater, 2GB Video Card (Minimum Shader Model 5.0)
DirectX: Version 11
Network: Broadband Internet connection
Storage: 25 GB available space
Sound Card: DirectX Compatible Sound Card with latest drivers

## Shaders and Lighting

**Illumination Maps** - When viewing your illumination maps under the PBR rendering system, they are naturally reduced in intensity given the real-world physical characteristics applied to the surface of geometry to conform to the requirements of a Physically Based Rendering system. That said, if you really do want your illumination map texture information to shine through, you can edit the settings.fx file in 'GameGuru\Files\effectbank\reloaded' and remove the comment symbols (//) from the line //#define BOOSTILLUM to give them a large boost.

# More Help

Of course, having exhausted the above help, you are always welcome to contact us directly through our Support system which you can find by clicking the green question mark that floats on the main GameGuru website.  We also actively respond to your questions posted via [Facebook](https://www.facebook.com/pcgameguru/) and [YouTube](https://www.youtube.com/channel/UC1q1e3Q9IKMk4nDlAGb_5Jg) if those are your preferred social channels, and as always we are eager to learn how we can help you more, so if you have any ideas please let us know.

# Common Errors and Solutions

*Runtime Error 3002 (loading_main)* - This will occur if you have included an entity in your level, and then saved a standalone executable containing this level, but the entity required more files than was copied over to the standalone. If you see this bug with stock media, report the entity that causes it, and in the meantime you can manually copy ALL the files associated with this entity to the standalone in the correct relative folder and this error no longer shows.
