1.0.9
---
`Jun. 29 2015`

##### New:
- Export to Excel
- Ctrl+click on field header to expand/collapse all values
- Configuration options:
    - `canMoveFields`: whether or not fields can be moved at runtime
    - `toolbar { visible: bool }`: whether or not to show toolbar
    - `rowSettings` : global row fields settings
    - `columnSettings`: global column fields settings

- Toolbar:
    - Expand/collapse all rows/columns
    - Show/hide row/column subtotals
    - Show/hide row/column grandtotal
    - Export to Excel

##### Fixed bugs: 
- [Issue #12](https://github.com/nnajm/orb/issues/12): Header-col getting larger when click on a field button
- [Issue #13](https://github.com/nnajm/orb/issues/13): aggregateFunc option of Field not working
- [Issue #14](https://github.com/nnajm/orb/issues/14): Use of custom aggregation function displays wrong name
- [Issue #16](https://github.com/nnajm/orb/issues/16): Pivot table displays empty instead of zero by default
- [Issue #19](https://github.com/nnajm/orb/issues/19): Drill down: empty grid when data source is an array of objects bug 
- [Issue #23](https://github.com/nnajm/orb/issues/23): JavaScript error when dataSource is an empty array


1.0.8
---
`Mar. 08 2015`
- Enhanced scrolling: fixed row headers when scrolling horizontally, fixed column headers when vertically.
- Added filter clear button

1.0.7
---
`Jan. 23 2015`
- Visual filters
- Visual theme (supports bootstrap)

1.0.6 (beta)
-----
`Jan. 01 2015`
- Drill down (cell double click)

1.0.5 (beta)
-----
`Dec. 30 2014`
- Drag'n'drop to move fields
- Click to sort
- Multiple data fields support
- Data headers location
- Grand totals & Sub totals
- Sub totals expand/collapse
- Sub totals visibility & collapsed state
- Grand totals visibility
- Data cells aggregate & format functions