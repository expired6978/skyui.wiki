### Version 1.0

## Properties
### `string ModName`
The name of your mod as it appears in the list on the left side of the control panel.

_Usage:_  
Set this in script properties panel in the Creation Kit, or in the script itself.

***

####  `string[] Pages`
The names of your sub-pages that appear after your mod has been selected.

_Usage:_  
Set these in the script properties in the Creation Kit, or in the script itself.

***

####  `string CurrentPage`
Holds the name of the page that's currently active. **Do not modify this manually!**

_Usage:_  
Use this to get the active page name in events that aren't passed the page name as an argument.

## Events
####  `OnConfigRegister()`
Called when the config menu registered successfully.

***

####  `OnPageReset(string page)`
Called when a new page is selected, including the initial empty page, in which case page is "".

_Usage:_  
Use **AddOption*** to add options to the current page. Each added option is assign an option ID (OID), which is unique for the current page.

***

####  `OnOptionHighlight(int option)`
Called when highlighting an option.

_Usage:_  
Use **SetInfoText** to show information about the currently highlighted option.

***

####  `OnOptionDefault(int option)`
Called when resetting an option to its default value.

_Usage:_  
Reset any internal state of the selected option to its default value, then ue **Set\*OptionValue** and **SetOptionFlags** to apply the changes to the active page.

***

####  `OnOptionSelect(int option)`
Called when a non-interactive option has been selected.

_Usage:_  
Modify the internal state of the selected option then use **Set\*OptionValue** and **SetOptionFlags** to apply the changes to the active page.

***

####  `OnOptionSliderOpen(int option)`
Called when a slider option has been selected.

_Usage:_  
Set the slider parameters for the selected option with **SetSliderDialog***.

***

####  `OnOptionSliderAccept(int option, float value)`
Called when a new slider value has been accepted.

_Usage:_  
Modify the internal state of the selcted option, then use **Set\*OptionValue** and **SetOptionFlags** to apply the changes to the active page.

***

####  `OnOptionMenuOpen(int option)`
Called when a menu option has been selected.

_Usage:_  
Set the menu parameters for the selected option with **SetMenuDialog***.

***

####  `OnOptionMenuAccept(int option, int index)`
Called when a menu entry has been accepted.

_Usage:_  
Modify the internal state of the selected option, then use **Set*OptionValue** and **SetOptionFlags** to apply the changes to the active page.

***

####  `OnOptionColorOpen(int option)`
Called when a color option has been selected.

_Usage:_  
Set the color swatch parameters for the selected option with **SetColorDialog***.

***

####  `OnOptionColorAccept(int option, int color)`
Called when a new color has been accepted.

_Usage:_  
Modify the internal state of the selected option, then use **Set*OptionValue** and **SetOptionFlags** to apply the changes to the active page.

***

####  `OnOptionKeyMapChange(int option, int keyCode, string conflictControl = "", string conflictName = "")`
Called when a key has been remapped.  
If a the mapped key is already in use by another control, the **conflictControl** parameter contains the name of that control.  
Otherwise, **conflictControl** is "".  
If the conflicting control is used by another config menu, **conflictName** contains the **ModName** property of that mod.  
Otherwise, if it's a vanilla control, **conflictName** is "".

_Usage:_  
Modify the internal state of the selected option, then use **Set*OptionValue** and **SetOptionFlags** to apply the changes to the active page.  
It's up to you to react to any conflicts by checking **conflictControl** and **conflictName**.

***

## Functions
####  `SetTitleText(string text)`
Sets the title text of the control panel.  
If the title is not set with this function, it defaults to the name of the current page, or the mod name if no pages are defined.  

***

####  `SetInfoText(string text)`
Sets the text for the info text field below the option panel. Use \n to start a new line.

_Context:_  
**OnOptionHighlight**

***

####  `SetCursorPosition(int position)`
Sets the position of the cursor used for **Add*Option**.  
The options are displayed in a grid with 2 columns and 64 rows, with a total of 128 cells. They are indexed 0 to 127, left-to-right, top-to-bottom.  
Examples:
* top-left: 0
* top-right: 1
* bottom-left: 126
* bottom-right: 127  
Default cursor position is 0 (top-left).

_Context:_  
**OnPageReset**

***

####  `SetCursorFillMode(int fillMode)`
Sets the fill direction of the cursor used for **Add\*Option**.  
Valid modes are **LEFT\_TO\_RIGHT** and **TOP\_TO\_BOTTOM**.  
For **LEFT\_TO\_RIGHT**, the fill order is n, n+1, n+2, ..., i.e. fill up the current row, then move to the next one.  
For **TOP\_TO\_BOTTOM**, the fill order is n, n+2, n+4, ..., i.e. fill the next entry in the current column.

_Context:_  
**OnPageReset**

***

####  `int AddEmptyOption()`
Adds an empty option, which can be used for padding instead of manually re-positioning the cursor.

_Returns:_  
The option ID.

_Context:_  
**OnPageReset**

***

####  `int AddHeaderOption(string text, int flags = 0)` {#AddHeaderOption}
Adds a header option to group several options together.

_Parameters:_  
text
flags - see  [my internal link][#AddHeaderOption]

_Returns:_  
The option ID.

_Context:_  
**OnPageReset**

***

####  `int AddTextOption(string text, string value, int flags = 0)`
Adds a generic text/value option.  
For valid flags, see **SetOptionFlags**.  
Returned value is the option ID.

_Context:_  
**OnPageReset**

***

####  `int AddToggleOption(string text, bool checked, int flags = 0)`
Adds a check box option that can be toggled on and off. **checked** sets the initial state.  
For valid flags, see **SetOptionFlags**.  
Returned value is the option ID.

_Context:_  
**OnPageReset**

***

####  `int AddSliderOption(string text, float value, string formatString = "", int flags = 0)`
Adds an option that opens a slider dialog when selected.  
If a non-empty format string is passed, it will be used to format the value instead of just displaying a raw number. A generic format string looks like "Prefix {N} Suffix". N has to replaced with a number and specifies the number of decimals for rounding. So for value 1.23456, "Every {2} hours" will result in "Every 1.23 hours"; "{0}" will result in "1".  
Additional slider parameters are set in **OnOptionSliderOpen** when the slider is opened.  
For valid flags, see **SetOptionFlags**.  
Returned value is the option ID.

_Context:_  
**OnPageReset**

***

####  `int AddMenuOption(string text, string value, int flags = 0)`
Adds an option that opens a menu dialog when selected.  
The menu parameters are set in **OnOptionMenuOpen** when the dialog is opened.  
For valid flags, see **SetOptionFlags**.  
Returned value is the option ID.

_Context:_  
**OnPageReset**

***

####  `int AddColorOption(string text, int color, int flags = 0)`
Adds an option that opens a color swatch dialog when selected.  
The color swatch parameters are set in **OnOptionColorOpen** when the dialog is opened.  
For valid flags, see **SetOptionFlags**.  
Returned value is the option ID.

_Context:_  
**OnPageReset**

***

####  `int AddKeyMapOption(string text, int keyCode, int flags = 0)`
Adds a key mapping option.
The passed keycode is shown as an image depicting the button. For a list of accepted keycodes, see http://www.creationkit.com/Input_Script#DXScanCodes.  
For valid flags, see **SetOptionFlags**.  

_Context:_  
**OnPageReset**

***

####  `LoadCustomContent(string source, float x = 0.0, float y = 0.0)`
Loads an external file.  
The source file is looked up relative to Data/Interface/. Supported formats are .swf, for animated/interactive content, and .dds for images.  
By default, the **x** and **y** parameters allow manual positioning relative to the top left corner of the option panel.  
Once custom content has been loaded, it's shown in the option panel and the option list is hidden. To clear the custom content and show the option list again, use **UnloadCustomContent**.

_Context:_  
**OnPageReset**

***

####  `UnloadCustomContent()`
Clears any custom content and re-enables the original option list.  
Has to be called manually after **LoadCustomContent** was used.

_Context:_  
**OnPageReset**

***

####  `SetTextOptionValue(int option, string value, bool noUpdate = false)`
_Context:_  
**OnOptionSelect**, **OnOptionDefault**

***

####  `SetToggleOptionValue(int option, bool checked, bool noUpdate = false)`
_Context:_  
**OnOptionSelect**, **OnOptionDefault**

***

####  `SetSliderOptionValue(int option, float value, string formatString = "", bool noUpdate = false)`
_Context:_  
**OnOptionSliderAccept**, **OnOptionDefault**

***

####  `SetMenuOptionValue(int option, string value, bool noUpdate = false)`
_Context:_  
**OnOptionMenuAccept**, **OnOptionDefault**

***

####  `SetColorOptionValue(int option, int color, bool noUpdate = false)`
_Context:_  
**OnOptionColorAccept**, **OnOptionDefault**

***

####  `SetKeyMapOptionValue(int option, int keyCode, bool noUpdate = false)`
_Context:_  
**OnOptionKeyMapChange**, **OnOptionDefault**

***

####  `SetOptionFlags(int option, int flags, bool noUpdate = false)`
_Context:_  
**OnOptionSelect**, **OnOptionSliderAccept**, **OnOptionMenuAccept**, **OnOptionColorAccept**, **OnOptionKeyMapChange**, **OnOptionDefault**

***

####  `SetSliderDialogStartValue(float value)`
_Context:_  
**OnOptionSliderOpen**

***

####  `SetSliderDialogDefaultValue(float value)`
_Context:_  
**OnOptionSliderOpen**

***

####  `SetSliderDialogMinValue(float value)`
_Context:_  
**OnOptionSliderOpen**

***

####  `SetSliderDialogMaxValue(float value)`
_Context:_  
**OnOptionSliderOpen**

***

####  `SetSliderDialogInterval(float value)`
_Context:_  
**OnOptionSliderOpen**

***

####  `SetMenuDialogStartIndex(int value)`
_Context:_  
**OnOptionMenuOpen**

***

####  `function SetMenuDialogDefaultIndex(int value)`
_Context:_  
**OnOptionMenuOpen**

***

####  `function SetMenuDialogOptions(string[] options)`
_Context:_  
**OnOptionMenuOpen**

***

####  `function SetColorDialogStartColor(int color)`
_Context:_  
**OnOptionColorOpen**

***

####  `function SetColorDialogDefaultColor(int color)`
_Context:_  
**OnOptionColorOpen**