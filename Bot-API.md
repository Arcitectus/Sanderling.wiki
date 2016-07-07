This document divides the API into three categories, [sensing](#sensing) (reading from the eve online client) and [acting](#acting) (simulate input to the eve online client) and [IDE](#ide).

# Sensing #
## the `MemoryMeasurement` ##
The framework reads data from the eve online clients memory in batches called "MemoryMeasurement"s. Each of those measurements contains all the data that can be obtained by the framework. The data is made available for bots in the form of a graph of CLR objects of various types which reflect the different types of objects found in the eve online client. For example, there is an interface ['IShipUi'](https://github.com/Arcitectus/Sanderling/blob/master/src/Sanderling.Interface/Sanderling.Interface/MemoryStruct/ShipUi.cs) which represents the ship UI in game. This type has properties that point for example to the hitpoints and to the modules of the ship.

All the data in the last measurement can be accessed from the property `Sanderling.MemoryMeasurementParsed`.
The value behind this property also contains the properties `Begin` and `End` which describe the timespan (milliseconds) in which the measurement was taken. For an example of how a measurement can look like, see the screenshot in the [API Explorer](#api-explorer) section.

There are multiple ways to explore the available data structures:

- the [MemoryMeasurement](#memorymeasurement) page contains details for portions of the measurement.
- [API Explorer](#api-explorer)
- [completion suggestions in the IDE](Script Engine)
- reading the source code of the types in the namespaces [`Sanderling.Interface.MemoryStruct`](https://github.com/Arcitectus/Sanderling/tree/master/src/Sanderling.Interface/Sanderling.Interface/MemoryStruct) and [`Sanderling.Parse`](https://github.com/Arcitectus/Sanderling/tree/master/src/Sanderling/Sanderling/Parse).


## API Explorer ##
The API Explorer offers an easy way to find the sensor data you are looking for. It shows the live data from the last measurement in a treeview.

![](image/apiexplorer.png)


# Acting #
## Mouse Input ##
The functions to simulate a mouse input take arguments of type `IUIElement` to describe the UIElements to act on. The Framework will move the mouse to a random point on the UIElement that is not occluded by other UIElements.

Functions to use the mouse:

- `Sanderling.MouseMove(IUIElement Destination)`
- `Sanderling.MouseClickLeft(IUIElement Destination)`
- `Sanderling.MouseClickRight(IUIElement Destination)`
- `Sanderling.MouseDragAndDrop(IUIElement ElementToDrag, IUIElement Destination, MouseButtonIdEnum = MouseButtonIdEnum.Left)`:

## Keyboard Input ##
Functions to simulate input from the keyboard:

### KeyboardPress ###
`Sanderling.KeyboardPress(VirtualKeyCode Key)`

simulates pressing a single key.

### KeyboardPressCombined ###
`Sanderling.KeyboardPressCombined(IEnumerable<VirtualKeyCode> SetKey)`

simulates pressing multiple keys at the same time.

**Examples:**
```c#
Sanderling.KeyboardPressCombined(new[]{ VirtualKeyCode.LMENU, VirtualKeyCode.F4});	// ALT + F4

Sanderling.KeyboardPressCombined(new[]{ VirtualKeyCode.LCONTROL, VirtualKeyCode.F4});	// CTRL + F4
```
### TextEntry ###
`Sanderling.TextEntry(string Text)`

Enters the given string. Can be used for example with the filter in the inventory.
example:
```c#
Sanderling.TextEntry("some text");
```

# IDE #
## Log ##
```c#
Host.Log("custom log message");`
```

Writes a message to the log visible in the IDE.

## Break ##
```c#
Host.Break();
```

Interrupts execution of the script until user continues.

## Delay ##
```c#
Host.Delay(4000); // wait four seconds
```

Delays script execution by the passed amount of milliseconds.

![](image/scriptengine.log.break.delay.png)