This document divides the API into three categories, [sensing](#sensing) (reading from the eve online client) and [acting](#acting) (simulate input to the eve online client) and [IDE](#ide).

# Sensing #
The framework preprocesses the data read from the eve online client. When reading from the eve online client, you can choose whether to read the raw or the preprocessed data. There are three different stages of processing and each one is represented by a property on the `Sanderling` object:

- `Sanderling.MemoryMeasurement`: returns the unprocessed data.
- `Sanderling.MemoryMeasurementParsed`
- `Sanderling.MemoryMeasurementAccu`: this returns data collected and connected from multiple points in time.

## API Explorer ##
The API Explorer offers an easy way to find the sensor data you are looking for. It shows the available data from the last measurement in a hierarchical view.

![](image/apiexplorer.png)


# Acting #
## Mouse Input ##
The functions to simulate a mouse input take arguments of type `IUIElement` to describe the UIElements to act on. The Framework will move the mouse to a random point on the UIElement that is not occluded by other UIElements.

Functions to use the mouse:

- `Sanderling.MouseMove(IUIElement Destination)`
- `Sanderling.MouseClickLeft(IUIElement Destination)`
- `Sanderling.MouseClickRight(IUIElement Destination)`
- `Sanderling.MouseDragAndDrop(IUIElement ElementToDrag, IUIElement Destination, MouseButtonIdEnum = MouseButtonIdEnum.Left)`:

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