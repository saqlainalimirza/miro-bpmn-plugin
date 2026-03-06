# Miro REST API v2 — Technical Reference for BPMN Builder

## API Base URL

```
https://api.miro.com/v2/boards/{board_id}
```

**Board ID encoding**: If the board ID contains `=`, URL-encode it to `%3D`.
Example: `uXjVG7cqH_0=` → `uXjVG7cqH_0%3D`

## Authentication

All requests require:
```
Authorization: Bearer {api_token}
Content-Type: application/json
```

## Endpoints

### Create Shape
```
POST /v2/boards/{board_id}/shapes
```

**Body:**
```json
{
  "data": {
    "shape": "round_rectangle",
    "content": "<p style=\"font-size:13px;font-weight:bold;color:#212121;text-align:center;\">Shape Text</p>"
  },
  "style": {
    "fillColor": "#B2DFDB",
    "borderColor": "#00695C",
    "borderWidth": "2.0"
  },
  "position": { "x": 500, "y": 1950 },
  "geometry": { "width": 200, "height": 85 }
}
```

**Supported shapes**: `rectangle`, `round_rectangle`, `circle`, `diamond`, `triangle`, `parallelogram`, `trapezoid`, `star`, `right_arrow`, `left_arrow`, `pentagon`, `hexagon`, `octagon`, `cloud`, `cross`, `can`, `wedge_round_rectangle_callout`, `flow_chart_predefined_process`

**DO NOT USE**: `pill` (causes 400 Bad Request)

### Create Text
```
POST /v2/boards/{board_id}/texts
```

**Body:**
```json
{
  "data": {
    "content": "<p style=\"font-size:11px;font-weight:bold;color:#424242;text-align:center;\">Text Content</p>"
  },
  "position": { "x": 310, "y": 1570 },
  "geometry": { "width": 80 }
}
```

### Create Connector
```
POST /v2/boards/{board_id}/connectors
```

**Body:**
```json
{
  "startItem": { "id": "SHAPE_ID" },
  "endItem": { "id": "SHAPE_ID" },
  "shape": "elbowed",
  "style": {
    "strokeColor": "#424242",
    "strokeWidth": "2.0",
    "startStrokeCap": "none",
    "endStrokeCap": "stealth"
  }
}
```

**Connector shapes**: `straight`, `elbowed`, `curved`
**Stroke caps**: `none`, `stealth`, `arrow`, `filled_arrow`, `diamond`, `filled_diamond`, `oval`, `filled_oval`
**DO NOT USE**: `strokeStyle: "dashed"` (not supported, causes errors)

### Update Shape (Move/Resize/Restyle)
```
PATCH /v2/boards/{board_id}/shapes/{item_id}
```

**Body** (only include fields to change):
```json
{
  "position": { "x": 600, "y": 2000 },
  "geometry": { "width": 250, "height": 100 },
  "style": { "fillColor": "#FFCDD2" }
}
```

### Delete Item
```
DELETE /v2/boards/{board_id}/items/{item_id}
```

Works for shapes, texts, connectors — any item type.

### List Items (for board mapping)
```
GET /v2/boards/{board_id}/items?limit=50&cursor={cursor}
```

Use pagination (`cursor` from response) to get all items. Useful for mapping existing board content.

## Python Template for API Calls

**Always use this pattern** — shell/bash with HTML content causes escaping nightmares:

```python
python3 << 'PYEOF'
import urllib.request, json, ssl

API = "https://api.miro.com/v2/boards/{board_id_url_encoded}"
TOKEN = "{api_token}"

ctx = ssl.create_default_context()
ctx.check_hostname = False
ctx.verify_mode = ssl.CERT_NONE

def api_call(endpoint, method, body=None):
    url = f"{API}/{endpoint}"
    data = json.dumps(body).encode() if body else None
    req = urllib.request.Request(url, data=data, method=method)
    req.add_header("Authorization", f"Bearer {TOKEN}")
    req.add_header("Content-Type", "application/json")
    try:
        resp = urllib.request.urlopen(req, context=ctx)
        return json.loads(resp.read())
    except Exception as e:
        print(f"ERROR: {e}")
        return None

def create_shape(name, content, fill, border, x, y, w=200, h=85, border_w="2.0", shape="round_rectangle"):
    result = api_call("shapes", "POST", {
        "data": {"shape": shape, "content": content},
        "style": {"fillColor": fill, "borderColor": border, "borderWidth": border_w},
        "position": {"x": x, "y": y},
        "geometry": {"width": w, "height": h}
    })
    if result:
        print(f"{name}: {result.get('id', 'FAIL')}")
        return result.get('id')
    return None

def create_text(name, content, x, y, w=180):
    result = api_call("texts", "POST", {
        "data": {"content": content},
        "position": {"x": x, "y": y},
        "geometry": {"width": w}
    })
    if result:
        print(f"{name}: {result.get('id', 'FAIL')}")
        return result.get('id')
    return None

def create_connector(name, start_id, end_id, color="#424242"):
    result = api_call("connectors", "POST", {
        "startItem": {"id": start_id},
        "endItem": {"id": end_id},
        "shape": "elbowed",
        "style": {
            "strokeColor": color,
            "strokeWidth": "2.0",
            "startStrokeCap": "none",
            "endStrokeCap": "stealth"
        }
    })
    if result:
        print(f"{name}: {result.get('id', 'FAIL')}")
        return result.get('id')
    return None

def p(text, size=13):
    """Helper to wrap text in styled paragraph HTML."""
    return f'<p style="font-size:{size}px;font-weight:bold;color:#212121;text-align:center;">{text}</p>'

# === BUILD SHAPES HERE ===
# create_shape("S1", p("Step Name"), "#B2DFDB", "#00695C", 310, 1950)
# create_text("T1", '<p style="...">annotation</p>', 310, 1880)
# create_connector("C1", "id1", "id2")

PYEOF
```

## Positioning Rules

- **All positions are CENTER-BASED** — x,y refers to the center of the item, not top-left
- Shapes at x=500, width=200 → spans from x=400 to x=600
- Background at x=2680, width=5360 → spans from x=0 to x=5360

## Rate Limiting

- Miro API has rate limits. When creating many items:
  - Batch in groups of 10-15
  - Use sequential Python calls (not parallel shell processes)
  - If you get 429 errors, add `time.sleep(0.5)` between calls

## Z-Ordering

Miro has NO explicit z-order API. The ONLY way to control layering is **creation order**:
- Items created FIRST render BEHIND items created later
- This is why backgrounds must be created before shapes
- Build order: backgrounds → dividers → labels → date headers → shapes → annotations
