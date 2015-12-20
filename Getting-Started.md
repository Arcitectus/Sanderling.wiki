## Setup ##
**follow these steps to start botting:**

- Start the eve online client and login to your account.
- Start the bot app. The bot will then search for and start reading from the eve online client process. This may take a few seconds.
- When the status icon in the "Interface" tab changes to green, the memory reading is working and the Bot can be started by pressing the "play" button in the "Bot" tab.

## Included Scripts ##
The download comes with included scripts:

* [**0km Auto Pilot** `travel.simple.cs`](https://github.com/Arcitectus/Sanderling/blob/master/src/Sanderling/Sanderling.Exe/sample/script/Travel.simple.cs): autopilot which travels along the route displayed in the Info Panel. It warps directly to the gates/stations to reduce travel time compared to the ingame auto pilot.
* [**Mining** `mine.ore.cs`](https://github.com/Arcitectus/Sanderling/blob/master/src/Sanderling/Sanderling.Exe/sample/script/Mine.ore.cs): mines ore from asteroids and warps between bookmarked mining site and station to unload.

To use one of the included scripts:

* switch to tab "Script Engine"->"edit script".
* in case a script is running, click the button "stop".
* delete the script in the editor.
* switch to tab "save / load" -> "load included script".
* select the script from the list on the left.
* click the button "insert selected script to editor"
* start the script by clicking the "play" button.

![load included script](image/IDE.loadincluded.png) 