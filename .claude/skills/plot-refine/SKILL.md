# Skill: /plot-refine — Iterative Plot Refinement

Triggered by: `/plot-refine`

## What this skill does

Modifies a plot in a Jupyter notebook cell according to a full spec provided upfront,
confirming scope before editing anything.

## Steps Claude will follow

1. **Ask for the spec** (if not provided in the trigger message):

   ```
   Please provide:
   - Cell number or plot title to modify
   - Data: raw individual points / grouped / aggregated?
   - X axis: variable name + label
   - Y axis: variable name + label + transform (log / sqrt / none)
   - Filter criteria (if any)
   - Library: seaborn / matplotlib / plotly
   - Colour palette
   - Statistical overlays: mean, median, CI, p-values?
   - Should I replace the existing plot or add a new cell?
   ```

2. **Restate the spec** back to the user before touching any cell.

3. **Apply all changes in one edit** — do not make partial edits that require follow-up.

4. **After editing:** describe exactly what changed and what was left unchanged.

## Defaults (apply unless overridden)

| Setting | Default |
|---------|---------|
| Data transform | Raw individual values — no winsorisation |
| Library | `seaborn` with `sns.set_theme(style="whitegrid")` |
| Action on existing plot | Replace in-place (same cell) |
| Error bars | None unless requested |
| Legends | Auto |

## Example trigger

```
/plot-refine cell=12, y=log(abundance), x=zone, palette=muted,
             raw individual points, add stripplot overlay, keep existing cell
```
