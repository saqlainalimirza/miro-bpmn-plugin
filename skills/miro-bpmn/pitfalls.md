# Common Pitfalls & Fixes — Miro BPMN Builder

## API Errors

### 1. Shape type "pill" → 400 Bad Request
**Problem**: `"shape": "pill"` is not a valid Miro shape type.
**Fix**: Use `"shape": "round_rectangle"` instead. It looks similar enough for start/end nodes.

### 2. Connector with dashed strokeStyle → Error
**Problem**: `"strokeStyle": "dashed"` is not supported on connectors.
**Fix**: Remove the `strokeStyle` field entirely. All connectors will be solid lines.

### 3. Shape height < 8px → Error
**Problem**: Miro requires minimum 8px height for shapes.
**Fix**: For thin divider lines, use `"height": 8` minimum.

### 4. Hidden borders require both properties
**Problem**: Setting just `borderWidth: "0"` doesn't fully hide borders.
**Fix**: Use `"borderWidth": "1.0", "borderOpacity": "0.0"` together.

### 5. Board ID with `=` not URL-encoded
**Problem**: `=` in board IDs (e.g., `uXjVG7cqH_0=`) causes URL parsing errors.
**Fix**: URL-encode `=` as `%3D` → `uXjVG7cqH_0%3D`.

## Shell/Scripting Errors

### 6. Bash escaping breaks HTML content
**Problem**: HTML in JSON in bash strings causes triple-escaping nightmares. `<br>`, `<span>`, quotes all break.
**Fix**: ALWAYS use Python with heredoc for creating shapes with HTML content:
```bash
python3 << 'PYEOF'
# ... python code here with clean string handling
PYEOF
```

### 7. Bash array syntax fails in zsh
**Problem**: `${!DATES[@]}` and similar bash array expansions don't work in zsh.
**Fix**: Use Python for loops over data, or write individual curl commands.

### 8. Python SSL certificate verification error
**Problem**: `urllib.request.urlopen()` fails with SSL certificate error on macOS.
**Fix**: Always create and pass an SSL context:
```python
ctx = ssl.create_default_context()
ctx.check_hostname = False
ctx.verify_mode = ssl.CERT_NONE
resp = urllib.request.urlopen(req, context=ctx)
```

## Layout/Visual Errors

### 9. Shapes created but invisible (behind backgrounds)
**Problem**: Shapes appear to be missing on the board.
**Cause**: They were created BEFORE the background rectangles, so they render behind the backgrounds.
**Fix**: ALWAYS create in order: backgrounds → dividers → labels → shapes. There is no z-index API.

### 10. User moved shapes, PATCH goes to wrong position
**Problem**: User manually repositioned shapes on the board. When you PATCH with original coordinates, updates go to the originally-planned positions, not where the user moved them.
**Fix**:
- Option A: Query the board for current positions before patching
- Option B: Create an entirely new chart at a fresh position (recommended)

### 11. Connectors overlap and look messy
**Problem**: Too many elbowed connectors crossing lanes create visual spaghetti.
**User feedback**: "the arrows are so confusing, try to add arrows and do not add the text between the arrows"
**Fix**:
- Don't add text labels on connectors
- Ask user if they want connectors at all (many prefer to add manually)
- If adding connectors, keep them simple: no labels, standard weight
- Use straight connectors for same-lane connections, elbowed for cross-lane

### 12. Wrong day-of-week labels
**Problem**: Manually guessing "Feb 3 = Monday" when it's actually Tuesday.
**Fix**: Always calculate programmatically:
```python
from datetime import date
d = date(2025, 2, 3)
print(d.strftime("%A"))  # Tuesday
```

### 13. Including weekends when user doesn't want them
**Problem**: User wants a compact timeline showing only business days.
**Fix**: Filter dates to weekdays only (Monday-Friday). Always ask the user about weekend inclusion.

## Workflow/Process Errors

### 14. Putting miscommunication notes in the flow
**Problem**: Notes about process failures or miscommunications were added as regular flow shapes.
**User feedback**: "miscommunication should be in a small box, not in the actual flow"
**Fix**:
- Process steps that CAUSE something (e.g., "Client Rejects AI SEO" → campaign cancelled) go IN the flow
- Notes about HOW miscommunication happened go in a separate notes box below the chart
- Use yellow sticky-note style: `fillColor: "#FFF9C4", borderColor: "#FBC02D"`

### 15. Not identifying troubleshooting chains
**Problem**: Iterative fix attempts (copy changes, lead list changes) look like normal steps.
**Fix**: Group related troubleshooting steps with orange (#FF8F00) borders to visually distinguish them from normal flow.

## Performance

### 16. Rate limiting on bulk creation
**Problem**: Creating 30+ items quickly hits Miro rate limits (429 responses).
**Fix**:
- Batch in groups of 10-15 items per Python script
- Add `time.sleep(0.3)` between requests if hitting limits
- Check response status and retry on 429

### 17. Connector creation returns no ID
**Problem**: POST to connectors endpoint returns empty or no ID intermittently.
**Fix**: Check response, if no ID returned, retry once. Usually works on second attempt.
