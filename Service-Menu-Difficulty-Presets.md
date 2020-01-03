Mission makers can force difficulty settings by placing values into cba_settings.sqf in the mission root. Pick a preset and copy those values in, or customize to the needs of your group.

### Easy
```sqf
// USAF Service Menu - Easy
force usaf_serviceMenu_setting_allowHangarRearm = true;
force usaf_serviceMenu_setting_allowHangarRefuel = true;
force usaf_serviceMenu_setting_allowHangarRepair = true;
force usaf_serviceMenu_setting_allowLoadoutModification = true;
usaf_serviceMenu_setting_enabled = true;
force usaf_serviceMenu_setting_refuelTime = "50";
force usaf_serviceMenu_setting_reloadTime = "1";
force usaf_serviceMenu_setting_repairTime = "50";
usaf_serviceMenu_setting_replaceSources = false;
```

### Default
``` sqf
// USAF Service Menu - Default
usaf_serviceMenu_setting_allowHangarRearm = true;
usaf_serviceMenu_setting_allowHangarRefuel = true;
usaf_serviceMenu_setting_allowHangarRepair = true;
usaf_serviceMenu_setting_allowLoadoutModification = true;
usaf_serviceMenu_setting_enabled = true;
usaf_serviceMenu_setting_refuelTime = "100";
usaf_serviceMenu_setting_reloadTime = "2";
usaf_serviceMenu_setting_repairTime = "100";
usaf_serviceMenu_setting_replaceSources = false;
```

### Hard
```sqf
// USAF Service Menu - Hard
force usaf_serviceMenu_setting_allowHangarRearm = false;
force usaf_serviceMenu_setting_allowHangarRefuel = false;
force usaf_serviceMenu_setting_allowHangarRepair = false;
force usaf_serviceMenu_setting_allowLoadoutModification = true;
usaf_serviceMenu_setting_enabled = true;
force usaf_serviceMenu_setting_refuelTime = "250";
force usaf_serviceMenu_setting_reloadTime = "10";
force usaf_serviceMenu_setting_repairTime = "250";
usaf_serviceMenu_setting_replaceSources = false;
```

### Realistic (ACE)
```sqf
// USAF Service Menu - Realistic (ACE)
force usaf_serviceMenu_setting_allowHangarRearm = false;
force usaf_serviceMenu_setting_allowHangarRefuel = false;
force usaf_serviceMenu_setting_allowHangarRepair = false;
force usaf_serviceMenu_setting_allowLoadoutModification = false;
usaf_serviceMenu_setting_enabled = true;
force usaf_serviceMenu_setting_refuelTime = "500";
force usaf_serviceMenu_setting_reloadTime = "30";
force usaf_serviceMenu_setting_repairTime = "500";
force usaf_serviceMenu_setting_replaceSources = true;
```