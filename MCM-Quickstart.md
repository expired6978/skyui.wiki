### Version 1.0

## Introduction
The Mod Configuration Menu (MCM) originally is a general-purpose control panel for Fallout: New Vegas created by Pelinor . We took up the task to port the concept to Skyrim and implemented it as the SkyUI control panel.

This guide will give you a quick overview of all necessary steps to add your own config menu. Once you're familiar with the basic concepts, you should have no trouble picking up the rest from looking at the examples we provide, or just taking a look at the full API reference.

For the rest of this guide, we assume that you're familiar with Papyrus. If that's not the case, you should probably head over to the Creation Kit Wiki and do some reading there.

## Creating a new Config Menu
A config menu is controlled by a Papyrus script. If you want a global script that's not attached to any particular actor or object in the game world, the common method is to use a quest script. Such a quest script has to be attached to an actual quest that has the sole purpose of binding the script. It doesn't do anything quests would normally do.

All config menus have to extend SKI_ConfigBase, which is a script provided by us.

Consequently, to create a new config menu for your mod, you have to
1. Create a script that will control your config menu.
* create a quest and attach your script to it.

The simplest

