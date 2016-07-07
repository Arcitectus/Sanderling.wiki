This document gives more details about some of the most used portions of the memory measurement. The types and members explained here are the one obtained from the [`Sanderling.Parse.IMemoryMeasurement` interface](https://github.com/Arcitectus/Sanderling/blob/master/src/Sanderling/Sanderling/Parse/MemoryMeasurement.cs).

## context menu ##
TODO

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

