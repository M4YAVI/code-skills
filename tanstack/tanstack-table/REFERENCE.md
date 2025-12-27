# TanStack Table React API Reference

## Core Hook

### useReactTable

Creates a table instance with all APIs and state.

```tsx
import { useReactTable, getCoreRowModel } from '@tanstack/react-table'

const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  // ...other options
})
```

#### Required Options

| Option | Type | Description |
|--------|------|-------------|
| `data` | `TData[]` | Array of row data objects |
| `columns` | `ColumnDef<TData>[]` | Column definitions |
| `getCoreRowModel` | `() => RowModel` | Core row model factory |

#### Feature Row Models

| Option | Import | Description |
|--------|--------|-------------|
| `getSortedRowModel` | `getSortedRowModel()` | Client-side sorting |
| `getFilteredRowModel` | `getFilteredRowModel()` | Client-side filtering |
| `getPaginationRowModel` | `getPaginationRowModel()` | Client-side pagination |
| `getExpandedRowModel` | `getExpandedRowModel()` | Row expanding |
| `getGroupedRowModel` | `getGroupedRowModel()` | Row grouping |
| `getFacetedRowModel` | `getFacetedRowModel()` | Faceted values |
| `getFacetedUniqueValues` | `getFacetedUniqueValues()` | Unique faceted values |
| `getFacetedMinMaxValues` | `getFacetedMinMaxValues()` | Min/max faceted values |

---

## Column Definition Types

### createColumnHelper

Type-safe column definition helper.

```tsx
import { createColumnHelper } from '@tanstack/react-table'

const columnHelper = createColumnHelper<Person>()
```

### Accessor Column

```tsx
columnHelper.accessor('firstName', {
  id: 'firstName',           // Optional if using key accessor
  header: 'First Name',      // String or render function
  cell: info => info.getValue(),
  footer: props => props.column.id,
  
  // Sorting
  enableSorting: true,
  sortingFn: 'alphanumeric', // Built-in or custom
  sortDescFirst: false,
  invertSorting: false,
  
  // Filtering
  enableColumnFilter: true,
  filterFn: 'includesString',
  
  // Sizing
  size: 150,
  minSize: 50,
  maxSize: 500,
  enableResizing: true,
  
  // Visibility
  enableHiding: true,
  
  // Pinning
  enablePinning: true,
})
```

### Display Column

```tsx
columnHelper.display({
  id: 'actions',  // Required for display columns
  header: 'Actions',
  cell: ({ row }) => <button>Edit {row.original.name}</button>,
})
```

### Group Column

```tsx
columnHelper.group({
  id: 'name',
  header: 'Name',
  columns: [
    columnHelper.accessor('firstName', { header: 'First' }),
    columnHelper.accessor('lastName', { header: 'Last' }),
  ],
})
```

---

## Table Instance APIs

### Core APIs

```tsx
table.getHeaderGroups()       // Get header groups for rendering
table.getRowModel()           // Get current row model
table.getCoreRowModel()       // Get unprocessed row model
table.getState()              // Get current table state
table.reset()                 // Reset all state
```

### Row APIs

```tsx
row.id                        // Unique row ID
row.original                  // Original data object
row.index                     // Row index
row.getVisibleCells()         // Get visible cells
row.getIsSelected()           // Check if selected
row.toggleSelected()          // Toggle selection
row.getCanSelect()            // Check if selectable
row.getIsExpanded()           // Check if expanded
row.toggleExpanded()          // Toggle expanded
row.getCanExpand()            // Check if expandable
row.subRows                   // Sub-rows (if any)
row.depth                     // Nesting depth
```

### Column APIs

```tsx
column.id                           // Column ID
column.getCanSort()                 // Check if sortable
column.getIsSorted()                // 'asc' | 'desc' | false
column.toggleSorting()              // Toggle sort
column.getToggleSortingHandler()    // Event handler for sorting
column.getCanFilter()               // Check if filterable
column.getFilterValue()             // Get filter value
column.setFilterValue(value)        // Set filter value
column.getCanHide()                 // Check if hideable
column.getIsVisible()               // Check visibility
column.toggleVisibility()           // Toggle visibility
column.getSize()                    // Get current size
column.getCanResize()               // Check if resizable
column.getIsResizing()              // Check if being resized
```

### Header APIs

```tsx
header.id                           // Header ID
header.column                       // Associated column
header.colSpan                      // Column span
header.isPlaceholder                // Is placeholder header
header.getContext()                 // Get render context
header.getSize()                    // Get header size
header.getResizeHandler()           // Mouse/touch resize handler
```

### Cell APIs

```tsx
cell.id                             // Cell ID
cell.getValue()                     // Get cell value
cell.getContext()                   // Get render context
cell.column                         // Associated column
cell.row                            // Associated row
```

---

## State Types

### SortingState

```tsx
type SortingState = Array<{
  id: string
  desc: boolean
}>
```

### ColumnFiltersState

```tsx
type ColumnFiltersState = Array<{
  id: string
  value: unknown
}>
```

### PaginationState

```tsx
type PaginationState = {
  pageIndex: number
  pageSize: number
}
```

### RowSelectionState

```tsx
type RowSelectionState = Record<string, boolean>
// { '0': true, '2': true } - rows 0 and 2 selected
```

### ColumnVisibilityState

```tsx
type ColumnVisibilityState = Record<string, boolean>
// { 'columnId': false } - column hidden
```

### ExpandedState

```tsx
type ExpandedState = Record<string, boolean> | true
// true = all expanded, or specific row IDs
```

---

## Sorting Functions

| Function | Description |
|----------|-------------|
| `alphanumeric` | Mixed alphanumeric, case-insensitive |
| `alphanumericCaseSensitive` | Mixed alphanumeric, case-sensitive |
| `text` | Text only, case-insensitive |
| `textCaseSensitive` | Text only, case-sensitive |
| `datetime` | Date objects |
| `basic` | Simple `a > b` comparison |

### Custom Sorting Function

```tsx
const customSort: SortingFn<Person> = (rowA, rowB, columnId) => {
  return rowA.original.priority - rowB.original.priority
}

// Usage in column
columnHelper.accessor('priority', {
  sortingFn: customSort,
})
```

---

## Filter Functions

| Function | Description |
|----------|-------------|
| `includesString` | Case-insensitive string includes |
| `includesStringSensitive` | Case-sensitive string includes |
| `equalsString` | Case-insensitive string equals |
| `equalsStringSensitive` | Case-sensitive string equals |
| `arrIncludes` | Array includes value |
| `arrIncludesAll` | Array includes all values |
| `arrIncludesSome` | Array includes some values |
| `equals` | Strict equality (`===`) |
| `weakEquals` | Loose equality (`==`) |
| `inNumberRange` | Number in [min, max] range |

### Custom Filter Function

```tsx
const startsWithFilter: FilterFn<Person> = (row, columnId, filterValue) => {
  const value = row.getValue(columnId) as string
  return value.toLowerCase().startsWith(filterValue.toLowerCase())
}

// Usage in column or table
columnHelper.accessor('name', {
  filterFn: startsWithFilter,
})

// Or globally
const table = useReactTable({
  filterFns: { startsWith: startsWithFilter },
})
```

---

## flexRender

Render cell/header content safely.

```tsx
import { flexRender } from '@tanstack/react-table'

// In header
{flexRender(header.column.columnDef.header, header.getContext())}

// In cell
{flexRender(cell.column.columnDef.cell, cell.getContext())}

// In footer
{flexRender(footer.column.columnDef.footer, footer.getContext())}
```

---

## Table Options Reference

```tsx
const table = useReactTable({
  // Required
  data: TData[],
  columns: ColumnDef<TData>[],
  getCoreRowModel: getCoreRowModel(),
  
  // State
  state: { sorting, pagination, columnFilters, ... },
  initialState: { sorting: [...], ... },
  
  // State handlers
  onSortingChange: setSorting,
  onPaginationChange: setPagination,
  onColumnFiltersChange: setColumnFilters,
  onRowSelectionChange: setRowSelection,
  onColumnVisibilityChange: setColumnVisibility,
  onExpandedChange: setExpanded,
  onGlobalFilterChange: setGlobalFilter,
  
  // Manual modes (server-side)
  manualPagination: boolean,
  manualSorting: boolean,
  manualFiltering: boolean,
  pageCount: number,  // Required for manualPagination
  
  // Features
  enableSorting: boolean,
  enableFilters: boolean,
  enableColumnFilters: boolean,
  enableGlobalFilter: boolean,
  enableRowSelection: boolean | ((row) => boolean),
  enableMultiRowSelection: boolean,
  enableSubRowSelection: boolean,
  enableColumnResizing: boolean,
  enableHiding: boolean,
  enableExpanding: boolean,
  
  // Customization
  defaultColumn: Partial<ColumnDef<TData>>,
  getRowId: (row, index, parent?) => string,
  getSubRows: (row) => TData[] | undefined,
  filterFns: Record<string, FilterFn>,
  sortingFns: Record<string, SortingFn>,
  globalFilterFn: FilterFn | string,
  columnResizeMode: 'onChange' | 'onEnd',
  columnResizeDirection: 'ltr' | 'rtl',
})
```
