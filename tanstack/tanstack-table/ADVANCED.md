# TanStack Table Advanced Patterns

## Drag & Drop Row Reordering

```tsx
import { useSortable, SortableContext, verticalListSortingStrategy } from '@dnd-kit/sortable'
import { DndContext, closestCenter, DragEndEvent } from '@dnd-kit/core'
import { CSS } from '@dnd-kit/utilities'
import { restrictToVerticalAxis } from '@dnd-kit/modifiers'

function DraggableRow({ row }: { row: Row<Person> }) {
  const { attributes, listeners, setNodeRef, transform, transition, isDragging } = useSortable({
    id: row.original.id,
  })

  const style = {
    transform: CSS.Transform.toString(transform),
    transition,
    opacity: isDragging ? 0.5 : 1,
  }

  return (
    <tr ref={setNodeRef} style={style}>
      <td>
        <button {...attributes} {...listeners} style={{ cursor: 'grab' }}>
          ⠿
        </button>
      </td>
      {row.getVisibleCells().map(cell => (
        <td key={cell.id}>{flexRender(cell.column.columnDef.cell, cell.getContext())}</td>
      ))}
    </tr>
  )
}

function DraggableTable() {
  const [data, setData] = useState<Person[]>(initialData)

  const dataIds = useMemo(() => data.map(d => d.id), [data])

  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
    getRowId: row => row.id,
  })

  const handleDragEnd = (event: DragEndEvent) => {
    const { active, over } = event
    if (active && over && active.id !== over.id) {
      setData(items => {
        const oldIndex = items.findIndex(i => i.id === active.id)
        const newIndex = items.findIndex(i => i.id === over.id)
        return arrayMove(items, oldIndex, newIndex)
      })
    }
  }

  return (
    <DndContext
      collisionDetection={closestCenter}
      modifiers={[restrictToVerticalAxis]}
      onDragEnd={handleDragEnd}
    >
      <table>
        <thead>...</thead>
        <tbody>
          <SortableContext items={dataIds} strategy={verticalListSortingStrategy}>
            {table.getRowModel().rows.map(row => (
              <DraggableRow key={row.id} row={row} />
            ))}
          </SortableContext>
        </tbody>
      </table>
    </DndContext>
  )
}
```

---

## Column Pinning (Sticky Columns)

```tsx
function PinnedColumnsTable() {
  const [columnPinning, setColumnPinning] = useState<ColumnPinningState>({
    left: ['select', 'name'],
    right: ['actions'],
  })

  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
    state: { columnPinning },
    onColumnPinningChange: setColumnPinning,
  })

  return (
    <table style={{ borderCollapse: 'separate' }}>
      <thead>
        {table.getHeaderGroups().map(headerGroup => (
          <tr key={headerGroup.id}>
            {/* Left pinned headers */}
            {headerGroup.headers
              .filter(h => h.column.getIsPinned() === 'left')
              .map(header => (
                <th
                  key={header.id}
                  style={{
                    position: 'sticky',
                    left: header.getStart('left'),
                    background: 'white',
                    zIndex: 1,
                  }}
                >
                  {flexRender(header.column.columnDef.header, header.getContext())}
                </th>
              ))}
            {/* Center (unpinned) headers */}
            {headerGroup.headers
              .filter(h => !h.column.getIsPinned())
              .map(header => (
                <th key={header.id}>
                  {flexRender(header.column.columnDef.header, header.getContext())}
                </th>
              ))}
            {/* Right pinned headers */}
            {headerGroup.headers
              .filter(h => h.column.getIsPinned() === 'right')
              .map(header => (
                <th
                  key={header.id}
                  style={{
                    position: 'sticky',
                    right: header.getAfter('right'),
                    background: 'white',
                    zIndex: 1,
                  }}
                >
                  {flexRender(header.column.columnDef.header, header.getContext())}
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

## Export to CSV/Excel

```tsx
function ExportableTable({ data }: { data: Person[] }) {
  const table = useReactTable({ data, columns, getCoreRowModel: getCoreRowModel() })

  const exportToCSV = () => {
    const headers = table.getAllLeafColumns()
      .filter(col => col.getIsVisible())
      .map(col => col.id)
    
    const rows = table.getFilteredRowModel().rows.map(row =>
      headers.map(header => {
        const value = row.getValue(header)
        return typeof value === 'string' ? `"${value}"` : value
      }).join(',')
    )
    
    const csv = [headers.join(','), ...rows].join('\n')
    const blob = new Blob([csv], { type: 'text/csv' })
    const url = URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = url
    a.download = 'export.csv'
    a.click()
  }

  const exportToExcel = async () => {
    const XLSX = await import('xlsx')
    const headers = table.getAllLeafColumns().filter(c => c.getIsVisible()).map(c => c.id)
    const rows = table.getFilteredRowModel().rows.map(row =>
      headers.reduce((acc, header) => ({ ...acc, [header]: row.getValue(header) }), {})
    )
    const ws = XLSX.utils.json_to_sheet(rows)
    const wb = XLSX.utils.book_new()
    XLSX.utils.book_append_sheet(wb, ws, 'Data')
    XLSX.writeFile(wb, 'export.xlsx')
  }

  return (
    <div>
      <button onClick={exportToCSV}>📥 Export CSV</button>
      <button onClick={exportToExcel}>📊 Export Excel</button>
      <table>...</table>
    </div>
  )
}
```

---

## Faceted Filtering (Unique Value Filters)

```tsx
import { getFacetedRowModel, getFacetedUniqueValues, getFacetedMinMaxValues } from '@tanstack/react-table'

function FacetedFilter({ column, table }: { column: Column<Person>; table: Table<Person> }) {
  const firstValue = table.getPreFilteredRowModel().flatRows[0]?.getValue(column.id)
  const columnFacetedUniqueValues = column.getFacetedUniqueValues()

  // Text filter with autocomplete from unique values
  if (typeof firstValue === 'string') {
    const sortedUniqueValues = useMemo(
      () => Array.from(columnFacetedUniqueValues.keys()).sort(),
      [columnFacetedUniqueValues]
    )
    
    return (
      <>
        <datalist id={`${column.id}-list`}>
          {sortedUniqueValues.slice(0, 100).map(value => (
            <option key={value} value={value} />
          ))}
        </datalist>
        <input
          list={`${column.id}-list`}
          value={(column.getFilterValue() ?? '') as string}
          onChange={e => column.setFilterValue(e.target.value)}
          placeholder={`Search (${columnFacetedUniqueValues.size})`}
        />
      </>
    )
  }

  // Number range filter
  if (typeof firstValue === 'number') {
    const [min, max] = column.getFacetedMinMaxValues() ?? [0, 0]
    return (
      <div>
        <input
          type="number"
          min={min}
          max={max}
          value={(column.getFilterValue() as [number, number])?.[0] ?? ''}
          onChange={e => column.setFilterValue((old: [number, number]) => [e.target.value, old?.[1]])}
          placeholder={`Min (${min})`}
        />
        <input
          type="number"
          min={min}
          max={max}
          value={(column.getFilterValue() as [number, number])?.[1] ?? ''}
          onChange={e => column.setFilterValue((old: [number, number]) => [old?.[0], e.target.value])}
          placeholder={`Max (${max})`}
        />
      </div>
    )
  }
}

const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  getFilteredRowModel: getFilteredRowModel(),
  getFacetedRowModel: getFacetedRowModel(),
  getFacetedUniqueValues: getFacetedUniqueValues(),
  getFacetedMinMaxValues: getFacetedMinMaxValues(),
})
```

---

## Fuzzy Search with Ranking

```tsx
import { rankItem } from '@tanstack/match-sorter-utils'

const fuzzyFilter: FilterFn<Person> = (row, columnId, value, addMeta) => {
  const itemRank = rankItem(row.getValue(columnId), value)
  addMeta({ itemRank })
  return itemRank.passed
}

const fuzzySort: SortingFn<Person> = (rowA, rowB, columnId) => {
  let dir = 0
  if (rowA.columnFiltersMeta[columnId]) {
    dir = compareItems(
      rowA.columnFiltersMeta[columnId]?.itemRank!,
      rowB.columnFiltersMeta[columnId]?.itemRank!
    )
  }
  return dir === 0 ? sortingFns.alphanumeric(rowA, rowB, columnId) : dir
}

const table = useReactTable({
  data,
  columns,
  filterFns: { fuzzy: fuzzyFilter },
  sortingFns: { fuzzy: fuzzySort },
  getCoreRowModel: getCoreRowModel(),
  getFilteredRowModel: getFilteredRowModel(),
  getSortedRowModel: getSortedRowModel(),
  globalFilterFn: 'fuzzy',
})
```

---

## Conditional Row & Cell Styling

```tsx
const columns = [
  columnHelper.accessor('status', {
    header: 'Status',
    cell: ({ getValue }) => {
      const status = getValue()
      const colors = {
        active: 'bg-green-100 text-green-800',
        inactive: 'bg-red-100 text-red-800',
        pending: 'bg-yellow-100 text-yellow-800',
      }
      return (
        <span className={`px-2 py-1 rounded-full text-xs font-medium ${colors[status]}`}>
          {status}
        </span>
      )
    },
  }),
  columnHelper.accessor('progress', {
    header: 'Progress',
    cell: ({ getValue }) => {
      const progress = getValue()
      return (
        <div className="w-full bg-gray-200 rounded-full h-2">
          <div
            className={`h-2 rounded-full ${progress > 80 ? 'bg-green-500' : progress > 50 ? 'bg-yellow-500' : 'bg-red-500'}`}
            style={{ width: `${progress}%` }}
          />
        </div>
      )
    },
  }),
]

// Row styling based on data
<tr
  key={row.id}
  className={cn(
    row.original.isHighlighted && 'bg-yellow-50',
    row.original.isDeleted && 'opacity-50 line-through',
    row.getIsSelected() && 'bg-blue-50',
  )}
>
```

---

## Row Actions Dropdown Menu

```tsx
import { DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem } from '@/components/ui/dropdown-menu'

const actionsColumn = columnHelper.display({
  id: 'actions',
  header: '',
  cell: ({ row }) => (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <button className="p-2 hover:bg-gray-100 rounded">
          <MoreHorizontal className="h-4 w-4" />
        </button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuItem onClick={() => handleEdit(row.original)}>
          <Pencil className="mr-2 h-4 w-4" /> Edit
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => handleDuplicate(row.original)}>
          <Copy className="mr-2 h-4 w-4" /> Duplicate
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => handleArchive(row.original)}>
          <Archive className="mr-2 h-4 w-4" /> Archive
        </DropdownMenuItem>
        <DropdownMenuItem
          className="text-red-600"
          onClick={() => handleDelete(row.original.id)}
        >
          <Trash className="mr-2 h-4 w-4" /> Delete
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  ),
})
```

---

## Bulk Actions on Selected Rows

```tsx
function BulkActionsToolbar({ table }: { table: Table<Person> }) {
  const selectedRows = table.getSelectedRowModel().rows
  const selectedCount = selectedRows.length

  if (selectedCount === 0) return null

  const handleBulkDelete = async () => {
    const ids = selectedRows.map(row => row.original.id)
    await deleteMany(ids)
    table.resetRowSelection()
  }

  const handleBulkExport = () => {
    const data = selectedRows.map(row => row.original)
    exportToCSV(data)
  }

  return (
    <div className="bg-blue-50 p-4 rounded-lg flex items-center justify-between">
      <span className="font-medium">{selectedCount} row(s) selected</span>
      <div className="space-x-2">
        <button onClick={handleBulkExport} className="btn btn-secondary">
          📥 Export Selected
        </button>
        <button onClick={() => table.resetRowSelection()} className="btn btn-ghost">
          ✖ Clear Selection
        </button>
        <button onClick={handleBulkDelete} className="btn btn-danger">
          🗑 Delete Selected
        </button>
      </div>
    </div>
  )
}
```

---

## Sticky Header on Scroll

```tsx
function StickyHeaderTable() {
  return (
    <div className="max-h-[600px] overflow-auto">
      <table className="w-full">
        <thead className="sticky top-0 bg-white shadow-sm z-10">
          {table.getHeaderGroups().map(headerGroup => (
            <tr key={headerGroup.id}>
              {headerGroup.headers.map(header => (
                <th key={header.id} className="bg-gray-50 px-4 py-3 text-left font-semibold">
                  {flexRender(header.column.columnDef.header, header.getContext())}
                </th>
              ))}
            </tr>
          ))}
        </thead>
        <tbody>
          {table.getRowModel().rows.map(row => (
            <tr key={row.id} className="border-b hover:bg-gray-50">
              {row.getVisibleCells().map(cell => (
                <td key={cell.id} className="px-4 py-3">
                  {flexRender(cell.column.columnDef.cell, cell.getContext())}
                </td>
              ))}
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  )
}
```

---

## Column Ordering (Drag Columns)

```tsx
const [columnOrder, setColumnOrder] = useState<string[]>([])

const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  state: { columnOrder },
  onColumnOrderChange: setColumnOrder,
})

// Get ordered columns
const orderedColumns = columnOrder.length
  ? columnOrder.map(id => table.getColumn(id)!).filter(Boolean)
  : table.getAllLeafColumns()

// Reset column order
<button onClick={() => table.setColumnOrder([])}>Reset Order</button>
```

---

## Inline Editing with Validation

```tsx
import { z } from 'zod'

const personSchema = z.object({
  email: z.string().email('Invalid email'),
  age: z.number().min(0).max(150),
})

function EditableCell({
  getValue,
  row,
  column,
  table,
}: CellContext<Person, unknown>) {
  const initialValue = getValue() as string
  const [value, setValue] = useState(initialValue)
  const [error, setError] = useState<string | null>(null)
  const [isEditing, setIsEditing] = useState(false)

  const onSave = () => {
    try {
      personSchema.shape[column.id as keyof typeof personSchema.shape].parse(value)
      table.options.meta?.updateData(row.index, column.id, value)
      setError(null)
      setIsEditing(false)
    } catch (e) {
      if (e instanceof z.ZodError) {
        setError(e.errors[0].message)
      }
    }
  }

  if (!isEditing) {
    return (
      <span onDoubleClick={() => setIsEditing(true)} className="cursor-pointer">
        {value}
      </span>
    )
  }

  return (
    <div>
      <input
        value={value}
        onChange={e => setValue(e.target.value)}
        onBlur={onSave}
        onKeyDown={e => e.key === 'Enter' && onSave()}
        className={error ? 'border-red-500' : ''}
        autoFocus
      />
      {error && <span className="text-red-500 text-xs">{error}</span>}
    </div>
  )
}
```

---

## Empty State & Loading Skeleton

```tsx
function DataTable({ data, isLoading }: { data: Person[]; isLoading: boolean }) {
  const table = useReactTable({ data, columns, getCoreRowModel: getCoreRowModel() })

  if (isLoading) {
    return (
      <table>
        <thead>...</thead>
        <tbody>
          {Array.from({ length: 5 }).map((_, i) => (
            <tr key={i}>
              {columns.map((_, j) => (
                <td key={j}>
                  <div className="h-4 bg-gray-200 rounded animate-pulse" />
                </td>
              ))}
            </tr>
          ))}
        </tbody>
      </table>
    )
  }

  if (data.length === 0) {
    return (
      <div className="text-center py-12">
        <div className="text-6xl mb-4">📭</div>
        <h3 className="text-xl font-semibold text-gray-700">No data found</h3>
        <p className="text-gray-500 mt-2">Try adjusting your filters or add new items.</p>
        <button className="mt-4 btn btn-primary">+ Add New Item</button>
      </div>
    )
  }

  return <table>...</table>
}
```
