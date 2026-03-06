# Layout Calculation Guide for BPMN Flowcharts

## Swim Lane Dimensions

### Height per lane (depends on complexity):

| Lane Complexity | Height | Use When |
|----------------|--------|----------|
| Simple (1 row of shapes) | 150px | Client row, single-action roles |
| Medium (1-2 rows) | 250-300px | Most roles |
| Complex (2 rows, upper/lower) | 350-400px | Roles with parallel activities |

### Upper/Lower Positioning Within a Lane

When a lane has 2 concurrent activities at the same date:
- **Upper position**: `lane_center - 100` (e.g., Fahad upper = 1850 when center = 1950)
- **Lower position**: `lane_center + 100` (e.g., Fahad lower = 2050 when center = 1950)

For 3-row lanes, use `-150`, `0`, `+150` offsets.

## Column Spacing

### Date-based columns:
- **Standard spacing**: 250px between columns
- **Tight spacing**: 200px (for many dates, 20+)
- **Loose spacing**: 300px (for few dates, under 10)

### First column X position:
- Start at x = 310 (leaves room for lane labels on the left at x = 60)

### Column position formula:
```
x = FIRST_COLUMN_X + (column_index * COLUMN_SPACING)
```

### Weekday-only date calculation:
When skipping weekends:
1. List all dates in the range
2. Filter out Saturdays and Sundays
3. Assign sequential column indices to remaining weekdays
4. ALWAYS verify day-of-week: use Python `datetime` module, don't guess

```python
from datetime import date, timedelta

start = date(2025, 2, 3)  # Example
end = date(2025, 2, 27)
weekdays = []
d = start
while d <= end:
    if d.weekday() < 5:  # Mon=0 ... Fri=4
        weekdays.append(d)
    d += timedelta(days=1)
```

## Chart Dimensions

### Total width:
```
CHART_WIDTH = FIRST_COLUMN_X + (num_columns * COLUMN_SPACING) + RIGHT_PADDING
```
- `FIRST_COLUMN_X` = 310 (default)
- `COLUMN_SPACING` = 250 (default)
- `RIGHT_PADDING` = 300 (for post-launch or overflow)

### Background center X:
```
BG_CENTER_X = CHART_WIDTH / 2
```

### Total height:
```
CHART_HEIGHT = sum of all lane heights
```

## Shape Dimensions

| Shape Type | Width | Height | Use For |
|-----------|-------|--------|---------|
| Standard process | 200px | 85px | Normal workflow steps |
| Compact process | 180px | 70px | Simple single-line steps |
| Wide process | 220-240px | 85-90px | Steps with long descriptions |
| Start/End | 200px | 70px | Start and end states |
| Notes box | 800-900px | 150-200px | Miscommunication/issue notes |
| Legend box | 200-250px | 80-120px | Color legend |
| Lane label | 100px | 40-55px | Role name on left side |

## Placement on Board

### Y_OFFSET
The vertical position where the chart starts on the board.
- Default: 0
- If building below existing content, check current board items first using `GET /items`
- Leave 200px gap between charts

### Calculating positions from Y_OFFSET:

```
Date headers:     Y_OFFSET - 30       (above the chart)
Lane 1 top:       Y_OFFSET
Lane 1 center:    Y_OFFSET + (lane1_height / 2)
Lane 1 bottom:    Y_OFFSET + lane1_height
Lane 2 top:       Y_OFFSET + lane1_height
Lane 2 center:    Y_OFFSET + lane1_height + (lane2_height / 2)
...
Notes box:        Y_OFFSET + total_chart_height + 100
```

## Example: 4-Lane Layout

```
Y_OFFSET = 1600

Lane        | Y_top | Y_center | Y_bottom | Height
------------|-------|----------|----------|-------
Client      | 1600  | 1675     | 1750     | 150px
Fahad       | 1750  | 1950     | 2150     | 400px (complex, upper=1850, lower=2050)
Himanshi    | 2150  | 2300     | 2450     | 300px (medium, upper=2225, lower=2375)
Muqtadir    | 2450  | 2575     | 2700     | 250px (medium)

Date headers: y = 1570
Notes box:    y = 2830
```

## Gap and Spacing Rules

- **Between shapes horizontally**: Minimum 50px gap (with 250px columns, shapes of 200px width have 50px gap)
- **Between shapes vertically**: Use upper/lower positioning within lanes (200px apart)
- **Between chart and annotations**: 20-30px gap
- **Between chart and notes box**: 100px gap below last lane
- **Lane label from left edge**: x = 60 (centered in a 120px margin)
