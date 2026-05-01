---
name: react-performance
description: >
  Prevent re-renders, useMemo/useCallback, lazy loading, and Suspense patterns.
  Activate when optimizing React app performance or fixing unnecessary re-renders.
origin: SchoolClaude
tools: Read, Write, Edit, Grep
---

# React Performance

## When to Activate
- Components re-rendering too frequently
- Large list performance optimization
- Code splitting and lazy loading setup
- React DevTools profiler analysis

## Core Patterns

- **Profiler first**: Always profile before optimizing — React DevTools Profiler shows render causes
- **memo()**: `React.memo(Component)` — only re-renders if props change shallowly
- **useMemo**: Expensive calculations — `useMemo(() => compute(a, b), [a, b])` — don't overuse
- **useCallback**: Stable function references for event handlers passed as props — prevents child re-renders
- **State colocation**: Move state down to the component that uses it — prevents parent re-renders
- **Context splitting**: Separate contexts for different update frequencies — UserContext vs ThemeContext
- **Lazy + Suspense**: `const Page = lazy(() => import('./Page'))` — splits route into separate chunk
- **Virtualization**: `react-window` or `react-virtual` for lists > 100 items
- **Concurrent features**: `useTransition` marks updates as non-urgent; `useDeferredValue` for search inputs
- **Key stability**: Avoid using array index as key — use stable IDs; unstable keys destroy reconciliation

## Example Usage

```tsx
// Memoized component with stable callbacks
const ExpensiveList = React.memo(({ items, onSelect }: Props) => {
  return items.map(item => (
    <Item key={item.id} item={item} onSelect={onSelect} />
  ));
});

// Correct useCallback usage
function Parent() {
  const [count, setCount] = useState(0);
  const [data, setData] = useState<Item[]>([]);

  // Stable reference — won't cause ExpensiveList to re-render on count change
  const handleSelect = useCallback((id: string) => {
    console.log('selected', id);
  }, []); // No deps — function doesn't close over changing state

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      <ExpensiveList items={data} onSelect={handleSelect} />
    </>
  );
}

// useTransition for non-urgent updates
function Search() {
  const [query, setQuery] = useState('');
  const [isPending, startTransition] = useTransition();

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    startTransition(() => setQuery(e.target.value));
  };

  return <input onChange={handleChange} />;
}

// Route-based code splitting
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Profile = lazy(() => import('./pages/Profile'));

function App() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/profile" element={<Profile />} />
      </Routes>
    </Suspense>
  );
}
```

## Key Principles
1. Profile before optimizing — premature memoization adds complexity without benefit
2. useMemo and useCallback only help when the consumer is also memoized
3. Context re-renders ALL consumers — split high-frequency from low-frequency state
4. Virtualization is the only solution for very long lists — memoization won't save you
5. React 18 concurrent features reduce perceived latency without changing actual performance
