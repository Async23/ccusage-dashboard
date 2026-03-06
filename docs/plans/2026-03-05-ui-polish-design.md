# UI Polish Design

## Changes

### 1. Swap heatmap & calendar positions
- Heatmap moves to left, calendar to right (HTML order swap)
- Grid ratio from `1fr 1fr` to `3fr 2fr`

### 2. Enlarge heatmap cells
- Cell size from 14px to 18px
- Month header and legend spacing adjusted accordingly

### 3. Clear selection button
- "清空" button appended after preset buttons
- Red-ish danger style, only visible when `selectedDates.size > 0`
- Clicking clears selection and reverts to "全部" state

### 4. Daily cost chart - bar top labels
- Custom Chart.js plugin draws `$X.XX` above each bar
- Default: hidden. Click chart canvas to toggle.
- Only labels the bar dataset, not the moving average line.

### 5. Donut chart - segment labels
- Custom Chart.js plugin draws `$X.XX (XX.X%)` outside each arc
- Default: hidden. Click chart canvas to toggle.
- Skip segments < 3% to avoid overlap.

## Technical
- Zero new dependencies (custom Chart.js plugins only)
- Toggle state stored as simple booleans, `chart.update()` on toggle
- All changes in `generate.sh`
