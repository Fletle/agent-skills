# Fusion node-graph diagnostics

## Read-only graph probe

Use a sandboxed Resolve script. The Resolve object is pre-injected as `resolve`.

```python
fusion = resolve.Fusion()
comp = fusion.GetCurrentComp() if fusion else None
result = {"active": bool(comp), "nodes": [], "connections": []}
if comp:
    for _, tool in comp.GetToolList(False).items():
        attrs = tool.GetAttrs()
        name = attrs.get("TOOLS_Name")
        result["nodes"].append({
            "name": name,
            "type": attrs.get("TOOLS_RegID"),
        })
        for _, inp in tool.GetInputList().items():
            try:
                output = inp.GetConnectedOutput()
                if output:
                    source = output.GetTool()
                    result["connections"].append({
                        "from": source.GetAttrs().get("TOOLS_Name"),
                        "to": name,
                        "input_id": str(inp.ID),
                        "input_name": str(inp.Name),
                    })
            except Exception:
                pass
```

## Focused input probe

```python
t = comp.CurrentTime
tool = comp.FindTool("Blur1")
values = []
for _, inp in tool.GetInputList().items():
    iid = str(inp.ID)
    try:
        value = tool.GetInput(iid, t)
        if not isinstance(value, (int, float, str, bool)) and value is not None:
            value = str(value)
    except Exception:
        value = "<unreadable>"
    values.append({"id": iid, "name": str(inp.Name), "value": value})
result = {"time": t, "node": tool.GetAttrs().get("TOOLS_Name"), "inputs": values}
```

## Rectangular light-cutoff checklist

- First determine whether the visible boundary is the output frame, an upstream image DoD, a mask, or a canvas transformed after the effect.
- Follow connections to establish which glow/blur/rays node actually reaches `MediaOut`.
- Inspect `ClippingMode` on downstream blur/light-processing nodes before touching matte-generation nodes.
- `Frame → None` is a reversible diagnostic test, not a universal fix.
- Record blur size, passes, clipping mode, frame number, and immediate upstream/downstream nodes before suggesting the test.
- If a proposed change is not yet verified visually, call it a candidate and tell the user what outcome would confirm it.

## Mutation pattern after explicit approval

```python
old = tool.GetInput("ClippingMode", comp.CurrentTime)
comp.StartUndo("Adjust clipping mode")
try:
    tool.SetInput("ClippingMode", "None", comp.CurrentTime)
    comp.EndUndo(True)
except Exception:
    comp.EndUndo(False)
    raise
result = {
    "before": old,
    "after": tool.GetInput("ClippingMode", comp.CurrentTime),
}
```

Confirm the exact setter signature against the current Fusion API before use. Read the value back after mutation.
