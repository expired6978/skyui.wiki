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

### `event OnPageReset(string page)`
Called when a new page is selected, including the initial empty page.

### `event OnOptionHighlight(int option)`
Called when highlighting an option.

### `event OnOptionDefault(int option)`
Called when resetting an option to its default value.

### `event OnOptionSelect(int option)`
Called when a non-interactive option has been selected.

### `event OnOptionSliderOpen(int option)`
Called when a slider option has been selected.

### `event OnOptionSliderAccept(int option, float value)`
Called when a new slider value has been accepted.

### `event OnOptionMenuOpen(int option)`
Called when a menu option has been selected.

### `event OnOptionMenuAccept(int option, int index)`
Called when a menu entry has been accepted.

### `event OnOptionColorOpen(int option)`
Called when a color option has been selected.

### `event OnOptionColorAccept(int option, int color)`
Called when a new color has been accepted.

### `event OnOptionKeyMapChange(int option, int keyCode)`
Called when a key has been remapped.

## Functions
### `function SetTitleText(string text)`
Sets the title text of the control panel.  
If the title isn't set with this function, it defaults to the name of the current page, or the mod name if no pages are defined.  

### `function SetInfoText(string text)`
(_Context_)  
OnOptionHighlight

### `function SetCursorPosition(int position)`
(_Context_)  
OnPageReset

### `function SetCursorFillMode(int fillMode)`
(_Context_)  
OnPageReset

### `int function AddEmptyOption()`
(_Context_)  
OnPageReset

### `int function AddHeaderOption(string text, int flags = 0)`
(_Context_)  
OnPageReset

### `int function AddTextOption(string text, string value, int flags = 0)`
(_Context_)  
OnPageReset

### `int function AddToggleOption(string text, bool checked, int flags = 0)`
(_Context_)  
OnPageReset

### `int function AddSliderOption(string text, float value, string formatString = "", int flags = 0)`
(_Context_)  
OnPageReset

### `int function AddMenuOption(string text, string value, int flags = 0)`
(_Context_)  
OnPageReset

### `int function AddColorOption(string text, int color, int flags = 0)`
(_Context_)  
OnPageReset

### `int function AddKeyMapOption(string text, int keyCode, int flags = 0)`
(_Context_)  
OnPageReset

### `function LoadCustomContent(string source, float x = 0.0, float y = 0.0)`
(_Context_)  
OnPageReset

### `function UnloadCustomContent()`
(_Context_)  
OnPageReset


### `function SetTextOptionValue(int option, string value, bool noUpdate = false)`
(_Context_)  
OnOptionSelect, OnOptionDefault

### `function SetToggleOptionValue(int option, bool checked, bool noUpdate = false)`
(_Context_)  
OnOptionSelect, OnOptionDefault

### `function SetSliderOptionValue(int option, float value, string formatString = "", bool noUpdate = false)`
(_Context_)  
OnOptionSliderAccept, OnOptionDefault

### `function SetMenuOptionValue(int option, string value, bool noUpdate = false)`
(_Context_)  
OnOptionMenuAccept, OnOptionDefault

### `function SetColorOptionValue(int option, int color, bool noUpdate = false)`
(_Context_)  
OnOptionColorAccept, OnOptionDefault

### `function SetKeyMapOptionValue(int option, int keyCode, bool noUpdate = false)`
(_Context_)  
OnOptionKeyMapChange, OnOptionDefault

### `function SetOptionFlags(int option, int flags, bool noUpdate = false)`
(_Context_)  
OnOptionSelect, OnOptionSliderAccept, OnOptionMenuAccept, OnOptionColorAccept, OnOptionKeyMapChange, OnOptionDefault

### `function SetSliderDialogStartValue(float value)`
(_Context_)  
OnOptionSliderOpen

### `function SetSliderDialogDefaultValue(float value)`
(_Context_)  
OnOptionSliderOpen

### `function SetSliderDialogMinValue(float value)`
(_Context_)  
OnOptionSliderOpen

### `function SetSliderDialogMaxValue(float value)`
(_Context_)  
OnOptionSliderOpen

### `function SetSliderDialogInterval(float value)`
(_Context_)  
OnOptionSliderOpen

### `function SetMenuDialogStartIndex(int value)`
### `function SetMenuDialogDefaultIndex(int value)`
### `function SetMenuDialogOptions(string[] options)`

### `function SetColorDialogStartColor(int color)`
### `function SetColorDialogDefaultColor(int color)`