### Version 1.0

# I. Introduction
The Mod Configuration Menu (MCM) originally was a general-purpose control panel created by Pelinor for Fallout: New Vegas. The SkyUI team took up the task to port the concept to Skyrim.

This guide is aimed at modders that want to learn how to add custom config menus to the control panel included with SkyUI since version 3.0.

# II. Quick Tour

# III. API Reference
## Properties
### `string ModName`
The name of your mod as it appears in the list on the left side of the control panel.  
_(Usage)_  
Set this in script properties panel in the Creation Kit, or in the script itself.

### `string[] Pages`
The names of your sub-pages that appear after your mod has been selected.  
_(Usage)_  
Set these in the script properties in the Creation Kit, or in the script itself.

### `string CurrentPage`
Holds the name of the page that's currently active. **Do not modify this manually!**  
_(Usage)_  
Use this to get the active page name in events that aren't passed the page name as an argument.

## Events
### `OnConfigRegister()`
Called when the config menu registered successfully.

### `OnPageReset(string page)`
Called when a new page is selected, including the initial empty page, in which case page is "".  
_(Usage)_  
Implement this event to add your options to the select page with the AddOption* functions. Each added option is assign an option ID (OID) that is unique for the current page.

### `OnOptionHighlight(int option)`
Called when highlighting an option.  
_(Usage)_  
Use SetInfoText to show information about the currently highlighted option.

### `OnOptionDefault(int option)`
Called when resetting an option to its default value.  
_(Usage)_  
Reset any internal state of the selected option to its default value, then use Set*OptionValue and SetOptionFlags to apply the changes to the active page.

### `OnOptionSelect(int option)`
Called when a non-interactive option has been selected.  
_(Usage)_  
Modify the internal state of the selected option, then use Set*OptionValue and SetOptionFlags to apply the changes to the active page.

### `OnOptionSliderOpen(int option)`
Called when a slider option has been selected.

### `OnOptionSliderAccept(int option, float value)`
Called when a new slider value has been accepted.  
_(Usage)_  
Modify the internal state of the selected option, then use Set*OptionValue and SetOptionFlags to apply the changes to the active page.

### `OnOptionMenuOpen(int option)`
Called when a menu option has been selected.

### `OnOptionMenuAccept(int option, int index)`
Called when a menu entry has been accepted.  
_(Usage)_  
Modify the internal state of the selected option, then use Set*OptionValue and SetOptionFlags to apply the changes to the active page.

### `OnOptionColorOpen(int option)`
Called when a color option has been selected.

### `OnOptionColorAccept(int option, int color)`
Called when a new color has been accepted.  
_(Usage)_  
Modify the internal state of the selected option, then use Set*OptionValue and SetOptionFlags to apply the changes to the active page.

### `OnOptionKeyMapChange(int option, int keyCode, string conflictControl = "", string conflictName = "")`
Called when a key has been remapped.  
_(Usage)_  
Modify the internal state of the selected option, then use Set*OptionValue and SetOptionFlags to apply the changes to the active page.  
It's up to you to decide what to do with the supplied conflictControl and conflictName arguments. Ei

## Functions
### `SetTitleText(string text)`
Sets the title text of the control panel.  
If the title isn't set with this function, it defaults to the name of the current page, or the mod name if no pages are defined.  

### `SetInfoText(string text)`
(_Context_)  
OnOptionHighlight

### `SetCursorPosition(int position)`
(_Context_)  
OnPageReset

### `SetCursorFillMode(int fillMode)`
(_Context_)  
OnPageReset

### `int AddEmptyOption()`
(_Context_)  
OnPageReset

### `int AddHeaderOption(string text, int flags = 0)`
(_Context_)  
OnPageReset

### `int AddTextOption(string text, string value, int flags = 0)`
(_Context_)  
OnPageReset

### `int AddToggleOption(string text, bool checked, int flags = 0)`
(_Context_)  
OnPageReset

### `int AddSliderOption(string text, float value, string formatString = "", int flags = 0)`
(_Context_)  
OnPageReset

### `int AddMenuOption(string text, string value, int flags = 0)`
(_Context_)  
OnPageReset

### `int AddColorOption(string text, int color, int flags = 0)`
(_Context_)  
OnPageReset

### `int AddKeyMapOption(string text, int keyCode, int flags = 0)`
(_Context_)  
OnPageReset

### `LoadCustomContent(string source, float x = 0.0, float y = 0.0)`
(_Context_)  
OnPageReset

### `UnloadCustomContent()`
(_Context_)  
OnPageReset


### `SetTextOptionValue(int option, string value, bool noUpdate = false)`
(_Context_)  
OnOptionSelect, OnOptionDefault

### `SetToggleOptionValue(int option, bool checked, bool noUpdate = false)`
(_Context_)  
OnOptionSelect, OnOptionDefault

### `SetSliderOptionValue(int option, float value, string formatString = "", bool noUpdate = false)`
(_Context_)  
OnOptionSliderAccept, OnOptionDefault

### `SetMenuOptionValue(int option, string value, bool noUpdate = false)`
(_Context_)  
OnOptionMenuAccept, OnOptionDefault

### `SetColorOptionValue(int option, int color, bool noUpdate = false)`
(_Context_)  
OnOptionColorAccept, OnOptionDefault

### `SetKeyMapOptionValue(int option, int keyCode, bool noUpdate = false)`
(_Context_)  
OnOptionKeyMapChange, OnOptionDefault

### `SetOptionFlags(int option, int flags, bool noUpdate = false)`
(_Context_)  
OnOptionSelect, OnOptionSliderAccept, OnOptionMenuAccept, OnOptionColorAccept, OnOptionKeyMapChange, OnOptionDefault

### `SetSliderDialogStartValue(float value)`
(_Context_)  
OnOptionSliderOpen

### `SetSliderDialogDefaultValue(float value)`
(_Context_)  
OnOptionSliderOpen

### `SetSliderDialogMinValue(float value)`
(_Context_)  
OnOptionSliderOpen

### `SetSliderDialogMaxValue(float value)`
(_Context_)  
OnOptionSliderOpen

### `SetSliderDialogInterval(float value)`
(_Context_)  
OnOptionSliderOpen

### `SetMenuDialogStartIndex(int value)`
(_Context_)  
OnOptionMenuOpen

### `function SetMenuDialogDefaultIndex(int value)`
(_Context_)  
OnOptionMenuOpen

### `function SetMenuDialogOptions(string[] options)`
(_Context_)  
OnOptionMenuOpen

### `function SetColorDialogStartColor(int color)`
(_Context_)  
OnOptionColorOpen

### `function SetColorDialogDefaultColor(int color)`
(_Context_)  
OnOptionColorOpen