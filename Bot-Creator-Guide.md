Sanderling offers various ways to create eve online bots:

## using the BotSharp script development environment ##
If you are not familiar with visual studio or programming, this is the recommended way since it is the easiest way to start.
To create a bot, download the latest release of the Sanderling executable from the releases page and continue on the [[Getting Started|Getting Started]] and [[Script Engine|Script Engine]] wiki pages.
<br>
The downloaded executable file contains sample scripts for example for mining or traveling which demonstrate how to go about typical tasks.
There is also a section in the forum containing scripts developed by other users at [http://forum.botengine.de/cat/user-submitted-scripts/](http://forum.botengine.de/cat/user-submitted-scripts/) 


## using the .NET API ##
Reading information from the eve online clients' memory is the core feature of Sanderling, everything else can be customized.
At `src/sample/sample.sln` the Sanderling repository contains a visual studio solution which demonstrates this, containing only code needed to read from the eve online client.
In addition to memory reading, the following functions are available:

- parsing the data coming from the memory reading API (`Sanderling.Parse` namespace).
- tools for working with CLR object graphs such as the data from the memory reading API: visualization using [WPF](https://msdn.microsoft.com/library/mt149842.aspx) and de-/serialization.
- sending input to the eve online client over the windows desktop (building on the [InputSimulator](https://www.nuget.org/packages/InputSimulator/) interface).


### memory reading bot at runtime ###
![](image/Sanderling.overall.runtime.halb.png)

The image above illustrates interactions between the parts that make up a botting solution at runtime.
The interface used by the bot for memory reading is implemented as the .NET type `Sanderling.SimpleInterfaceServerDispatcher`.

#### steps to set up memory reading ####

- Add the assembly references from the sample application to your application. If those assemblies are missing, the memory reading might fail.
- Create an instance of `Sanderling.SimpleInterfaceServerDispatcher` which is further referred to as `sensorServerDispatcher` and set its `LicenseClientConfig` property to configure license information including server address, license key and service version id:

```c#

var licenseClientConfig = new LicenseClientConfig
{
	ApiVersionAddress = Config.LicenseServerAddress,
	Request = new AuthRequest
	{
		ServiceId = Config.ServiceId,
		LicenseKey = Config.LicenseKey,
		Consume = true,
	},
};

var sensorServerDispatcher = new SimpleInterfaceServerDispatcher
{
	LicenseClientConfig = licenseClientConfig,
};

```

- Call its method `CyclicExchangeStart` to start communications with the license server:

```c#

sensorServerDispatcher.CyclicExchangeStart();
```

- To obtain a memory measurement, call the extension method `MeasurementTakeNewRequest` on the `sensorServerDispatcher.InterfaceAppManager` and pass the process id of the eve online client process as the argument:

```c#

var response = sensorServerDispatcher?.InterfaceAppManager?.MeasurementTakeNewRequest(your_eve_online_clients_process_id);
```
 
With the first request for a given process, the memory reading service starts a setup for the choosen process which takes about 15 seconds. After this setup has finished, the return value from this method contains the [[`IMemoryMeasurement`|Bot API]] with the memory contents. See the [[Bot API|Bot API]] page for an explanation of the memory measurement received here.
