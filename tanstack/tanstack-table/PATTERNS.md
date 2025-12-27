# TanStack Table Patterns

## Production Table Component

### Full-Featured Table with All Features

```tsx
import { useState, useMemo } from 'react'
import {
  useReactTable,
  getCoreRowModel,
  getSortedRowModel,
  getFilteredRowModel,
  getPaginationRowModel,
  flexRender,
  createColumnHelper,
  SortingState,
  ColumnFiltersState,
  PaginationState,
  RowSelectionState,
} from '@tanstack/react-table'

type Person = {
  id: string
  firstName: string
  lastName: string
  email: string
  age: number
  status: 'active' | 'inactive'
}

const columnHelper = createColumnHelper<Person>()

export function DataTable({ data }: { data: Person[] }) {
  // State
  const [sorting, setSorting] = useState<SortingState>([])
  const [columnFilters, setColumnFilters] = useState<ColumnFiltersState>([])
  const [globalFilter, setGlobalFilter] = useState('')
  const [rowSelection, setRowSelection] = useState<RowSelectionState>({})
  const [pagination, setPagination] = useState<PaginationState>({
    pageIndex: 0,
    pageSize: 10,
  })

  // Memoize columns
  const columns = useMemo(() => [
    // Selection column
    columnHelper.display({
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
          onChange={row.getToggleSelectedHandler()}
        />
      ),
    }),
    columnHelper.accessor('firstName', {
      header: 'First Name',
      cell: info => info.getValue(),
    }),
    columnHelper.accessor('lastName', {
      header: 'Last Name',
    }),
    columnHelper.accessor('email', {
      header: 'Email',
    }),
    columnHelper.accessor('age', {
      header: 'Age',
      sortingFn: 'basic',
    }),
    columnHelper.accessor('status', {
      header: 'Status',
      cell: info => (
        <span className={`badge ${info.getValue()}`}>
          {info.getValue()}
        </span>
      ),
    }),
    // Actions column
    columnHelper.display({
      id: 'actions',
      header: 'Actions',
      cell: ({ row }) => (
        <div>
          <button onClick={() => console.log('Edit', row.original)}>Edit</button>
          <button onClick={() => console.log('Delete', row.original.id)}>Delete</button>
        </div>
      ),
    }),
  ], [])

  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
    getFilteredRowModel: getFilteredRowModel(),
    getPaginationRowModel: getPaginationRowModel(),
    state: {
      sorting,
      columnFilters,
      globalFilter,
      rowSelection,
      pagination,
    },
    onSortingChange: setSorting,
    onColumnFiltersChange: setColumnFilters,
    onGlobalFilterChange: setGlobalFilter,
    onRowSelectionChange: setRowSelection,
    onPaginationChange: setPagination,
    getRowId: row => row.id,
  })

  return (
    <div>
      {/* Global Search */}
      <input
        value={globalFilter}
        onChange={e => setGlobalFilter(e.target.value)}
        placeholder="Search all columns..."
      />

      {/* Table */}
      <table>
        <thead>
          {table.getHeaderGroups().map(headerGroup => (
            <tr key={headerGroup.id}>
              {headerGroup.headers.map(header => (
                <th
                  key={header.id}
                  onClick={header.column.getToggleSortingHandler()}
                  style={{ cursor: header.column.getCanSort() ? 'pointer' : 'default' }}
                >
                  {flexRender(header.column.columnDef.header, header.getContext())}
                  {header.column.getIsSorted() === 'asc' && ' 🔼'}
                  {header.column.getIsSorted() === 'desc' && ' 🔽'}
                </th>
              ))}
            </tr>
          ))}
        </thead>
        <tbody>
          {table.getRowModel().rows.map(row => (
            <tr key={row.id} className={row.getIsSelected() ? 'selected' : ''}>
              {row.getVisibleCells().map(cell => (
                <td key={cell.id}>
                  {flexRender(cell.column.columnDef.cell, cell.getContext())}
                </td>
              ))}
            </tr>
          ))}
        </tbody>
      </table>

      {/* Pagination */}
      <div>
        <button onClick={() => table.previousPage()} disabled={!table.getCanPreviousPage()}>
          Previous
        </button>
        <span>
          Page {pagination.pageIndex + 1} of {table.getPageCount()}
        </span>
        <button onClick={() => table.nextPage()} disabled={!table.getCanNextPage()}>
          Next
        </button>
      </div>

      {/* Selection info */}
      <div>
        {Object.keys(rowSelection).length} of {data.length} row(s) selected
      </div>
    </div>
  )
}
```

---

## Server-Side Data Pattern

```tsx
import { useQuery } from '@tanstack/react-query'

interface ServerResponse {
  data: Person[]
  pageCount: number
  total: number
}

function ServerTable() {
  const [sorting, setSorting] = useState<SortingState>([])
  const [pagination, setPagination] = useState({ pageIndex: 0, pageSize: 10 })
  const [columnFilters, setColumnFilters] = useState<ColumnFiltersState>([])

  const { data, isLoading } = useQuery({
    queryKey: ['people', pagination, sorting, columnFilters],
    queryFn: () => fetchPeople({
      page: pagination.pageIndex,
      limit: pagination.pageSize,
      sort: sorting[0]?.id,
      order: sorting[0]?.desc ? 'desc' : 'asc',
      filters: columnFilters,
    }),
  })

  const table = useReactTable({
    data: data?.data ?? [],
    columns,
    getCoreRowModel: getCoreRowModel(),
    
    // Manual modes - server handles these
    manualPagination: true,
    manualSorting: true,
    manualFiltering: true,
    
    pageCount: data?.pageCount ?? -1,
    state: { pagination, sorting, columnFilters },
    onPaginationChange: setPagination,
    onSortingChange: setSorting,
    onColumnFiltersChange: setColumnFilters,
  })

  if (isLoading) return <div>Loading...</div>

  return <table>...</table>
}
```

---

## Virtualized Table (Large Datasets)

```tsx
import { useVirtualizer } from '@tanstack/react-virtual'

function VirtualizedTable({ data }: { data: Person[] }) {
  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
  })

  const { rows } = table.getRowModel()
  const parentRef = useRef<HTMLDivElement>(null)

  const virtualizer = useVirtualizer({
    count: rows.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 40, // row height
    overscan: 10,
  })

  return (
    <div ref={parentRef} style={{ height: '500px', overflow: 'auto' }}>
      <table>
        <thead>...</thead>
        <tbody style={{ height: `${virtualizer.getTotalSize()}px`, position: 'relative' }}>
          {virtualizer.getVirtualItems().map(virtualRow => {
            const row = rows[virtualRow.index]
            return (
              <tr
                key={row.id}
                style={{
                  position: 'absolute',
                  top: 0,
                  left: 0,
                  width: '100%',
                  height: `${virtualRow.size}px`,
                  transform: `translateY(${virtualRow.start}px)`,
                }}
              >
                {row.getVisibleCells().map(cell => (
                  <td key={cell.id}>
                    {flexRender(cell.column.columnDef.cell, cell.getContext())}
                  </td>
                ))}
              </tr>
            )
          })}
        </tbody>
      </table>
    </div>
  )
}
```

---

## Expandable Row Details

```tsx
function ExpandableTable({ data }: { data: Person[] }) {
  const [expanded, setExpanded] = useState<ExpandedState>({})

  const columns = useMemo(() => [
    columnHelper.display({
      id: 'expand',
      cell: ({ row }) => (
        <button onClick={() => row.toggleExpanded()}>
          {row.getIsExpanded() ? '▼' : '▶'}
        </button>
      ),
    }),
    // ... other columns
  ], [])

  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
    getExpandedRowModel: getExpandedRowModel(),
    state: { expanded },
    onExpandedChange: setExpanded,
  })

  return (
    <table>
      <tbody>
        {table.getRowModel().rows.map(row => (
          <>
            <tr key={row.id}>
              {row.getVisibleCells().map(cell => (
                <td key={cell.id}>
                  {flexRender(cell.column.columnDef.cell, cell.getContext())}
                </td>
              ))}
            </tr>
            {/* Expanded detail row */}
            {row.getIsExpanded() && (
              <tr>
                <td colSpan={columns.length}>
                  <PersonDetails person={row.original} />
                </td>
              </tr>
            )}
          </>
        ))}
      </tbody>
    </table>
  )
}
```

---

## Column Visibility Toggle Panel

```tsx
function ColumnVisibilityPanel({ table }: { table: Table<Person> }) {
  return (
    <div className="column-visibility-panel">
      <h4>Toggle Columns</h4>
      <label>
        <input
          type="checkbox"
          checked={table.getIsAllColumnsVisible()}
          onChange={table.getToggleAllColumnsVisibilityHandler()}
        />
        Toggle All
      </label>
      {table.getAllLeafColumns().map(column => (
        <label key={column.id}>
          <input
            type="checkbox"
            checked={column.getIsVisible()}
            onChange={column.getToggleVisibilityHandler()}
            disabled={!column.getCanHide()}
          />
          {column.id}
        </label>
      ))}
    </div>
  )
}
```

---

## Resizable Columns

```tsx
function ResizableTable({ data }: { data: Person[] }) {
  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
    columnResizeMode: 'onChange',
    defaultColumn: {
      minSize: 50,
      maxSize: 500,
    },
  })

  return (
    <table style={{ width: table.getCenterTotalSize() }}>
      <thead>
        {table.getHeaderGroups().map(headerGroup => (
          <tr key={headerGroup.id}>
            {headerGroup.headers.map(header => (
              <th
                key={header.id}
                style={{ width: header.getSize(), position: 'relative' }}
              >
                {flexRender(header.column.columnDef.header, header.getContext())}
                {/* Resize handle */}
                <div
                  onMouseDown={header.getResizeHandler()}
                  onTouchStart={header.getResizeHandler()}
                  className={`resizer ${header.column.getIsResizing() ? 'isResizing' : ''}`}
                  style={{
                    position: 'absolute',
                    right: 0,
                    top: 0,
                    height: '100%',
                    width: '5px',
                    cursor: 'col-resize',
                    background: header.column.getIsResizing() ? 'blue' : 'transparent',
                  }}
                />
              </th>
            ))}
          </tr>
        ))}
      </thead>
      <tbody>...</tbody>
    </table>
  )
}
```

---

## Editable Cells

```tsx
function EditableCell({ getValue, row, column, table }) {
  const initialValue = getValue()
  const [value, setValue] = useState(initialValue)

  const onBlur = () => {
    table.options.meta?.updateData(row.index, column.id, value)
  }

  useEffect(() => {
    setValue(initialValue)
  }, [initialValue])

  return (
    <input
      value={value}
      onChange={e => setValue(e.target.value)}
      onBlur={onBlur}
    />
  )
}

// Use in column definition
columnHelper.accessor('firstName', {
  cell: EditableCell,
})

// Provide updateData via meta
const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  meta: {
    updateData: (rowIndex, columnId, value) => {
      setData(old =>
        old.map((row, index) =>
          index === rowIndex ? { ...row, [columnId]: value } : row
        )
      )
    },
  },
})
```

---

## Hierarchical/Tree Data

```tsx
type FileNode = {
  id: string
  name: string
  type: 'file' | 'folder'
  children?: FileNode[]
}

function TreeTable({ data }: { data: FileNode[] }) {
  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
    getExpandedRowModel: getExpandedRowModel(),
    getSubRows: row => row.children,
  })

  return (
    <table>
      <tbody>
        {table.getRowModel().rows.map(row => (
          <tr key={row.id}>
            <td style={{ paddingLeft: `${row.depth * 20}px` }}>
              {row.getCanExpand() && (
                <button onClick={() => row.toggleExpanded()}>
                  {row.getIsExpanded() ? '📂' : '📁'}
                </button>
              )}
              {row.original.type === 'file' ? '📄' : null}
              {row.original.name}
            </td>
          </tr>
        ))}
      </tbody>
    </table>
  )
}
```

---

## Debounced Filters

```tsx
import { useDebouncedCallback } from 'use-debounce'

function DebouncedFilter({ column }: { column: Column<Person, unknown> }) {
  const [value, setValue] = useState('')

  const debouncedSetFilter = useDebouncedCallback(
    (value: string) => column.setFilterValue(value),
    300
  )

  return (
    <input
      value={value}
      onChange={e => {
        setValue(e.target.value)
        debouncedSetFilter(e.target.value)
      }}
      placeholder="Filter..."
    />
  )
}
```
