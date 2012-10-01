### Version 1.0

# I. Introduction
The Mod Configuration Menu (MCM) originally was a general-purpose control panel created by Pelinor for Fallout: New Vegas. The SkyUI team took up to task to port the concept to Skyrim.

This guide is aimed at modders that want to learn how to add custom config menus to the control panel included with SkyUI since version 3.0.

# II. Quick Tour

# III. API Reference
### `event OnConfigRegister()`
### `event OnPageReset(string a_page)`
### `event OnOptionHighlight(int a_option)`
### `event OnOptionDefault(int a_option)`
### `event OnOptionSelect(int a_option)`
### `event OnOptionSliderOpen(int a_option)`
### `event OnOptionSliderAccept(int a_option, float a_value)`
### `event OnOptionMenuOpen(int a_option)`
### `event OnOptionMenuAccept(int a_option, int a_index)`
### `event OnOptionColorOpen(int a_option)`
### `event OnOptionColorAccept(int a_option, int a_color)`
### `event OnOptionKeyMapChange(int a_option, int a_keyCode)`