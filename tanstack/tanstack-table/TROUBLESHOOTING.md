# TanStack Table Troubleshooting

## Common Errors

### "Cannot read properties of undefined (reading 'map')"

**Cause:** Data is undefined or null when table initializes.

**Solution:** Provide empty array as fallback:

```tsx
// ❌ Wrong
const table = useReactTable({
  data: fetchedData, // might be undefined
})

// ✅ Correct
const table = useReactTable({
  data: fetchedData ?? [],
})
```

---

### Infinite Re-renders

**Cause:** Data or columns array has unstable reference.

**Solution:** Memoize or define outside component:

```tsx
// ❌ Wrong - new array every render
const data = [...fetchedData]
const columns = [{ accessorKey: 'name', header: 'Name' }]

// ✅ Correct - stable reference
const data = useMemo(() => fetchedData ?? [], [fetchedData])
const columns = useMemo(() => [
  { accessorKey: 'name', header: 'Name' },
], [])

// Or define outside component
const columns: ColumnDef<Person>[] = [...]
```

---

### "No overload matches this call" (TypeScript)

**Cause:** Column accessor doesn't match data type.

**Solution:** Use `createColumnHelper` for type safety:

```tsx
type Person = { firstName: string; age: number }

// ❌ Wrong - manual typing
const columns: ColumnDef<Person>[] = [
  { accessorKey: 'firstname' }, // typo - should be firstName
]

// ✅ Correct - type-safe with helper
const columnHelper = createColumnHelper<Person>()
const columns = [
  columnHelper.accessor('firstName', { header: 'First Name' }),
]
```

---

### Sorting/Filtering Not Working

**Cause:** Missing row model.

**Solution:** Import and add the required row model:

```tsx
// ❌ Wrong - missing row models
const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
})

// ✅ Correct - add feature row models
import { getSortedRowModel, getFilteredRowModel } from '@tanstack/react-table'

const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  getSortedRowModel: getSortedRowModel(),       // For sorting
  getFilteredRowModel: getFilteredRowModel(),   // For filtering
  getPaginationRowModel: getPaginationRowModel(), // For pagination
})
```

---

### Columns Show "undefined"

**Cause:** `accessorKey` doesn't match data property name.

**Solution:** Verify accessor matches data:

```tsx
const data = [{ firstName: 'John' }]

// ❌ Wrong
columnHelper.accessor('first_name', {}) // Doesn't match data

// ✅ Correct
columnHelper.accessor('firstName', {})  // Matches data property
```

---

### State Not Updating

**Cause:** Not connecting state to table properly.

**Solution:** Use both `state` and `onChange` handler:

```tsx
const [sorting, setSorting] = useState<SortingState>([])

const table = useReactTable({
  // ...
  state: {
    sorting,  // Provide state
  },
  onSortingChange: setSorting,  // Provide handler
})
```

---

### Selection State Doesn't Persist After Filtering

**Cause:** Row IDs changing after data changes.

**Solution:** Provide stable `getRowId`:

```tsx
// ❌ Wrong - uses index as ID (changes on filter)
// Default behavior

// ✅ Correct - use stable ID from data
const table = useReactTable({
  data,
  columns,
  getRowId: row => row.id, // Use your data's unique ID
})
```

---

### flexRender Returns Nothing

**Cause:** Header/cell function returns undefined or using wrong context.

**Solution:** Ensure render functions return valid JSX:

```tsx
// ❌ Wrong - returns undefined
columnHelper.accessor('name', {
  header: () => {}, // Returns undefined
})

// ✅ Correct
columnHelper.accessor('name', {
  header: () => <span>Name</span>,
  cell: info => info.getValue(),
})
```

---

### Column Resizing Not Smooth

**Cause:** Using `onChange` mode with heavy renders.

**Solution:** Use `onEnd` mode or optimize renders:

```tsx
const table = useReactTable({
  columnResizeMode: 'onEnd', // Only update on drag end
})
```

---

### Server-Side Pagination Shows Wrong Page Count

**Cause:** Not providing `pageCount` with `manualPagination`.

**Solution:** Always provide `pageCount`:

```tsx
const table = useReactTable({
  manualPagination: true,
  pageCount: totalPages, // Required!
})
```

---

### getToggleSortingHandler Returns Undefined

**Cause:** Column is not sortable (display column or sorting disabled).

**Solution:** Check if column can sort before using handler:

```tsx
<th onClick={header.column.getCanSort() ? header.column.getToggleSortingHandler() : undefined}>
  {flexRender(header.column.columnDef.header, header.getContext())}
</th>
```

---

## Performance Tips

### 1. Memoize Data and Columns

```tsx
const data = useMemo(() => rawData, [rawData])
const columns = useMemo(() => [...], [])
```

### 2. Use Virtualization for Large Datasets

For 1000+ rows, use TanStack Virtual:

```tsx
import { useVirtualizer } from '@tanstack/react-virtual'
```

### 3. Column Resize Mode

Use `onEnd` for better resize performance:

```tsx
columnResizeMode: 'onEnd'
```

### 4. Avoid Inline Functions in JSX

```tsx
// ❌ Creates new function every render
<button onClick={() => table.nextPage()}>

// ✅ Use callback from table
<button onClick={table.nextPage}>
```

### 5. Debounce Filter Inputs

```tsx
const debouncedFilter = useDebouncedCallback(
  value => table.setGlobalFilter(value),
  300
)
```

---

## Debugging Tips

### 1. Inspect Table State

```tsx
console.log(table.getState())
```

### 2. Check Row Model

```tsx
console.log(table.getRowModel().rows)
console.log(table.getCoreRowModel().rows) // Before processing
```

### 3. Verify Column Configuration

```tsx
console.log(table.getAllColumns())
console.log(table.getColumn('columnId'))
```

### 4. Use React DevTools

TanStack Table state is stored in React state - inspect your component's state.
