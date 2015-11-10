# Choosing a Map

If you want to make your mission on an island other than Altis you will need to change the island extension on the mission folder to match the island that you want to play on. To find any island's extension just load up that island in the editor and save a blank mission that uses that island. So, if I wanted to use the template to make a mission on United Sahrani I would change the name of the template mission to `ADV_120[BC]MissionTemplate.Sara_dbe1`. Then in the editor I would go to United Sahrani and I would be able to load up the template mission.


# Setting up the Scenario


### AO Limit

![AO Limit Trigger Location](http://i.imgur.com/Pqg3nB9.png)

Find the AO limit triggers and move them to where you want your mission to take place. These triggers will warn and then kill any players who attempt to leave their area. Adjust the size and shape of the triggers as needed. Make sure you create a marker that matches the edges of the trigger area so that players know the area where they are allowed to move.


### Objective

What do you want the players to do during your mission? The template comes with two pre-set options for objectives. There is a simple sector and there are different types of destroyable objectives. The simple sector can be placed anywhere within your AO as either a neutral objective or as an objective for a team to defend. Check inside the different pieces and play around with what options you can change. The objectives are most suitable for an attack/defense mission since they don't check to see which team destroyed them. You might also be interested in the [sector control module].

Of course, you don't have to use any of those if you don't want to. You don't even ~need~ an objective beyond 'Kill the other team.' if you really want. Although, I don't recommend that being the only objective because it doesn't give players an area to focus their fighting at. In most cases, after the first few minutes of skirmishing there will be players alive spread over the AO unable to really find each other beyond getting lucky.

Make sure you edit the objective module which is attached to each team and describe their mission.


### Player Slots

The template comes with two teams, OPFOR and BLUFOR, that each have 60 players. You may want to adjust the playable roles depending on your mission's objective or your preference for what assets the teams should have. You may want to have the MMG teams to have designated leaders or you may want to remove them entirely. It's all up to you. Just keep in mind that we usually play with infantry squads having 2 fireteams with 6 players each so most players will be more comfortable with a setup similar to that.


### Setting + Description

![Intel Button Location](http://i.imgur.com/zIOxDX5.png)

Now you may want to change the time of day from the default value of noon. If you are planning on making a night mission, the default template date at 2000 hours should be a moonlit night where visibility shouldn't cause people to jack up their gamma setting. Feel free to adjust the weather parameters to whatever you want. Then once you are done, in the Description field provide a brief description of your mission as well as anything important that should be known at the slotting screen. Important things would be ratio of attackers to defenders, if certain slots are the only ones able to crew assets, etc. Keep in mind that the text will get cut off at a certain point so be as brief as you can while still relaying the message.


### Saving

Now that you've got your scenario pretty much set up in the editor go ahead and save your mission. Don't hit the 'Save As' button, just hit the 'Save' button. Once you've done that go back to your missions folder and rename the mission from `ADV_120[BC]MissionTemplate.Sara_dbe1` to something else. Use the same format that the template mission came in. `ADV` is for an adversarial mission. `_120` is the playercount. To find your max player count, add up all the slots in your mission except for the two journalists that come with the template. `[BC]` indicates that it is a Bravo Company mission. After that, just put whatever name you want for your mission. Don't include any spaces and try to make it something short but descriptive so that your future self can remember what the mission is from just the name in 2-3 months.


# Script Configuration

### Loadouts

The loadout script checks to see what class the player is in the editor and if the player's class matches one of the defined classes it will remove all of a player's default gear and issue them new gear according to what is defined in the attached file. To edit player loadouts go to `f\loadout\fn_loadout_set.sqf` and find the file for the class you are looking for. All loadout scripts are located in `f\loadout\units`. 

To keep compatibility with the map, gps, and radio parameters present at the slotting screen please only assign such things if the correct variable is set for that player's role. 0 means everybody gets one of those items, 1 means only Team Leaders and Squad Leaders get those items, 2 means only Squad Leaders get those items, and 3 means nobody gets those items. If you don't want to make it compatible with those parameters please remove them from your missions description.ext so there is no confusion. If you are just going to use the premade loadouts provided with the template you don't have to worry about any of this as it's already set up for you.

To use the premade loadouts, open up the `Premade Loadouts` folder in the zip file you downloaded. Inside this folder are the names of the mods required for the loadouts within those folders. For example, if you use loadouts from the RHS folder the only required mod for those loadouts is going to be RHS. Find a loadout you want and then copy all the files to `f\loadout\units` in your mission's folder and overwrite the files that are currently in there. Then preview your mission to make sure the loadouts work properly. If you are previewing the mission in the editor don't freak out if the AI don't have the loadouts, the loadout script only works on players.

### Description.ext

This is a file in the root of your mission's folder that has some key information you will need to edit to personalize your mission. 

On line 4 you will want to set `maxPlayers` equal to the maximum number of players your mission supports. Include the journalists in this count.
On line 7 you may want to set `author` to your name.
On line 8 you will want to set `onLoadName` to the name of your mission except this time spaces are allowed between words.
On line 9 you will want to set `OnLoadMission` to a brief description of your mission.

### GPS Markers

This script allows players who have a GPS item equipped in their inventory to be able to see other players who also have a GPS item. If properly configured any vehicles in the mission that belong to a side will also be visible to players on that side. For now, there is no way to see another team's GPS markers.

To edit the settings for this script, find the settings file located at `f\gpsmarkers\settings.sqf`. The header of the file should tell you everything you need to know.

To disable this script, open up the `description.ext` file in the root of the mission's folder. Look in `Class Params {` for `class s_gps_markers {`. Set the class up with the following values `values[] = {0};`, `texts[]={"Disabled"};`,`default = 0;`. When you are done save the `description.ext` file and reload your mission in the editor. If you do not load the mission again the changes will not take effect. Test to make sure the GPS script isn't running by playing as a character with GPS and see if you can see any markers. If your game crashes you messed up something in the `description.ext` file.


### End Conditions

This script gives feedback to all players when certain conditions are met that would generally result in the mission being ended. There is a component that checks to see if a certain time limit has been reached as well as a component that checks if all players from a certain side have been killed. Depending on your scenario you may not want to have all present sides having their status checked.

To edit the settings for the part of the script that checks if players are alive or not, find the settings file at `f\endconditions\settings.sqf`. The header of the file should tell you everything you need to know about that.

To edit the settings for the part of the script that checks if a time limit has been reached or not, open the description.ext file in the root of your mission's folder and look for `Class Params {` and then find `class mission_runtime {` within it. Adjust the `values[]`, `texts[]` and `default` fields to match what you want to use for your mission. Keep in mind that for Friday Night Fights we try to keep the time limit for missions at around 45 minutes not including safestart, slotting, or briefing time.

# Finishing Up

Head back into the editor and load up your mission. Now click the Save-As button and select Export to Multiplayer. The mission will be packed into a single .pbo file. Your multiplayer missions folder should be located in your Arma 3 folder and then MPMissions.

Next, get in contact with Stardog and walk him through your mission. Once he's approved it and you've made sure everything is working properly, maybe we'll play it at Friday Night Fights!