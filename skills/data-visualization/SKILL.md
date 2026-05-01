---
name: data-visualization
description: >
  D3.js, Chart.js, Recharts, interactive charts, and responsive visualization.
  Activate when building data visualizations or chart components.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Data Visualization

## When to Activate
- Building dashboard charts and graphs
- Creating interactive D3.js visualizations
- Choosing the right chart type for data
- Making charts responsive and accessible

## Core Patterns

- **Chart type selection**: Line (trends over time), Bar (comparison), Scatter (correlation), Pie (part-of-whole < 5 items)
- **Recharts**: React-native charting with `<ResponsiveContainer>` for responsive; easy to use; composable
- **D3 + React**: Use D3 for data transforms (scales, layouts); React for DOM rendering — avoids conflict
- **Scales**: `d3.scaleLinear`, `d3.scaleBand`, `d3.scaleTime` — map data domain to visual range
- **Axes**: Always label axes with units; rotate long labels; meaningful tick intervals
- **Color scales**: Sequential (light→dark for magnitude), Diverging (negative→positive), Categorical (distinct hues)
- **Tooltips**: Show precise values on hover; position near cursor but within viewport bounds
- **Animation**: Transitions on data update (not initial load); `transition().duration(300)`
- **Accessibility**: `role="img"` on SVG; `aria-label` with summary; `<title>` inside SVG; tab-navigable tooltips
- **Responsive**: `<ResponsiveContainer>` in Recharts; `ResizeObserver` + redraw for D3

## Example Usage

```tsx
// Recharts responsive line chart
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer, Legend } from 'recharts';

function RevenueChart({ data }: { data: { month: string; revenue: number; target: number }[] }) {
  return (
    <ResponsiveContainer width="100%" height={300}>
      <LineChart data={data} margin={{ top: 5, right: 30, left: 20, bottom: 5 }}>
        <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.1)" />
        <XAxis dataKey="month" tick={{ fill: '#94a3b8', fontSize: 12 }} />
        <YAxis
          tick={{ fill: '#94a3b8', fontSize: 12 }}
          tickFormatter={(v) => `$${(v/1000).toFixed(0)}k`}
        />
        <Tooltip
          formatter={(value) => [`$${Number(value).toLocaleString()}`, '']}
          contentStyle={{ background: '#1e293b', border: 'none', borderRadius: 8 }}
        />
        <Legend />
        <Line type="monotone" dataKey="revenue" stroke="#6366f1" strokeWidth={2} dot={false} />
        <Line type="monotone" dataKey="target" stroke="#94a3b8" strokeDasharray="5 5" dot={false} />
      </LineChart>
    </ResponsiveContainer>
  );
}
```

```javascript
// D3 bar chart with React
function BarChart({ data, width, height }) {
  const margin = { top: 20, right: 20, bottom: 40, left: 50 };
  const innerWidth = width - margin.left - margin.right;
  const innerHeight = height - margin.top - margin.bottom;

  const xScale = d3.scaleBand().domain(data.map(d => d.name)).range([0, innerWidth]).padding(0.2);
  const yScale = d3.scaleLinear().domain([0, d3.max(data, d => d.value)]).range([innerHeight, 0]);

  return (
    <svg width={width} height={height} role="img" aria-label="Bar chart of sales by category">
      <g transform={`translate(${margin.left},${margin.top})`}>
        {data.map(d => (
          <rect key={d.name}
            x={xScale(d.name)} y={yScale(d.value)}
            width={xScale.bandwidth()} height={innerHeight - yScale(d.value)}
            fill="#6366f1"
          />
        ))}
      </g>
    </svg>
  );
}
```

## Key Principles
1. Choose the chart type that answers the user's question — don't use pie for > 5 categories
2. Always include axis labels with units — numbers without context are meaningless
3. Colorblind-safe palettes for categorical data — avoid red/green combinations
4. Mobile charts need simplified design — fewer labels, larger touch targets for tooltips
5. Performance: virtualize large datasets; canvas over SVG for > 1000 data points
