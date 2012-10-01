### Version 1.0

# I. Introduction
The Mod Configuration Menu (MCM) originally was a general-purpose control panel created by Pelinor for Fallout: New Vegas. The SkyUI team took up to task to port the concept to Skyrim.

This guide is aimed at modders that want to learn how to add custom config menus to the control panel included with SkyUI since version 3.0.

# II. Quick Tour

# III. API Reference
## Properties
### `string property ModName auto`
### `string[] property Pages auto`
### `string property CurrentPage auto hidden`

## Events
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

## Functions
### `function SetTitleText(string a_text)`
### `function SetInfoText(string a_text)`
### `function SetCursorPosition(int a_position)`
### `function SetCursorFillMode(int a_fillMode)`

### `int function AddEmptyOption()`
### `int function AddHeaderOption(string a_text)`
### `int function AddTextOption(string a_text, string a_value)`
### `int function AddToggleOption(string a_text, bool a_checked)`
### `int function AddSliderOption(string a_text, float a_value, string a_formatString = "")`
### `int function AddMenuOption(string a_text, string a_value)`
### `int function AddColorOption(string a_text, int a_color)`
### `int function AddKeyMapOption(string a_text, int a_keyCode)`

### `function LoadCustomContent(string a_source, float a_x = 0.0, float a_y = 0.0)`
### `function UnloadCustomContent()`

### `function SetTextOptionValue(int a_option, string a_value)`
### `function SetToggleOptionValue(int a_option, bool a_checked)`
### `function SetSliderOptionValue(int a_option, float a_value, string a_formatString = "")`
### `function SetMenuOptionValue(int a_option, string a_value)`
### `function SetColorOptionValue(int a_option, int a_color)`
### `function SetKeyMapOptionValue(int a_option, int a_keyCode)`

### `function SetSliderDialogStartValue(float a_value)`
### `function SetSliderDialogDefaultValue(float a_value)`
### `function SetSliderDialogMinValue(float a_value)`
### `function SetSliderDialogMaxValue(float a_value)`
### `function SetSliderDialogInterval(float a_value)`

### `function SetMenuDialogStartIndex(int a_value)`
### `function SetMenuDialogDefaultIndex(int a_value)`
### `function SetMenuDialogOptions(string[] a_options)`

### `function SetColorDialogStartColor(int a_color)`
### `function SetColorDialogDefaultColor(int a_color)`