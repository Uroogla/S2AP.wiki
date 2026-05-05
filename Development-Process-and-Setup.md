This page covers details on how to contribute to the development of Spyro 2 for Archipelago, as well as technical details relevant to the development process.

# Spyro 2: Ripto's Rage - Technical Details
Spyro 2: Ripto's Rage is a 1999 game for the PSX.  At present, we support only the NTSC-U (North America) release of the game.  No hashes are checked, meaning the player may use a pre-patched version, provided that key memory addresses are maintained.  Common patches include the Spyro 2 Challenge Mod and the collectible shuffler.  As these both require the player to provide their own legal ROM, they are permissible within the Archipelago landscape, but issues caused by using them are not explicitly supported.

As a PSX game, Spyro 2 compiles down to MIPS assembly language for a [Little Endian](https://en.wikipedia.org/wiki/Endianness) architecture. A PSX specification can be found at https://static.grumpycoder.net/pixel/document.pdf, including use of registers and the MIPS instruction set.  https://en.wikibooks.org/wiki/MIPS_Assembly provides an introduction to MIPS, though note that the PSX implements a specific subset for its own architecture.

Some Spyro 2 code is loaded into memory for the duration of the playthrough.  This is generally core functionality.  Unlike Spyro 3, this is all safe to modify, providing it is done correctly.  Following this is memory that loosely corresponds to the save file, including progression flags, collectible counts, and individual bits or bytes for each collectible; much of the Archipelago memory work operates on this section.  Each level, as well as some menus and other scenes, have an "overlay", which is cycled into and out of the following memory blocks as appropriate.  This means that the same memory address can correspond to different lines of code in different levels; if the player saves via the menu, the same memory address can be used for a different purpose within the same level as well.  Finally is a block of memory for game objects (each traditionally called a "moby"), as well as the level itself.  Most of these addresses are static within a level, though a few are dynamic.  Each moby is represented by a struct (as the game was written in C).  These contain details like the type of moby, the position, and pointers to relevant data.

# Archipelago - Technical Details
A full summary of Archipelago and its technical details is beyond the scope of this document.  High level and getting started documentation can be found at https://github.com/ArchipelagoMW/Archipelago/tree/main/docs.

Archipelago requires Python, but does not run on 3.14 at the time of this documentation; 3.13 is the preferred version.  Some steps in the development process require functionality only provided if the developer builds Archipelago from source; you have the right version for development if you have a `Launcher.py` file rather than `ArchipelagoLauncher.exe`.

Spyro 2, like most games with Archipelago integrations, consists of an APWorld for seed generation and a client for playing the game.

## APWorld
An APWorld is written in Python to provide Archipelago with the items and locations (checks) the game provides, access rules to ensure a completable playthrough, and options that the player can specify.  This segment corresponds to the generation phase of a world.  Archipelago provides a set of base classes to be used or extended to ensure that every game follows the same protocols.  The most important ones are https://github.com/ArchipelagoMW/Archipelago/blob/main/BaseClasses.py and https://github.com/ArchipelagoMW/Archipelago/blob/main/worlds/AutoWorld.py.

A .apworld file is, fundamentally, a renamed .zip file, with the game's name as the root directory, and the relevant Python files one level in.  In addition to Python files providing these specifications, each APWorld contains a manifest file (`archipelago.json`) giving versioning information and developer credit among other data.  This manifest file will be mandatory as of Archipelago 0.7.0, and several user-supported tools, like the APWorld Manager, use it for versioning.  Building an APWorld with a manifest file requires placing the unzipped APWorld folder into Archipelago's `Worlds` folder, then using the launcher to Build APWorlds.  This populates the manifest file with additional data that should not be hardcoded.

Features that change the logic, add new checks, or give the players more options will modify the APWorld.  It is especially important to be careful when modifying items and locations.  Archipelago is reliant on the ID numbers of each item and location, more than the names.  This means that any action that changes these ID numbers in the APWorld will create incompatibilities with older clients.  This may be necessary, but it should always be undertaken with care to maximize version compatibility.]

Client implementations that are run through the Archipelago Launcher, such as Bizhawk client code, are also included in the .apworld. Spyro 2 contains an Bizhawk client, as well as a standalone one described later.

The APWorld also provides rules to create a patch file for the ROM, if needed.  Spyro 2 does not currently use patch files, though these are planned for the future.

## Client
Most games support a client, which sends messages to and receives messages from the AP server for an ongoing multiworld.  The client also typically handles interfacing with the game itself.  While the packets for engaging with the server are standardized, the remaining client specifications are much looser.  Most games extend the common client or Bizhawk client, but Spyro 2 uses a dual approach. Players may choose between a standalone C# client made to connect to Duckstation, and a Bizhawk client run through the Archipelago Launcher.  This allows both Windows and Linux support, with Duckstation working through Wine and Bizhawk natively.

The Duckstation client relies on 3 C# libraries:
- https://github.com/ArchipelagoMW/Archipelago.MultiClient.Net provides a framework for C# projects interacting with the Archipelago server.
- Archipelago.Core provides a wrapper around the multiclient while also providing a memory library for reading from and writing to arbitrary processes' memory addresses.  The main project can be found at https://github.com/ArsonAssassin/Archipelago.Core, though Spyro 2 currently uses a fork at https://github.com/Uroogla/Archipelago.Core/tree/1.3.0 (note the 1.3.0 branch specifically).  This may change in the future.
- https://github.com/ArsonAssassin/Archipelago.Core.AvaloniaGUI/tree/main provides the client UI functionality.

MultiClient and the Avalonia GUI are imported as nuget packages, while the specific fork of Core is added manually.

The Bizhawk client is based on the Ape Escape client, and is mostly a translation of the C# client to Python and the different structure expected there. The goal is to achieve and maintain parity between the two clients - any client-based changes must be made and tested in both places. Most users are on Duckstation.

# Development Setup
You will need S2AP and Archipelago.Core folders in the same directory, likely corresponding to your personal fork of S2AP and the 1.3.0 branch of Archipelago.Core.

Any Python editor will suffice for APWorld work.  Something with a linter is likely preferable, though there is no strict style guide used.  Imports from Archipelago functions will be labeled as undefined with the current setup. Unit tests are easier to run in Pycharm.

For the Duckstation client use Visual Studio, which must be run as an administrator for testing.
1. Open the S2AP project file, not the S2AP.Desktop one.
2. This should set up a "solution" with 3 projects (S2AP, S2AP.Desktop, and Archipelago.Core). The project has been set up to connect these as needed.
3. In the Solution Explorer, right click S2AP.Desktop and choose "Set as Startup Project".  This will make the executable run correctly when debugging.
4. When ready to test, click the play button that says S2AP.Desktop to open a debug client.
5. Deployment of an executable will typically be done by the project lead, but in case it's necessary, select S2AP.Desktop in the solution explorer, then choose the menu option Build > Publish Solution, and choose settings.  These are used for deployment:
<img width="750" height="226" alt="image" src="https://github.com/user-attachments/assets/235fb954-c24d-4c7a-9c4e-e283d275e4da" />

# Development Process
Spyro 2 Archipelago uses a versioned release system.  Bugs and feature requests are gathered at https://github.com/Uroogla/S2AP/issues, and then selected for the next version release (done via milestones).  Inclusion of an issue in a milestone is not a commitment to include it, but it signals what is being planned.  Each version has a branch in the main repository, which is merged into main on release.  This helps generate the release notes for each version.

Features should be tested as carefully as possible, although edge cases may get through.  Larger features may be tested in a public release candidate.

Merging into main repository is currently set to require code review, though there is no formal process in place for this yet.  Commits should have useful names that make the commit history easy to follow.

# Tools for Development
The following tools may be useful for development.
- [Duckstation](https://www.duckstation.org) - the Archipelago integration is built for Duckstation, so you will need this for testing.  Duckstation must be set to Interpreter mode, not Recompiled, for code changes made through the client to take effect.
  - Duckstation provides memory tools that allow seeing how memory values change.  This is an important tool for modding work, since it can isolate memory addresses used for different purposes.
- no$psx allows users to set watchpoints on memory to pause execution when a read or write is performed.  This shows relevant MIPS code around the read or write.
- [Fuzzer](https://github.com/Eijebong/Archipelago-fuzzer/tree/main) - This tool generates many seeds with random settings, logging failures during generation.  This is useful for identifying logic errors and categorize issues.  A very small error rate may be acceptable.
- [SpyroScope](https://github.com/FranklyGD/Spyro-Scope) - This tool allows you to identify the memory address of game objects on screen.  It is no longer actively supported and can crash, and the instructions to build from source are not completely accurate anymore, but this saves significant amounts of time when working with a moby.