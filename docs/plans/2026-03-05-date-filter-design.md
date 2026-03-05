# Date Filter Design

## Goal

Add an interactive date selector to the dashboard so all charts/KPIs render based on user-selected dates. Two visual modes shown simultaneously: calendar grid + GitHub-style heatmap. Supports click and drag-to-select (like phone photo gallery multi-select).

## Layout

Collapsible panel between header and KPI cards:

- **Summary bar (always visible)**: shows "已选 X/Y 天", quick preset buttons, expand/collapse toggle
- **Expanded panel**: calendar grid (left) + heatmap (right), side by side, responsive

## Quick Presets

Buttons: 最近 7 天 | 最近 30 天 | 本月 | 上月 | 全部

"全部" is the default state (equivalent to no filter).

## Calendar Grid View

- Grouped by month, each month as a mini calendar (7 cols x 5-6 rows)
- Multiple months laid out horizontally, auto-wrap
- Days with data: normal display; days without data: grayed out, not selectable
- Selected days: highlighted with `#6366f1` background

## Heatmap View

- GitHub contribution graph style: X-axis = weeks, Y-axis = Mon-Sun
- Color intensity = daily cost (gradient from `#1a1d29` to `#6366f1`)
- Selected cells: bright border
- Hover tooltip: date + cost

## Interaction Model

Both views share a single `selectedDates: Set<string>` state:

- **Click**: toggle single date selected/unselected
- **Drag select**: `pointerdown` -> `pointermove` over dates -> bulk select (additive, does not deselect existing)
- **Preset buttons**: replace current selection with preset range
- **Sync**: selecting in one view immediately reflects in the other

## Data Flow

```
User selects dates -> selectedDates Set updates
  -> Both views sync highlights
  -> Summary bar updates "已选 X/Y 天"
  -> Filter DAILY_DATA / SESSION_DATA by selected dates
  -> Recompute KPIs from filtered data
  -> Rebuild all 5 charts (destroy old + create new)
  -> Monthly chart: re-aggregate from filtered daily data (not raw MONTHLY_DATA)
```

## Technical Constraints

- **Zero new dependencies**: pure vanilla JS + pointer events, keep single-file architecture
- **Chart.js updates**: store chart instances in variables, `chart.destroy()` + rebuild on filter change
- **Performance**: date count is small (tens to hundreds), no virtualization or debounce needed
- **generate.sh**: keep 3-part heredoc structure, new code goes into Part 1 (HTML/CSS) and Part 3 (JS)
