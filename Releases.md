Releases can be downloaded from [https://github.com/Arcitectus/Sanderling/releases](https://github.com/Arcitectus/Sanderling/releases).

## Identifying releases
The version is displayed in the "About" tab. The version id showed there corresponds with the version ids used on the releases page.  

![UI About.Version](image/about.versionid.png)

# History/Changelog

## release v15.10.27 ##
* bugfix: Window members where not included in `IWindowAgentDialogue`.
* feature: added parsing of mission information in agent dialogue window (shown in screenshot). This includes the objectives (with locations and items) and rewards of the mission. To see all the available properties, select an agent dialogue window in the API Explorer in the `MemoryMeasurementParsed` branch.
* new scripting features:
 * added recommendations window (screenshot) which helps you to choose from commands available in the current context.
 * new `Break` command on Host interface to interrupt script execution from script until user continues.
 * the `HostSanderling` symbol was abbreviated to `Sanderling`. You don't have to adjust existing scripts because the old identifier is still present as an alias.


![new properties on IWindowAgentDialogue.](image/change/15.10.27.apiexplorer.mission.png)

![recommendation window in scripteditor.](image/change/15.10.27.scripteditor.recommendation.png)

