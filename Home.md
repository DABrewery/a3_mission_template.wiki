# Template function documentation

## How to use
1. Copy the /functions directory and CfgFunctions.hpp to your mission root folder
2. Call the needed function in your scripts, init files, init attribute of Eden, etc. with `[arg]int_fnc_functionName`

OR

Click on the button *Use this template* on the code main page of this repository

## List of functions
* `/functions/fleeing/fn_doFleeing.sqf`and `fn_fleeing.sqf` : written by [GIE] Gavin "Morbakos" Sertix, force some units to flee the fight under certain conditions
* `/functions/logistic/fn_cargoVehicle.sqf` : helper to load the cargo of an existing vehicle
* `/functions/logistic/fn_refuelTank.sqf`:  refuel the tank of a fuel transport vehicle from a fuel station
* `/functions/logistic/misc/fn_findClearZoneInArea.sqf` : written by [GIE] Gavin "Morbakos" Sertix, help to find a zone clear of hostile units
* `/functions/logistic/misc/fn_probaChallenge` : throws a challenge repeatedly until success or end of parametered duration
* `/functions/logistic/misc/fn_searchLight.sqf` : order a unit to use a searchLight to scan a zone until enemy detection
* `/functions/logistic/spawn_zone/fn_spawnFixedWeapons.sqf`: spawn a fixed weapon with probability and allow nearby units to use the weapon if it is not used
* `/functions/logistic/spawn_zone/fn_spawnGarnisons.sqf` : spawn units that garrison in a zone marker. Dependencies : Lucy (GdC_Lib)
and CBA
* `/functions/logistic/spawn_zone/fn_spawnMechInfantery.sqf` : spawn a group of infantry and its infantry fighting vehicle, load the infantery and transport it to a marker, unload the infantery and make it attack a position in coordination with its IFV. Dependencies : Lucy
* `/functions/logistic/spawn_zone/fn_spawnRdMPatrols.sqf` : spawn random patrols in a zone marker. Dependencies : Lucy and Pluto (GdC_Lib)
