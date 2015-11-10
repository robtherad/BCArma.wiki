## Default Modules
Everything that is included by default in the template.

### core

##### killdisplay

The server side portion of this script adds an event handler to every player. This eventhandler triggers the other part of the script which keeps track of who the player kills and who the player is killed by. When the player dies this information will be displayed in the chat in the bottom left.

##### nametags

Runs locally and gets the name of the person that the player is looking at. Only displays that name if the two of them are on the same team.

##### rating

This script makes sure a player's side never changes no matter what he does.

### endconditions

This script is a server side script that continuously loops to check if the conditions for ending a mission are met. The script will NOT automatically end the mission when these conditions are met but will instead show a hint to inform all players. Conditions are:

* All BLUFOR are dead.
* All OPFOR are dead.
* There are 15 minutes before time runs out.
* Time has run out.
* Time has run out X minutes ago.

There is also a client side portion to this script that waits until the player is a spectator and then displays a timer on the bottom right of the players screen indicating approximately how much time is left in the mission.

### gpsmarkers

This script is a client side script that will generate markers for every group on the server. First it iterates through all groups and creates markers for each of them. Then it iterates through objects (which are intended to be vehicles) that are set in the arrays for each side (_westVehArray and _eastVehArray). If those arrays are empty then that part will be skipped. All markers that are created are invisible by default.

After a few seconds the main loop starts and continuously checks to see if the local player has a GPS. If he does, it will update the markers for all groups on the players side as long as somebody in that group has a GPS. The marker will always be attached to a unit in the group that has the GPS device even if he is not the leader although it will prefer to attach to the leader. If nobody in a group has a GPS then the marker will be at the last location a unit in that group had a GPS at.

If a unit with a marker attached to himself gets into a vehicle that has a marker, his groups marker will disappear and his group's title will be merged with the title of the vehicle. This keeps markers from being displayed on top of one another and makes it easy to tell where a group is and if they are in control of a vehicle.

### loadout

Runs locally and checks the unit type of the player to figure out which loadout to give him. Loadouts remove all of a player's items and then give him new items.

### radios

The server generates two random numbers which are both between 30 and 80 and broadcasts them to all clients. Clients run a script which uses those random numbers to plan out a radio network for teams. Uses the F3 groupID's to determine which group a player is in.

---

## Non-Default Modules
Anything that isn't run by default in the template.

### randomstart

If the player is on a predefined team the script will get the player's relative position to a marker called `placemark` and save it. It will then teleport the player to the same position relative to a marker that is randomly selected by the server from a predefined list of markers.

### sectors

Uses triggers placed in the editor to create sectors for players to capture. It keeps track of points earned by teams for holding these sectors and displays them to players through markers on the map as well as through hints at certain times. It can handle as many sectors as you want although with the way the script sleeps as it iterates I wouldn't recommend having more than 7-8 capture points or players will notice a considerable delay between capturing sectors and gaining points. 

This script will activate a certain function in the `endconditions` script that will display the points that teams currently have whenever one of the conditions of that script is met. This way, since spectators cannot see markers, the admin can tell who is supposed to win if time runs out and the admin is dead.