# Color System for BPMN Swim Lane Flowcharts

## Default Role Color Palette

Each swim lane role gets 4 coordinated colors:

| # | Role Example | Label Fill (dark) | Shape Fill (light) | Border (medium) | Lane BG (very light) |
|---|-------------|-------------------|-------------------|-----------------|---------------------|
| 1 | Client / Owner | #AB47BC | #E1BEE7 | #7B1FA2 | #F3E5F5 |
| 2 | Strategist / Lead | #26A69A | #B2DFDB | #00695C | #E0F2F1 |
| 3 | Engineer / Builder | #29B6F6 | #B3E5FC | #0277BD | #E1F5FE |
| 4 | Operator / VA | #66BB6A | #C8E6C9 | #2E7D32 | #E8F5E9 |
| 5 | Queue / Waiting | #FFB300 | #FFE082 | #FF8F00 | #FFF8E1 |
| 6 | Manager / PM | #EF5350 | #FFCDD2 | #C62828 | #FFEBEE |
| 7 | Designer / Creative | #EC407A | #F8BBD0 | #AD1457 | #FCE4EC |
| 8 | QA / Review | #8D6E63 | #D7CCC8 | #4E342E | #EFEBE9 |

## How Colors Are Used

### Lane Backgrounds
- Full-width rectangles spanning the entire chart width
- Use the **Lane BG** color (very light, pastel)
- Created FIRST for z-ordering (renders behind everything)
- Style: `fillColor: "{Lane BG}", borderWidth: "1.0", borderOpacity: "0.0"`

### Lane Labels
- Small rounded rectangles on the left side of each lane
- Use the **Label Fill** color (dark, saturated) with white text
- Style: `fillColor: "{Label Fill}"` with `<p style="color:#FFFFFF">`

### Process Shapes
- The actual flowchart nodes
- Use the **Shape Fill** color (light) with **Border** color
- Style: `fillColor: "{Shape Fill}", borderColor: "{Border}", borderWidth: "2.0"`

### Lane Dividers
- Thin horizontal lines between swim lanes
- Color: `#BDBDBD` (gray), height: 8px (minimum)
- Style: `fillColor: "#BDBDBD", borderWidth: "1.0", borderOpacity: "0.0"`

## Special Shape Colors

| Purpose | Shape Fill | Border | When to Use |
|---------|-----------|--------|-------------|
| Start | #C8E6C9 | #2E7D32 | First shape in the flow |
| End / Completion | #C8E6C9 | #2E7D32 | Successful end state |
| Cancellation / Rejection | #FFCDD2 | #C62828 | Cancelled steps, rejections, errors |
| Troubleshooting / Iteration | (keep role fill) | #FF8F00 | Changes, fixes, retry attempts — border only changes to orange |
| Decision Point | (keep role fill) | (keep role border) | Use diamond shape, same colors |

## Annotation Colors

| Type | Color | Usage |
|------|-------|-------|
| Trigger text | #E65100 (dark orange) | Small text near troubleshooting shapes explaining WHY |
| Info annotation | #0277BD (dark blue) | Informational notes near shapes |
| Warning annotation | #C62828 (dark red) | Problem/issue notes |
| Notes box | fill: #FFF9C4, border: #FBC02D | Yellow sticky-note style box for miscommunication details |

## Connector Colors

| Type | Color | Usage |
|------|-------|-------|
| Standard flow | #424242 | Normal process flow between steps |
| Cross-lane | #757575 | When connecting shapes across swim lanes |
| Troubleshooting | #FF8F00 | Connecting troubleshooting chain shapes |

## Color Assignment Algorithm

When the user provides N roles:
1. Assign colors 1 through N from the palette above (in order)
2. If user specifies a "Client" role, always use palette #1 (purple)
3. If user specifies a "Queue" or "Waiting" role, always use palette #5 (amber)
4. For remaining roles, assign sequentially from unused palette entries
5. If more than 8 roles, generate additional colors by adjusting hue while maintaining the 4-color-per-role pattern

## Custom Colors

If user provides custom colors, they need to provide at minimum:
- Shape fill color → derive Lane BG by lightening 30%
- Border color → derive Label Fill by keeping same hue at full saturation
