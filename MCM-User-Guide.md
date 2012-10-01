### Version 1.0

# I. Introduction
The Mod Configuration Menu (MCM) originally was a general-purpose control panel created by Pelinor for Fallout: New Vegas. The SkyUI team took up the task to port the concept to Skyrim.

This guide is aimed at modders that want to learn how to add custom config menus to the control panel included with SkyUI since version 3.0.

# II. Quick Tour

# III. API Reference
## Properties
### `string property ModName auto`
The name of your mod as it appears in the list on the left side of the control panel.  
_(Usage)_  
Set this in script properties panel in the Creation Kit.

### `string[] property Pages auto`
The names of your sub-pages that appear after your mod has been selected.  
_(Usage)_  
Set these in the script properties in the Creation Kit.

### `string property CurrentPage auto hidden`
Holds the name of the page that's currently active. **Do not modify this manually!**  
_(Usage)_  
Use this to get the active page name in events that aren't passed the page name as an argument.

## Events
### `event OnConfigRegister()`
Called when the config menu registered successfully.

### `event OnPageReset(string a_page)`
Called when a new page is selected, including the initial empty page.

### `event OnOptionHighlight(int a_option)`
Called when highlighting an option.

### `event OnOptionDefault(int a_option)`
Called when resetting an option to its default value.

### `event OnOptionSelect(int a_option)`
Called when a non-interactive option has been selected.

### `event OnOptionSliderOpen(int a_option)`
Called when a slider option has been selected.

### `event OnOptionSliderAccept(int a_option, float a_value)`
Called when a new slider value has been accepted.

### `event OnOptionMenuOpen(int a_option)`
Called when a menu option has been selected.

### `event OnOptionMenuAccept(int a_option, int a_index)`
Called when a menu entry has been accepted.

### `event OnOptionColorOpen(int a_option)`
Called when a color option has been selected.

### `event OnOptionColorAccept(int a_option, int a_color)`
Called when a new color has been accepted.

### `event OnOptionKeyMapChange(int a_option, int a_keyCode)`
Called when a key has been remapped.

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