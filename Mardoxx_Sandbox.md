### Version 1.0

##Software
The following are needed.
- Skyrim >= v1.6.89
- Creation Kit >= v1.6.89
- [SKSE] >= v1.06.02

## Notes
It is usually best practice to prefix any objects, scripts, etc. with a unique identifier to avoid collisions with other mods.

SkyUI, for example, uses `SKI_`, here we'll use `DEMO_`.

## Basic Menu

This example will outline how to create a very basic config menu with one toggle option.

Firstly we will create the papyrus interface to the config options.

All config menus **must** extend `SKI_ConfigBase`.

```
scriptname DEMO_ConfigMenu extends SKI_ConfigBase
```

Next we define the toggle option's ID.

```
scriptname DEMO_ConfigMenu extends SKI_ConfigBase

int	_boolOID_B
```

It is advised that you postfix the option ID's as outlined in ..... for easy identification and uniqueness.

The initial state of the option is now defined 

```
scriptname DEMO_ConfigMenu extends SKI_ConfigBase

int		_toggleOptionOID_B

bool	_toggleValue		= false
```





<!-- URLs -->
[SKSE]: http://skse.silverlock.org/ (Skyrim Script Extender)