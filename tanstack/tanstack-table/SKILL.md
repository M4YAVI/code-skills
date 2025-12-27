---
name: tanstack-table-react
description: Build powerful, headless data tables for React with TanStack Table. Use for sorting, filtering, pagination, row selection, column visibility, resizing, and virtualization. Covers useReactTable, column definitions, row models, and all core features.
---

# TanStack Table for React

TanStack Table is a headless UI library for building powerful tables and datagrids. It provides the logic, state management, and APIs while you provide the markup and styles.

## Installation

```bash
npm install @tanstack/react-table
```

## Core Philosophy

1. **Headless**: No DOM elements - you control all markup and styles
2. **Framework agnostic core**: Same APIs across React, Vue, Solid, Svelte
3. **TypeScript-first**: Full type inference from your data type
4. **Modular**: Only import row models for features you use

---

## Quick Start

```tsx
import {
  useReactTable,
  getCoreRowModel,
  flexRender,
  createColumnHelper,
} from '@tanstack/react-table'

type Person = {
  firstName: string
  lastName: string
  age: number
}

const columnHelper = createColumnHelper<Person>()

const columns = [
  columnHelper.accessor('firstName', {
    header: 'First Name',
    cell: info => info.getValue(),
  }),
  columnHelper.accessor('lastName', {
    header: 'Last Name',
  }),
  columnHelper.accessor('age', {
    header: 'Age',
  }),
]

function MyTable({ data }: { data: Person[] }) {
  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
  })

  return (
    <table>
      <thead>
        {table.getHeaderGroups().map(headerGroup => (
          <tr key={headerGroup.id}>
            {headerGroup.headers.map(header => (
              <th key={header.id}>
                {flexRender(header.column.columnDef.header, header.getContext())}
              </th>
            ))}
          </tr>
        ))}
      </thead>
      <tbody>
        {table.getRowModel().rows.map(row => (
          <tr key={row.id}>
            {row.getVisibleCells().map(cell => (
              <td key={cell.id}>
                {flexRender(cell.column.columnDef.cell, cell.getContext())}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  )
}
```

---

## Column Definitions

### Column Types

| Type | Description | Can Sort/Filter |
|------|-------------|-----------------|
| **Accessor** | Has data model, extracts values | ✅ Yes |
| **Display** | No data, for actions/checkboxes | ❌ No |
| **Grouping** | Groups other columns | ❌ No |

### Using Column Helper (Recommended)

```tsx
const columnHelper = createColumnHelper<Person>()

const columns = [
  // Accessor column (has data)
  columnHelper.accessor('firstName', {
    header: 'First Name',
    cell: info => info.getValue(),
    footer: props => props.column.id,
  }),
  
  // Accessor with function
  columnHelper.accessor(row => `${row.firstName} ${row.lastName}`, {
    id: 'fullName',
    header: 'Full Name',
  }),
  
  // Display column (no data)
  columnHelper.display({
    id: 'actions',
    header: 'Actions',
    cell: props => <button onClick={() => edit(props.row.original)}>Edit</button>,
  }),
  
  // Group column
  columnHelper.group({
    header: 'Name',
    columns: [
      columnHelper.accessor('firstName', { header: 'First' }),
      columnHelper.accessor('lastName', { header: 'Last' }),
    ],
  }),
]
```

---

## Sorting

```tsx
import { getSortedRowModel, SortingState } from '@tanstack/react-table'

const [sorting, setSorting] = useState<SortingState>([])

const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  getSortedRowModel: getSortedRowModel(),
  state: { sorting },
  onSortingChange: setSorting,
})

// In header
<th onClick={header.column.getToggleSortingHandler()}>
  {header.column.columnDef.header}
  {header.column.getIsSorted() === 'asc' ? ' 🔼' : ''}
  {header.column.getIsSorted() === 'desc' ? ' 🔽' : ''}
</th>
```

**Built-in Sorting Functions:** `alphanumeric`, `alphanumericCaseSensitive`, `text`, `textCaseSensitive`, `datetime`, `basic`

---

## Filtering

### Global Filtering

```tsx
import { getFilteredRowModel } from '@tanstack/react-table'

const [globalFilter, setGlobalFilter] = useState('')

const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  getFilteredRowModel: getFilteredRowModel(),
  state: { globalFilter },
  onGlobalFilterChange: setGlobalFilter,
})

// Search input
<input
  value={globalFilter}
  onChange={e => setGlobalFilter(e.target.value)}
  placeholder="Search..."
/>
```

### Column Filtering

```tsx
const [columnFilters, setColumnFilters] = useState<ColumnFiltersState>([])

const table = useReactTable({
  // ...
  state: { columnFilters },
  onColumnFiltersChange: setColumnFilters,
  getFilteredRowModel: getFilteredRowModel(),
})

// Per-column filter
<input
  value={(table.getColumn('firstName')?.getFilterValue() ?? '') as string}
  onChange={e => table.getColumn('firstName')?.setFilterValue(e.target.value)}
/>
```

**Built-in Filter Functions:** `includesString`, `equalsString`, `arrIncludes`, `equals`, `inNumberRange`

---

## Pagination

```tsx
import { getPaginationRowModel } from '@tanstack/react-table'

const [pagination, setPagination] = useState({
  pageIndex: 0,
  pageSize: 10,
})

const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  getPaginationRowModel: getPaginationRowModel(),
  state: { pagination },
  onPaginationChange: setPagination,
})

// Pagination controls
<button onClick={() => table.previousPage()} disabled={!table.getCanPreviousPage()}>
  Previous
</button>
<span>
  Page {table.getState().pagination.pageIndex + 1} of {table.getPageCount()}
</span>
<button onClick={() => table.nextPage()} disabled={!table.getCanNextPage()}>
  Next
</button>
<select
  value={pagination.pageSize}
  onChange={e => table.setPageSize(Number(e.target.value))}
>
  {[10, 20, 50].map(size => (
    <option key={size} value={size}>Show {size}</option>
  ))}
</select>
```

---

## Row Selection

```tsx
const [rowSelection, setRowSelection] = useState<RowSelectionState>({})

const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  state: { rowSelection },
  onRowSelectionChange: setRowSelection,
  enableRowSelection: true,
})

// Checkbox column
const selectColumn = columnHelper.display({
  id: 'select',
  header: ({ table }) => (
    <input
      type="checkbox"
      checked={table.getIsAllRowsSelected()}
      onChange={table.getToggleAllRowsSelectedHandler()}
    />
  ),
  cell: ({ row }) => (
    <input
      type="checkbox"
      checked={row.getIsSelected()}
      disabled={!row.getCanSelect()}
      onChange={row.getToggleSelectedHandler()}
    />
  ),
})

// Get selected rows
const selectedRows = table.getSelectedRowModel().rows
```

---

## Column Visibility

```tsx
const [columnVisibility, setColumnVisibility] = useState({
  lastName: false, // Hide by default
})

const table = useReactTable({
  // ...
  state: { columnVisibility },
  onColumnVisibilityChange: setColumnVisibility,
})

// Toggle visibility
<button onClick={() => table.getColumn('age')?.toggleVisibility()}>
  Toggle Age Column
</button>

// Or render all toggles
{table.getAllLeafColumns().map(column => (
  <label key={column.id}>
    <input
      type="checkbox"
      checked={column.getIsVisible()}
      onChange={column.getToggleVisibilityHandler()}
    />
    {column.id}
  </label>
))}
```

---

## Column Sizing & Resizing

```tsx
const table = useReactTable({
  // ...
  columnResizeMode: 'onChange', // or 'onEnd'
  defaultColumn: {
    size: 150,
    minSize: 50,
    maxSize: 500,
  },
})

// Apply sizes
<th style={{ width: header.getSize() }}>
  {header.column.columnDef.header}
  <div
    onMouseDown={header.getResizeHandler()}
    onTouchStart={header.getResizeHandler()}
    className={`resizer ${header.column.getIsResizing() ? 'isResizing' : ''}`}
  />
</th>
```

---

## Expanding Rows

```tsx
import { getExpandedRowModel } from '@tanstack/react-table'

// For nested data with subRows property
const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  getExpandedRowModel: getExpandedRowModel(),
  getSubRows: row => row.children, // access sub-rows
})

// Expander column
const expandColumn = columnHelper.display({
  id: 'expand',
  cell: ({ row }) => (
    row.getCanExpand() ? (
      <button onClick={row.getToggleExpandedHandler()}>
        {row.getIsExpanded() ? '▼' : '▶'}
      </button>
    ) : null
  ),
})
```

---

## Server-Side Operations

For server-side sorting/filtering/pagination, disable client-side processing:

```tsx
const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  manualPagination: true,  // Server handles pagination
  manualSorting: true,     // Server handles sorting
  manualFiltering: true,   // Server handles filtering
  pageCount: serverPageCount,
  state: { pagination, sorting, columnFilters },
  onPaginationChange: setPagination,
  onSortingChange: setSorting,
  onColumnFiltersChange: setColumnFilters,
})

// Use state to fetch from server
useEffect(() => {
  fetchData({ page: pagination.pageIndex, sort: sorting, filters: columnFilters })
}, [pagination, sorting, columnFilters])
```

---

## Performance Tips

1. **Stable data reference**: Use `useMemo` or define data outside component
2. **Memoize columns**: Define columns with `useMemo` if they don't change
3. **Virtualization**: Use TanStack Virtual for 10k+ rows
4. **Column resize mode**: Use `'onEnd'` for better resize performance

```tsx
// ✅ Good - stable reference
const data = useMemo(() => fetchedData, [fetchedData])
const columns = useMemo(() => [...], [])

// ❌ Bad - new reference every render
const data = [...fetchedData]
```

---

## Additional Resources

| File | Description |
|------|-------------|
| [REFERENCE.md](REFERENCE.md) | API reference for hooks, column defs, row models |
| [PATTERNS.md](PATTERNS.md) | Production patterns, virtualization, tree data |
| [ADVANCED.md](ADVANCED.md) | 🔥 Drag & drop, export, faceted filtering, fuzzy search, column pinning |
| [UI-LIBRARIES.md](UI-LIBRARIES.md) | 🎨 shadcn/ui integration, Tailwind styles, animations |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Common errors and solutions |
