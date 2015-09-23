## Common Modifications

There are some modifications that you may have to make in order to get certain scripts to work correctly with the type of mission you are making. If you are trying to change something and the stuff below doesn't make sense, try looking at the comments in the header of the file you are working on. 

#### Loading Screen Information

If you want to change the information displayed during the loading screen you can edit it in the `description.ext` file. The lines you want to edit are lines 8-10. Go ahead and replace the author name with your own name, the `onLoadName` with a name for your mission, and `OnLoadMission` with a brief description of what your mission is about. 

#### Customizing Loadouts & Using Premade Loadouts

The default loadout that comes with the template uses vanilla weapons as well as uniforms from `@KMNP`. If you would like to use something different then you will have to edit each loadout file to meet your needs. Don't forget that if you change a unit's weapon you will probably need to change the ammunition given to the unit as well. Make sure not to overload units with too many items or they will get fatigued too quickly. If your changes are as simple as changing the uniforms, vests and backpacks it is fairly easy to use `Notepad++` and open all of the loadouts at once to quickly replace the class names with the new ones.

If you need a starting point there are premade loadouts included with the template in the `Premade Loadouts` folder. Within that folder are other folders named after the mods which the loadouts are dependant upon. Within THAT folder should be more folders which will be named along the lines of `Camouflage 1 v Camouflage 2`. The name on the left is the camouflage type that the BLUFOR forces wear and the name on the right is the camouflage that the OPFOR forces wear. If you would like to use one of these loadouts in your mission you can just open the folder and use the `loadout` folder within to overwrite the `loadout` folder located at `scripts\bc_scripts\loadout\`. You can use them as is or customize them however you'd like. It's your mission.

##### Giving MG Teams a Leader

If you would like for MG Teams in your mission to have access to GPS as well as radios (when radios are restricted to Team Leaders++) an easy way to do it is to replace the Assistant Gunner in the MG teams with a Team Leader. All of the premade loadouts contain a file named `SIDE_MGTL.sqf` located at `scripts\bc_scripts\loadouts\units\` which has a loadout already made for an MG Team Leader. You will need to open `setLoadout.sqf` in the `scripts\bc_scripts\loadouts` folder and edit the line for `case "O_Soldier_lite_F":` (or `case "B_Soldier_lite_F":` depending on which side you are editing) and change the file name from `Red_AG.sqf` to `Red_MGTL.sqf` but leave the rest of the file path alone.

Once that's done, head into the editor and replace the `Heavy Gunner` classes with `Rifleman (Light)` classes and vice versa. If you just switch their ranks to change the `Rifleman (Light)` class to become the group leader they will be out of order in the slotting screen. Make sure you change the unit's description to Team Leader or Machine Gunner depending on what they are going to be. The description is what people will see in the slotting screen.

#### Adding Vehicle Markers

To add GPS markers to vehicles in your mission you will need to name the vehicles in the editor and decide which sides should be able to see those markers on the map. Open the script located at `\scripts\bc_scripts\gpsmarkers\client.sqf` within your mission folder. If you want to have the vehicle visible to only BLUFOR add the name of the vehicle to `_westVehArray` on line 35 of that file. When your done line 35 should look like this:

`_westVehArray = [myVehicle];`

If you want to add multiple vehicles to be visible to BLUFOR then it would look like this:

`_westVehArray = [myFirstVehicle,mySecondVehicle];`

If you want the vehicle(s) to be visible to OPFOR instead then add the names to `_eastVehArray` on line 36 in the same fashion. 


###### Prettier Vehicle Names

If you followed the above example and added a vehicle to your mission it's marker would display as `myVehicle`. Since that looks silly you are able to add a custom name for your vehicle by adding the following line to it's initialization field in the editor:

`this setVariable ["bc_MarkerName", "My Custom Vehicle Text"];`

This will make the marker for the vehicle display as `My Custom Vehicle Text` on the map. Go ahead and change that to whatever callsign you want. 

#### Vehicle TFAR Radios

Every vehicle has a radio for whichever side it is assigned to when it is crewed. This is a problem for vehicles like the armed Offroad truck with a .50 cal since that truck only comes in a BLUFOR version. If you want players to use a vehicle from a different side you should either remove the other side's radio from that vehicle or replace it with the radio of the correct side.

To remove the radio from a vehicle just add the following line to it's initialization field in the editior:

`this setVariable ["tf_hasRadio", false, false];`

If you want to replace the radio with the correct radio for a side then use the following command in the vehicle's initialization field in the editor: 

`this setVariable ["tf_side", side, true];`

Replace the word side in the above with either `west`, `east`, or `guer` depending on which side you would like to have use the vehicle.

#### Adding TFAR Backpack Radios

If you would like for certain people to have backpack radios instead of just the invisible radios that they would get by default you will have to edit the loadout files in `scripts\bc_scripts\loadout\units\`. You will have to do this for each unit you want to have a backpack radio.

By default there is a parameter in the slotting screen (defined in `description.ext`) which lets an admin choose which units get radios or not. If this variable is not present in the `description.ext` then it will default to `0`. The possible values for this variable are:

	s_loadout_radio = 0 //Everybody gets a radio
	s_loadout_radio = 1 //Only team leaders and up get a radio
	s_loadout_radio = 2 //Only squad leaders and up get a radio
	s_loadout_radio = 3 //Nobody gets a radio
	
To comply with this variable your unit will need to meet all conditions appropriate for it. If your unit is a squad leader it will need to get a radio whenever `s_loadout_radio` is equal to anything but `3`. To do this you would use the code below (modifying the backpacks added of course):

	if (s_loadout_radio != 3) then {
		player addBackpack "tf_rt1523g_big_bwmod_tropen";
	} else {
		player addBackpack "B_AssaultPack_rgr";
	};

That will add a backpack radio to the unit as long as `s_loadout_radio` is not equal to `3`. If it is equal to `3` then it will give the unit another backpack so it is still able to hold items. 

If your unit is a Team Leader he will only meet the requirements for a radio when `s_loadout_radio` is equal to `0`, or `1`. Any other time the unit will not get a radio. If your unit is a Team Leader you will want to use code similar to the following:

	if ((s_loadout_radio == 0) or (s_loadout_radio == 1)) then {
		player addBackpack "tf_rt1523g_big_bwmod_tropen";
	} else {
		player addBackpack "B_AssaultPack_rgr";
	};
	
Keep in mind that the TFAR backpack radios are a lot heavier than standard backpacks so you may wish to edit the unit's gear depending on which backpack they are getting.