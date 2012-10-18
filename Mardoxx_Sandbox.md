##Software
The following are needed.
- Skyrim >= v1.6.89
- Creation Kit >= v1.6.89
- [SKSE] >= v1.06.02

## Notes
It is usually best practice to prefix any objects, scripts, etc. with a unique identifier to avoid collisions with other mods.

SkyUI, for example, uses `SKI_`, here we'll use `DEMO_`.

## Basic Menu

All config menus must extend `SKI_ConfigBase`.

```scriptname DEMO_ConfigMenu extends SKI_ConfigBase```

<!-- URLs -->
[SKSE]: http://skse.silverlock.org/ (Skyrim Script Extender)