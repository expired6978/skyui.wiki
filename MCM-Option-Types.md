### Version 1.0
## Introduction
This guide introduces all available option types and explains how to use them.

It's assumed that you read [MCM Quickstart](MCM-Quickstart) and understood the basic concepts behind creating a custom config menu. If not, you should do that before continuing here.

These are all available option types:
* [Empty Option](#Empty)
* [Header Option](#Header)
* [Text Option](#Text)
* [Toggle Option](#Toggle)
* [Slider Option](#Slider)
* [Menu Option](#Menu)
* [Color Option](#Color)
* [Keymap Option](#Keymap)

Adding options works pretty much the same for all types in `OnPageReset`, same goes for `OnOptionHighlight` and `OnOptionDefault`. Where they differ is how option selection is handled.

## Empty Option
Empty options are used to add empty space between other options. They cannot be interacted with, hence you don't have to save their OID.

#### Related functions:
```
int function AddEmptyOption()
	{Adds an empty option, which can be used for padding instead of manually re-positioning the cursor}
endFunction
```

#### Example:
```
event OnPageReset(string a_page)
	AddEmptyOption()
endEvent
```

## Header Option
A header option shows a decorated title text. It can be used to group several options together under a common category. Header options cannot be interacted with, so you normally don't have to save the OID.

#### Functions:
```
; Add
int function AddHeaderOption(string text, int flags = 0)

; Change
function SetOptionFlags(int option, int flags, bool noUpdate = false)
```

#### Example:
```
event OnPageReset(string page)
	AddHeaderOption("Gameplay")
endEvent
```

## Text Option
#### Functions:
```
; Add
int function AddTextOption(string text, string value, int flags = 0)

; Change
function SetTextOptionValue(int option, string value, bool noUpdate = false)
function SetOptionFlags(int option, int flags, bool noUpdate = false)
```

#### Events:
```
; Select
event OnOptionSelect(int option)

; Highlight
event OnOptionHighlight(int option)

; Default
event OnOptionDefault(int option)
```

## Toggle Option
#### Functions:
```
; Add
int function AddToggleOption(string text, bool checked, int flags = 0)

; Change
function SetToggleOptionValue(int option, bool checked, bool noUpdate = false)
function SetOptionFlags(int option, int flags, bool noUpdate = false)
```

#### Events:
```
; Select
event OnOptionSelect(int option)

; Highlight
event OnOptionHighlight(int option)

; Default
event OnOptionDefault(int option)
```

## Slider Option
#### Functions:
```
; Add
int function AddSliderOption(string text, float value, string formatString = "", int flags = 0)

; Change
function SetSliderOptionValue(int option, float value, string formatString = "", bool noUpdate = false)
function SetOptionFlags(int option, int flags, bool noUpdate = false)

; Dialog parameters
function SetSliderDialogStartValue(float value)
function SetSliderDialogDefaultValue(float value)
function SetSliderDialogRange(float minValue, float maxValue)
function SetSliderDialogInterval(float value)
```

#### Events:
```
; Dialog open
event OnOptionSliderOpen(int option)

; Dialog accept
event OnOptionSliderAccept(int option, float value)

; Highlight
event OnOptionHighlight(int option)

; Default
event OnOptionDefault(int option)
```

## Menu Option
#### Functions:
```
; Add
int function AddMenuOption(string text, string value, int flags = 0)

; Change
function SetMenuOptionValue(int option, string value, bool noUpdate = false)
function SetOptionFlags(int option, int flags, bool noUpdate = false)

; Dialog parameters
function SetMenuDialogStartIndex(int value)
function SetMenuDialogDefaultIndex(int value)
function SetMenuDialogOptions(string[] options)
```

#### Events:
```
; Dialog open
event OnOptionMenuOpen(int option)

; Dialog accept
event OnOptionMenuAccept(int option, int index)

; Highlight
event OnOptionHighlight(int option)

; Default
event OnOptionDefault(int option)
```

## Color Option
#### Functions:
```
; Add
int function AddColorOption(string text, int color, int flags = 0)

; Change
function SetColorOptionValue(int option, int color, bool noUpdate = false)
function SetOptionFlags(int option, int flags, bool noUpdate = false)

; Dialog parameters
function SetColorDialogStartColor(int color)
function SetColorDialogDefaultColor(int color)
```

#### Events:
```
; Dialog open
event OnOptionColorOpen(int option)

; Dialog accept
event OnOptionColorAccept(int option, int color)

; Highlight
event OnOptionHighlight(int option)

; Default
event OnOptionDefault(int option)
```

## Keymap Option
#### Functions:
```
; Add
int function AddKeyMapOption(string text, int keyCode, int flags = 0)

; Change
function SetKeyMapOptionValue(int option, int keyCode, bool noUpdate = false)
function SetOptionFlags(int option, int flags, bool noUpdate = false)
```

#### Events:
```
; Select
event OnOptionKeyMapChange(int option, int keyCode, string conflictControl = "", string conflictName = "")

; Highlight
event OnOptionHighlight(int option)

; Default
event OnOptionDefault(int option)
```