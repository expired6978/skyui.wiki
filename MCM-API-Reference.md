### Version 1.0

## Overview

#### Properties
* [ModName](#ModName)
* [Pages](#Pages)
* [CurrentPage](#CurrentPage)

#### Events

######
* [OnConfigRegister](#OnConfigRegister)
* [OnPageReset](#OnPageReset)
* [OnOptionHighlight](#OnOptionHighlight)
* [OnOptionDefault](#OnOptionDefault)

###### <a id="OptionSelectEvents"></a>
* [OnOptionSelect](#OnOptionSelect)
* [OnOptionSliderOpen](#OnOptionSliderOpen), [OnOptionSliderAccept](#OnOptionSliderAccept)
* [OnOptionMenuOpen](#OnOptionMenuOpen), [OnOptionMenuAccept](#OnOptionMenuAccept)
* [OnOptionColorOpen](#OnOptionColorOpen), [OnOptionColorAccept](#OnOptionColorAccept)
* [OnOptionKeyMapChange](#OnOptionKeyMapChange)

#### Functions

######
* [SetTitleText](#SetTitleText)
* [SetInfoText](#SetInfoText)

###### <a id="OnResetFunctions"></a>
* [SetCursorPosition](#SetCursorPosition), [SetCursorFillMode](#SetCursorFillMode)
* [AddEmptyOption](#AddEmptyOption), [AddHeaderOption](#AddHeaderOption), [AddTextOption](#AddTextOption), [AddToggleOption](#AddToggleOption), [AddSliderOption](#AddSliderOption), [AddMenuOption](#AddMenuOption),
[AddColorOption](#AddColorOption), [AddKeyMapOption](#AddKeyMapOption)
* [LoadCustomContent](#LoadCustomContent), [UnloadCustomContent](#UnloadCustomContent)

###### <a id="SetterFunctions"></a>
* [SetOptionFlags](#SetOptionFlags)
* [SetTextOptionValue](#SetTextOptionValue), [SetToggleOptionValue](#SetToggleOptionValue), [SetSliderOptionValue](#SetSliderOptionValue),
[SetMenuOptionValue](#SetMenuOptionValue), [SetColorOptionValue](#SetColorOptionValue), [SetKeyMapOptionValue](#SetKeyMapOptionValue)

###### <a id="SliderFunctions"></a>
* [SetSliderDialogStartValue](#SetSliderDialogStartValue), [SetSliderDialogDefaultValue](#SetSliderDialogDefaultValue), [SetSliderDialogRange](#SetSliderDialogRange), [SetSliderDialogInterval](#SetSliderDialogInterval)

###### <a id="MenuFunctions"></a>
* [SetMenuDialogStartIndex](#SetMenuDialogStartIndex), [SetMenuDialogDefaultIndex](#SetMenuDialogDefaultIndex), [SetMenuDialogOptions](#SetMenuDialogOptions)

###### <a id="ColorFunctions"></a>
* [SetColorDialogStartColor](#SetColorDialogStartColor), [SetColorDialogDefaultColor](#SetColorDialogDefaultColor)

## Properties
#### <a id="ModName"></a> `string ModName`
The name of your mod as it appears in the list on the left side of the control panel.

##### Usage:
Set this in script properties panel in the Creation Kit, or in the script itself.

***

#### <a id="Pages"></a> `string[] Pages`
The names of your sub-pages that appear after your mod has been selected.

##### Usage:
Set these in the script properties in the Creation Kit, or in the script itself.

***

#### <a id="CurrentPage"></a> `string CurrentPage`
Holds the name of the page that's currently active. **Do not modify this manually!**

##### Usage:
Use this to get the active page name in events that aren't passed the page name as an argument.

## Events
#### <a id="OnConfigRegister"></a> `OnConfigRegister()`
Called when the config menu registered successfully.

***

#### <a id="OnPageReset"></a> `OnPageReset(string page)`
Called when a new page is selected, including the initial empty page, in which case page is "".

##### Usage:
Use **AddOption*** to add options to the current page. Each added option is assign an option ID, which is unique for the current page.

***

#### <a id="OnOptionHighlight"></a> `OnOptionHighlight(int option)`
Called when highlighting an option.

##### Usage:
Use **SetInfoText** to show information about the currently highlighted option.

***

#### <a id="OnOptionDefault"></a> `OnOptionDefault(int option)`
Called when resetting an option to its default value.

##### Usage:
Reset any internal state of the selected option to its default value, then ue **Set\*OptionValue** and **SetOptionFlags** to apply the changes to the active page.

***

#### <a id="OnOptionSelect"></a> `OnOptionSelect(int option)`
Called when a non-interactive option has been selected.

##### Usage:
Modify the internal state of the selected option then use **Set\*OptionValue** and **SetOptionFlags** to apply the changes to the active page.

***

#### <a id="OnOptionSliderOpen"></a> `OnOptionSliderOpen(int option)`
Called when a slider option has been selected.

##### Usage:
Set the slider parameters for the selected option with **SetSliderDialog***.

***

#### <a id="OnOptionSliderAccept"></a> `OnOptionSliderAccept(int option, float value)`
Called when a new slider value has been accepted.

##### Usage:
Modify the internal state of the selcted option, then use **Set\*OptionValue** and **SetOptionFlags** to apply the changes to the active page.

***

#### <a id="OnOptionMenuOpen"></a> `OnOptionMenuOpen(int option)`
Called when a menu option has been selected.

##### Usage:
Set the menu parameters for the selected option with _SetMenuDialog*_.

***

#### <a id="OnOptionMenuAccept"></a> `OnOptionMenuAccept(int option, int index)`
Called when a menu entry has been accepted.

##### Usage:
Modify the internal state of the selected option, then use **Set*OptionValue** and **SetOptionFlags** to apply the changes to the active page.

***

#### <a id="OnOptionColorOpen"></a> `OnOptionColorOpen(int option)`
Called when a color option has been selected.

##### Usage:
Set the color swatch parameters for the selected option with **SetColorDialog***.

***

#### <a id="OnOptionColorAccept"></a> `OnOptionColorAccept(int option, int color)`
Called when a new color has been accepted.

##### Usage:
Modify the internal state of the selected option, then use **Set*OptionValue** and **SetOptionFlags** to apply the changes to the active page.

***

#### <a id="OnOptionKeyMapChange"></a> `OnOptionKeyMapChange(int option, int keyCode, string conflictControl = "", string conflictName = "")`
Called when a key has been remapped.  
If a the mapped key is already in use by another control, the **conflictControl** parameter contains the name of that control.  
Otherwise, **conflictControl** is "".  
If the conflicting control is used by another config menu, **conflictName** contains the **ModName** property of that mod.  
Otherwise, if it's a vanilla control, **conflictName** is "".

##### Usage:
Modify the internal state of the selected option, then use **Set*OptionValue** and **SetOptionFlags** to apply the changes to the active page.  
It's up to you to react to any conflicts by checking **conflictControl** and **conflictName**.

***

## Functions
#### <a id="SetTitleText"></a> `SetTitleText(string text)`
Sets the title text of the control panel.  
If the title is not set with this function, it defaults to the name of the current page, or the mod name if no pages are defined.  

***

#### <a id="SetInfoText"></a> `SetInfoText(string text)`
Sets the text for the info text field below the option panel. Use \n to start a new line.

##### Context:
[OnOptionHighlight](#OnOptionHighlight)

***

#### <a id="SetCursorPosition"></a> `SetCursorPosition(int position)`
Sets the position of the cursor used for **Add*Option**.  
The options are displayed in a grid with 2 columns and 64 rows, with a total of 128 cells. They are indexed 0 to 127, left-to-right, top-to-bottom.  
Examples:
* top-left: 0
* top-right: 1
* bottom-left: 126
* bottom-right: 127  
Default cursor position is 0 (top-left).

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="SetCursorFillMode"></a> `SetCursorFillMode(int fillMode)`
Sets the fill direction of the cursor used for **Add\*Option**.  
Valid modes are **LEFT\_TO\_RIGHT** and **TOP\_TO\_BOTTOM**.  
For **LEFT\_TO\_RIGHT**, the fill order is n, n+1, n+2, ..., i.e. fill up the current row, then move to the next one.  
For **TOP\_TO\_BOTTOM**, the fill order is n, n+2, n+4, ..., i.e. fill the next entry in the current column.

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="AddEmptyOption"></a> `int AddEmptyOption()`
Adds an empty option, which can be used for padding instead of manually re-positioning the cursor.

##### Returns:
The option ID.

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="AddHeaderOption"></a> `int AddHeaderOption(string text, int flags = 0)`
Adds a header option to group several options together.

_Parameters:_
* text - The header text.  
* flags (optional) - See [SetOptionFlags](#SetOptionFlags).

##### Returns:
The option ID.

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="AddTextOption"></a> `int AddTextOption(string text, string value, int flags = 0)`
Adds a generic text/value option.

##### Parameters:
* text - The option text.  
* value - The option value.  
* flags (optional) - See [SetOptionFlags](#SetOptionFlags).

#####  Return value:
The option ID.

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="AddToggleOption"></a> `int AddToggleOption(string text, bool checked, int flags = 0)`
Adds a check box option that can be toggled on and off.

##### Parameters:
* text - The option text.  
* checked - The initial state of the check box.  
* flags (optional) - See [SetOptionFlags](#SetOptionFlags).

##### Returns:
The option ID.

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="AddSliderOption"></a> `int AddSliderOption(string text, float value, string formatString = "", int flags = 0)`
Adds an option that opens a slider dialog when selected.  
If a non-empty format string is passed, it will be used to format the value instead of just displaying a raw number. A generic format string looks like "Prefix {N} Suffix". N has to replaced with a number and specifies the number of decimals for rounding. So for value 1.23456, "Every {2} hours" will result in "Every 1.23 hours"; "{0}" will result in "1".  

##### Parameters:
text - The option text.  
value - The initial value of the slider.
flags (optional) - See [SetOptionFlags](#SetOptionFlags).  
Additional slider parameters are set in [OnOptionSliderOpen](#OnOptionSliderOpen) when the slider is opened.

##### Returns:
The option ID.

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="AddMenuOption"></a> `int AddMenuOption(string text, string value, int flags = 0)`
Adds an option that opens a menu dialog when selected.  
The menu parameters are set in [OnOptionMenuOpen](#OnOptionMenuOpen) when the dialog is opened.  
For valid flags, see **SetOptionFlags**.  
Returned value is the option ID.

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="AddColorOption"></a> `int AddColorOption(string text, int color, int flags = 0)`
Adds an option that opens a color swatch dialog when selected.  
The color swatch parameters are set in [OnOptionColorOpen](#OnOptionColorOpen) when the dialog is opened.  
For valid flags, see **SetOptionFlags**.  
Returned value is the option ID.

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="AddKeyMapOption"></a> `int AddKeyMapOption(string text, int keyCode, int flags = 0)`
Adds a key mapping option.
The passed keycode is shown as an image depicting the button. For a list of accepted keycodes, see http://www.creationkit.com/Input_Script#DXScanCodes.  
For valid flags, see **SetOptionFlags**.  

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="LoadCustomContent"></a> `LoadCustomContent(string source, float x = 0.0, float y = 0.0)`
Loads an external file.  
The source file is looked up relative to Data/Interface/. Supported formats are .swf, for animated/interactive content, and .dds for images.  
By default, the **x** and **y** parameters allow manual positioning relative to the top left corner of the option panel.  
Once custom content has been loaded, it's shown in the option panel and the option list is hidden. To clear the custom content and show the option list again, use **UnloadCustomContent**.

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="UnloadCustomContent"></a> `UnloadCustomContent()`
Clears any custom content and re-enables the original option list.  
Has to be called manually after **LoadCustomContent** was used.

##### Context:
[OnPageReset](#OnPageReset)

***

#### <a id="SetTextOptionValue"></a> `SetTextOptionValue(int option, string value, bool noUpdate = false)`
##### Context:
[OnOptionSelect](#OnOptionSelect), [OnOptionDefault](#OnOptionDefault)

***

#### <a id="SetToggleOptionValue"></a> `SetToggleOptionValue(int option, bool checked, bool noUpdate = false)`
##### Context:
[OnOptionSelect](#OnOptionSelect), [OnOptionDefault](#OnOptionDefault)

***

#### <a id="SetSliderOptionValue"></a> `SetSliderOptionValue(int option, float value, string formatString = "", bool noUpdate = false)`
##### Context:
[OnOptionSliderAccept](#OnOptionSliderAccept), [OnOptionDefault](#OnOptionDefault)

***

#### <a id="SetMenuOptionValue"></a> `SetMenuOptionValue(int option, string value, bool noUpdate = false)`
##### Context:
[OnOptionMenuAccept](#OnOptionMenuAccept), [OnOptionDefault](#OnOptionDefault)

***

#### <a id="SetColorOptionValue"></a> `SetColorOptionValue(int option, int color, bool noUpdate = false)`
##### Context:
[OnOptionColorAccept](#OnOptionColorAccept), [OnOptionDefault](#OnOptionDefault)

***

#### <a id="SetKeyMapOptionValue"></a> `SetKeyMapOptionValue(int option, int keyCode, bool noUpdate = false)`
##### Context:
[OnOptionKeyMapChange](#OnOptionKeyMapChange), [OnOptionDefault](#OnOptionDefault)

***

#### <a id="SetOptionFlags"></a> `SetOptionFlags(int option, int flags, bool noUpdate = false)`
##### Context:
[OnOptionSelect](#OnOptionSelect), [OnOptionSliderAccept](#OnOptionSliderAccept), [OnOptionMenuAccept](#OnOptionMenuAccept), [OnOptionColorAccept](#OnOptionColorAccept), [OnOptionKeyMapChange](#OnOptionKeyMapChange), [OnOptionDefault](#OnOptionDefault)

***

#### <a id="SetSliderDialogStartValue"></a> `SetSliderDialogStartValue(float value)`
##### Context:
[OnOptionSliderOpen](#OnOptionColorAccept)

***

#### <a id="SetSliderDialogDefaultValue"></a> `SetSliderDialogDefaultValue(float value)`
##### Context:
[OnOptionSliderOpen](#OnOptionColorAccept)

***

#### <a id="SetSliderDialogRange"></a> `SetSliderDialogRange(float minValue, float maxValue)`
##### Context:
[OnOptionSliderOpen](#OnOptionColorAccept)

***

#### <a id="SetSliderDialogInterval"></a> `SetSliderDialogInterval(float value)`
##### Context:
[OnOptionSliderOpen](#OnOptionColorAccept)

***

#### <a id="SetMenuDialogStartIndex"></a> `SetMenuDialogStartIndex(int value)`
##### Context:
[OnOptionMenuOpen](#OnOptionMenuOpen)

***

#### <a id="SetMenuDialogDefaultIndex"></a> `SetMenuDialogDefaultIndex(int value)`
##### Context:
[OnOptionMenuOpen](#OnOptionMenuOpen)

***

#### <a id="SetMenuDialogOptions"></a> `SetMenuDialogOptions(string[] options)`
##### Context:
[OnOptionMenuOpen](#OnOptionMenuOpen)

***

#### <a id="SetColorDialogStartColor"></a> `SetColorDialogStartColor(int color)`
##### Context:
[OnOptionColorOpen](#OnOptionColorOpen)

***

#### <a id="SetColorDialogDefaultColor"></a> `SetColorDialogDefaultColor(int color)`
##### Context:
[OnOptionColorOpen](#OnOptionColorOpen)