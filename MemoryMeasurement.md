This document gives more details about some of the most used portions of the memory measurement. The types and members explained here are the one obtained from the [`Sanderling.Parse.IMemoryMeasurement` interface](https://github.com/Arcitectus/Sanderling/blob/master/src/Sanderling/Sanderling/Parse/MemoryMeasurement.cs).

## Menu ##
This is the context menu which is an indispensable constituent of the eve online UI and used for many tasks. The `Menu` property of the `IMemoryMeasurement` contains the set of the visible menus.
The screenshot below shows the menus from two measurements. For each measurement the interesting portion of the screenshot and a corresponding view of the [API Explorer](Bot API#api-explorer) are shown.
`MenuEntry`s are usually identified by the Text they contain.
![](./image/memory.measurement/menu.transit.png)

## list view ##
List views are very popular as well. Places where they are used include:

- [overview](https://github.com/Arcitectus/Sanderling/blob/master/src/Sanderling/Sanderling/Parse/Overview.cs)
- [inventory](https://github.com/Arcitectus/Sanderling/blob/master/src/Sanderling.Interface/Sanderling.Interface/MemoryStruct/Inventory.cs)
- probe scanner
- people & places
- fitting management

List views in the memory measurement implement the [`IListViewAndControl` interface](https://github.com/Arcitectus/Sanderling/blob/master/src/Sanderling.Interface/Sanderling.Interface/MemoryStruct/ListView.cs). This interface has three properties:

- `ColumnHeader`: the set of headers of the columns. In some cases the view can be sorted by clicking on a column header.
- `Scroll`: UIElements used for scrolling through the list.
- `Entry`: the set of entries visible in the list view. For example, in the inventory, each entry corresponds to an item stack.

## ship UI ##
TODO

