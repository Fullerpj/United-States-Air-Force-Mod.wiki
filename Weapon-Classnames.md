**Up to date as of version 1.0.4.1.**

This script-generated list represents all weapons currently available in the USAF mod missilebox.

If the weapon/magazine/ammo you're looking for is missing from this list (or you'd like to know for vanilla/another mod), get into the vehicle, select the weapon, and run the following command from the debug menu to get the weapon/magazine/ammo classnames.
```
[
currentWeapon vehicle player,
currentMagazine vehicle player,
[configFile >> "cfgMagazines" >> currentMagazine vehicle player,"ammo"] call BIS_fnc_getCfgData
]
```

Since not all weapons can be mounted on all aircraft, some weapons may not be accessible (without forced scripting) until a future aircraft release.

### AARGM-ER
Weapon: `USAF_AARGMER_Launcher`  
Magazines: `USAF_1Rnd_AARGMER, USAF_MISSILE_1Rnd_AARGMER, USAF_PylonRack_2Rnd_AARGMER`  
Ammo: `USAF_AARGMER_AG`  
### ADM-160 MALD
Weapon: `USAF_ADM160_Launcher`  
Magazines: `USAF_1Rnd_ADM160`  
Ammo: `USAF_ADM160_LGB`  
### AGM-114/L
Weapon: `USAF_AGM114P_Launcher`  
Magazines: `USAF_PylonRack_1Rnd_AGM114P, USAF_PylonRack_2Rnd_AGM114P, USAF_PylonRack_4Rnd_AGM114P`  
Ammo: `USAF_AGM114P_AG`  
### AGM-154A BLU-97/B
Weapon: `USAF_AGM154_Launcher`  
Magazines: `USAF_1Rnd_AGM154A, USAF_PylonRack_1Rnd_AGM154A, USAF_PylonRack_2Rnd_AGM154A`  
Ammo: `USAF_AGM154A_LGB`  
### AGM-154B-1 BLU-108/B
Weapon: `USAF_AGM154B_Launcher`  
Magazines: `USAF_1Rnd_AGM154B, USAF_PylonRack_1Rnd_AGM154B, USAF_PylonRack_2Rnd_AGM154B`  
Ammo: `USAF_AGM154B_LGB`  
### AGM-154C-1 WH
Weapon: `USAF_AGM154C_Launcher`  
Magazines: `USAF_1Rnd_AGM154C, USAF_PylonRack_1Rnd_AGM154C, USAF_PylonRack_2Rnd_AGM154C`  
Ammo: `USAF_AGM154C_LGB`  
### AGM-158 JASSM
Weapon: `USAF_AGM158_Launcher`  
Magazines: `USAF_1Rnd_AGM158, USAF_1Rnd_AGM158T, USAF_PylonRack_1Rnd_AGM158`  
Ammo: `USAF_AGM158_LGB, USAF_AGM158T_LGB`  
### AGM-65D (IIR)
Weapon: `USAF_AGM65D_Launcher`  
Magazines: `USAF_1Rnd_AGM65D, USAF_1Rnd_AGM65T, USAF_PylonRack_3Rnd_AGM65D, USAF_PylonRack_2Rnd_AGM65D, USAF_PylonRack_1Rnd_AGM65D`  
Ammo: `USAF_AGM65D_AG, USAF_AGM65T_AG`  
### AGM-65E2/L (Laser)
Weapon: `USAF_AGM65E_Launcher`  
Magazines: `USAF_1Rnd_AGM65E, USAF_PylonRack_3Rnd_AGM65E, USAF_PylonRack_2Rnd_AGM65E, USAF_PylonRack_1Rnd_AGM65E`  
Ammo: `USAF_AGM65E_AG, `  
### AGM-65K (IIR)
Weapon: `USAF_AGM65K_Launcher`  
Magazines: `USAF_1Rnd_AGM65K, USAF_PylonRack_3Rnd_AGM65K, USAF_PylonRack_2Rnd_AGM65K, USAF_PylonRack_1Rnd_AGM65K`  
Ammo: `USAF_AGM65K_AG, `  
### AGM-84/D
Weapon: `USAF_AGM84_Launcher`  
Magazines: `USAF_1Rnd_AGM84, USAF_1Rnd_AGM84T, USAF_PylonRack_1Rnd_AGM84`  
Ammo: `USAF_AGM84_AG, USAF_AGM84T_AG`  
### AGM-86C/D
Weapon: `USAF_AGM86C_Launcher`  
Magazines: `USAF_1Rnd_AGM86C, USAF_1Rnd_AGM86B, USAF_PylonRack_1Rnd_AGM86`  
Ammo: `USAF_AGM86C_LGB, USAF_AGM86B_LGB`  
### AGM-88/E AARGM
Weapon: `USAF_AGM88_Launcher`  
Magazines: `USAF_1Rnd_AGM88, USAF_1Rnd_AGM88T, USAF_MISSILE_1Rnd_AGM88, USAF_PylonRack_1Rnd_AGM88, USAF_PylonRack_1Rnd_AGM88T`  
Ammo: `USAF_AGM88_AG, USAF_AGM88T_AG`  
### AIM-120/C AMRAAM
Weapon: `USAF_AIM120C_Launcher`  
Magazines: `USAF_1Rnd_AIM120C, USAF_PylonRack_1Rnd_AIM120C, USAF_MISSILE_1Rnd_AIM120C, USAF_Missile_1Rnd_AIM120C_Int, USAF_PylonRack_2Rnd_AIM120C, USAF_MISSILE_2Rnd_AIM120C_F22`  
Ammo: `, USAF_AIM120C_AA`  
### AIM-120/D AMRAAM
Weapon: `USAF_AIM120_Launcher`  
Magazines: `USAF_1Rnd_AIM120, USAF_PylonRack_1Rnd_AIM120, USAF_MISSILE_1Rnd_AIM120, USAF_Missile_1Rnd_AIM120_Int, USAF_PylonRack_2Rnd_AIM120, USAF_MISSILE_2Rnd_AIM120_F22`  
Ammo: `, USAF_AIM120_AA`  
### AIM-9M
Weapon: `USAF_AIM9M_Launcher`  
Magazines: `USAF_1Rnd_AIM9M, USAF_1Rnd_AIM9MT, USAF_PylonRack_1Rnd_AIM9M, USAF_MISSILE_1Rnd_AIM9M, USAF_PylonRack_2Rnd_AIM9M`  
Ammo: `USAF_AIM9M_AA, USAF_AIM9MT_AA`  
### AIM-9X
Weapon: `USAF_AIM9X_Launcher`  
Magazines: `USAF_1Rnd_AIM9X, USAF_1Rnd_AIM9XT, USAF_PylonRack_1Rnd_AIM9X, USAF_MISSILE_1Rnd_AIM9X, USAF_MISSILE_1Rnd_AIM9X_Int, USAF_MISSILE_2Rnd_AIM9X_F22_L, USAF_MISSILE_2Rnd_AIM9X_F22_R, USAF_PylonRack_2Rnd_AIM9X`  
Ammo: `, USAF_AIM9X_AA`  
### AN/AAQ-28 Litening Laser Designator
Weapon: `USAF_ANAAQ28_Designator`  
Magazines: `USAF_PylonRack_1Rnd_ANAAQ28`  
Ammo: `USAF_ANAAQ28`  
### AN/AAQ-33 Sniper Laser Designator
Weapon: `USAF_ANAAQ33_Designator`  
Magazines: `USAF_PylonRack_1Rnd_ANAAQ33`  
Ammo: `USAF_SNIPER_pod`  
### AN/AAQ-13 Lantirn Laser Designator
Weapon: `USAF_ANAAQ13_Designator`  
Magazines: `USAF_PylonRack_1Rnd_ANAAQ13`  
Ammo: `USAF_SNIPER_pod`  
### B61 Nuclear Bomb
Weapon: `USAF_B61_Launcher`  
Magazines: `USAF_1Rnd_B61, USAF_PylonRack_1Rnd_B61`  
Ammo: `USAF_Bo_B61`  
### CBU-97 SFU
Weapon: `USAF_CBU97_Launcher`  
Magazines: `USAF_1Rnd_CBU97, USAF_PylonRack_1Rnd_CBU97, USAF_PylonRack_2Rnd_CBU97, USAF_PylonRack_3Rnd_CBU97, USAF_PylonRack_2Rnd_CBU97_BRU_42`  
Ammo: `USAF_CBU97_Bo`  
### CBU-105 WCMD-SFU
Weapon: `USAF_CBU105_Launcher`  
Magazines: `USAF_1Rnd_CBU105, USAF_PylonRack_1Rnd_CBU105, USAF_PylonRack_2Rnd_CBU105, USAF_PylonRack_3Rnd_CBU105, USAF_PylonRack_2Rnd_CBU105_BRU_42`  
Ammo: `, USAF_CBU105_Bo`  
### Mk-20 ROCKEYE
Weapon: `USAF_MK20_Launcher`  
Magazines: `USAF_1Rnd_MK20, USAF_MK20_Bo, USAF_PylonRack_1Rnd_MK20, USAF_PylonRack_3Rnd_MK20, USAF_PylonRack_2Rnd_MK20, USAF_PylonRack_2Rnd_MK20_BRU_42`  
Ammo: `USAF_MK20_Bo, `  
### CBU-87 CEM
Weapon: `USAF_CBU87_Launcher`  
Magazines: `USAF_1Rnd_CBU87, USAF_PylonRack_2Rnd_CBU87, USAF_PylonRack_3Rnd_CBU87, USAF_PylonRack_1Rnd_CBU87, USAF_PylonRack_2Rnd_CBU87_BRU_42`  
Ammo: `USAF_CBU87_Bo`  
### CBU-89 Gator
Weapon: `USAF_CBU89_Launcher`  
Magazines: `USAF_1Rnd_CBU89, USAF_PylonRack_2Rnd_CBU89, USAF_PylonRack_1Rnd_CBU89, USAF_PylonRack_3Rnd_CBU89, USAF_PylonRack_2Rnd_CBU89_BRU_42`  
Ammo: `USAF_CBU89_Bo`  
### CBU-103 WCMD-CEM
Weapon: `USAF_CBU103_Launcher`  
Magazines: `USAF_1Rnd_CBU103, USAF_PylonRack_1Rnd_CBU103, USAF_PylonRack_2Rnd_CBU103, USAF_PylonRack_3Rnd_CBU103, USAF_PylonRack_2Rnd_CBU103_BRU_42`  
Ammo: `USAF_CBU103_Bo`  
### CBU-104 WCMD-GATOR
Weapon: `USAF_CBU104_Launcher`  
Magazines: `USAF_1Rnd_CBU104, USAF_PylonRack_1Rnd_CBU104, USAF_PylonRack_2Rnd_CBU104, USAF_PylonRack_3Rnd_CBU104, USAF_PylonRack_2Rnd_CBU104_BRU_42`  
Ammo: `, USAF_CBU104_Bo`  
### Hydra 70
Weapon: `USAF_FFARLauncher_unguided`  
Magazines: `USAF_1Rnd_HYDRA70_unguided, USAF_7Rnd_HYDRA70_unguided, USAF_19Rnd_HYDRA70_unguided, USAF_21Rnd_HYDRA70_unguided, USAF_PylonRack_7Rnd_HYDRA70, USAF_PylonRack_19Rnd_HYDRA70, USAF_PylonRack_21Rnd_HYDRA70`  
Ammo: `USAF_Hydra_HE`  
### Hydra 70 APKWS
Weapon: `USAF_FFARLauncher_APKWS`  
Magazines: `USAF_7Rnd_HYDRA70_APKWS, USAF_PylonRack_7Rnd_APKWS`  
Ammo: `USAF_Hydra_APKWS`  
### GBU-12 Paveway II
Weapon: `USAF_GBU12_Launcher`  
Magazines: `USAF_1Rnd_GBU12, USAF_PylonRack_1Rnd_GBU12, USAF_PylonRack_2Rnd_GBU12, USAF_PylonRack_3Rnd_GBU12, USAF_PylonRack_1Rnd_GBU12GG, USAF_PylonRack_2Rnd_GBU12GG, USAF_PylonRack_3Rnd_GBU12GG, USAF_PylonRack_1Rnd_GBU12GW, USAF_PylonRack_2Rnd_GBU12GW, USAF_PylonRack_3Rnd_GBU12GW, USAF_PylonRack_1Rnd_GBU12T, USAF_PylonRack_2Rnd_GBU12T, USAF_PylonRack_3Rnd_GBU12T`  
Ammo: `USAF_GBU12_LGB, USAF_GBU12GG_LGB, USAF_GBU12GW_LGB, USAF_GBU12T_LGB`  
### GBU-24/B Paveway III
Weapon: `USAF_GBU24_Launcher`  
Magazines: `USAF_1Rnd_GBU24, USAF_PylonRack_1Rnd_GBU24`  
Ammo: `USAF_GBU24_LGB`  
### GBU-28/B
Weapon: `USAF_GBU28_Launcher`  
Magazines: `USAF_1Rnd_GBU28, USAF_PylonRack_1Rnd_GBU28`  
Ammo: `USAF_GBU28_LGB`  
### GBU-31
Weapon: `USAF_GBU31_Launcher`  
Magazines: `USAF_1Rnd_GBU31, USAF_1Rnd_GBU31T, USAF_1Rnd_GBU31CF, USAF_PylonRack_1Rnd_GBU31, USAF_PylonRack_1Rnd_GBU31T, USAF_PylonRack_1Rnd_GBU31CF`  
Ammo: `USAF_GBU31_LGB, USAF_GBU31T_LGB, USAF_GBU31CF_LGB`  
### GBU-32 JDAM
Weapon: `USAF_GBU32_Launcher`  
Magazines: `USAF_1Rnd_GBU32, USAF_PylonRack_1Rnd_GBU32`  
Ammo: `USAF_GBU32_LGB`  
### GBU-32 JDAM
Weapon: `USAF_GBU32T_Launcher`  
Magazines: `USAF_1Rnd_GBU32T, USAF_PylonRack_1Rnd_GBU32T`  
Ammo: `USAF_GBU32T_LGB`  
### GBU-38 JDAM
Weapon: `USAF_GBU38_Launcher`  
Magazines: `USAF_1Rnd_GBU38, USAF_PylonRack_1Rnd_GBU38, USAF_PylonRack_2Rnd_GBU38, USAF_PylonRack_2Rnd_GBU38_BRU_42, USAF_PylonRack_3Rnd_GBU38`  
Ammo: `USAF_GBU38_LGB`  
### GBU-39 SDB
Weapon: `USAF_GBU39_Launcher`  
Magazines: `USAF_1Rnd_GBU39, USAF_PylonRack_4Rnd_GBU39`  
Ammo: `USAF_GBU39_LGB`  
### GBU-44 Viper-E
Weapon: `USAF_GBU44_Launcher`  
Magazines: `USAF_1Rnd_GBU44, USAF_PylonRack_1Rnd_GBU44`  
Ammo: `USAF_GBU44_LGB`  
### GBU-53 SDB II
Weapon: `USAF_GBU53_Launcher`  
Magazines: `USAF_1Rnd_GBU53, USAF_PylonRack_4Rnd_GBU53`  
Ammo: `USAF_GBU53_LGB`  
### GBU-57 MOP
Weapon: `USAF_GBU57_Launcher`  
Magazines: `USAF_1Rnd_GBU57, USAF_PylonRack_1Rnd_GBU57`  
Ammo: `USAF_GBU57_LGB`  
### Mk-77
Weapon: `USAF_MK77_Launcher`  
Magazines: `USAF_1Rnd_MK77, USAF_PylonRack_1Rnd_MK77`  
Ammo: `USAF_MK77_Bo`  
### Mk-82
Weapon: `USAF_MK82_Launcher`  
Magazines: `USAF_1Rnd_MK82, USAF_28Rnd_MK82, USAF_51Rnd_MK82, USAF_84Rnd_MK82, USAF_PylonRack_1Rnd_MK82, USAF_PylonRack_3Rnd_MK82, USAF_B1B_PylonRack_28Rnd_Mk82, USAF_PylonRack_2Rnd_MK82`  
Ammo: `USAF_MK82_Bo`  
### BDU-50LD
Weapon: `USAF_MK82t_Launcher`  
Magazines: `USAF_1Rnd_MK82T, USAF_28Rnd_MK82T, USAF_51Rnd_MK82T, USAF_84Rnd_MK82T, USAF_PylonRack_1Rnd_MK82T, USAF_PylonRack_3Rnd_MK82T`  
Ammo: `USAF_MK82T_Bo`  
### Mk-82SE
Weapon: `USAF_MK82SE_Launcher`  
Magazines: `USAF_1Rnd_MK82SE, USAF_PylonRack_1Rnd_MK82SE, USAF_PylonRack_3Rnd_MK82SE`  
Ammo: `USAF_MK82SE_Bo`  
### Mk-84
Weapon: `USAF_MK84_Launcher`  
Magazines: `USAF_PylonRack_1Rnd_MK84, USAF_1Rnd_MK84, USAF_8Rnd_MK84, USAF_16Rnd_MK84, USAF_18Rnd_MK84, USAF_24Rnd_MK84`  
Ammo: `USAF_MK84_Bo`  
### Mk-84AIR
Weapon: `USAF_MK84AIR_Launcher`  
Magazines: `USAF_PylonRack_1Rnd_MK84AIR, USAF_1Rnd_MK84AIR, USAF_8Rnd_MK84AIR, USAF_16Rnd_MK84AIR, USAF_18Rnd_MK84AIR, USAF_24Rnd_MK84AIR`  
Ammo: `USAF_MK84AIR_Bo`  
### BDU-56LD
Weapon: `USAF_MK84T_Launcher`  
Magazines: `USAF_PylonRack_1Rnd_MK84T, USAF_1Rnd_MK84T, USAF_8Rnd_MK84T, USAF_16Rnd_MK84T, USAF_18Rnd_MK84T, USAF_24Rnd_MK84T`  
Ammo: `USAF_MK84T_Bo`  
### BDU-56HD
Weapon: `USAF_MK84TAIR_Launcher`  
Magazines: `USAF_PylonRack_1Rnd_MK84TAIR, USAF_1Rnd_MK84TAIR, USAF_8Rnd_MK84TAIR, USAF_16Rnd_MK84TAIR, USAF_18Rnd_MK84TAIR, USAF_24Rnd_MK84TAIR`  
Ammo: `USAF_MK84TAIR_Bo`  
### GBU-43/B
Weapon: `USAF_MOAB_Launcher`  
Magazines: `1Rnd_GBU43_USAF, USAF_PylonRack_1Rnd_GBU43`  
Ammo: `USAF_GBU43`  
### M61A2 Vulcan
Weapon: `USAF_M61A2`  
Magazines: `USAF_20mm_M61A2`  
Ammo: `USAF_M61A2`  