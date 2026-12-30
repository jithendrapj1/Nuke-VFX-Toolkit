# TechEdge Extract v2.0

Recovers hair and fine edges from a plate shot without a green or blue screen, using only the plate and a rough roto.

Experimental. See [Status](../../README.md#status) for what has been tested, and [Install](../../README.md#install) to get started.

## Files

| File | What it is |
| --- | --- |
| `TechEdgeExtract.nk` | The tool as a Group. Import it into your script. |
| `TechEdgeExtract.gizmo` | The same tool for a permanent install in `.nuke`. |
| `Build_TechEdgeExtract.py` | Builds the same Group from Nuke's Script Editor. |
| `QC_TESTS.txt` | Record of the maths checks. |

## Inputs

| Input | Name | What to connect |
| --- | --- | --- |
| 0 | Plate | The original scene-linear RGB plate, not a premultiplied cutout. |
| 1 | RoughMatte | A roto of the solid subject in the alpha channel, same format as the plate. |

Keep the roto close to the main silhouette and don't trace individual hairs. The tool shrinks the roto to find solid foreground, and expands it to cover the area where hair may be.

## Workflow

1. **Set the trimap.** Set *Output / QC* to `Trimap`. White is solid foreground, black is background, and grey is the edge the tool will solve.
   - Raise *Core inset* until white contains no mixed pixels and no background.
   - Raise *Hair reach* until every wisp and all motion blur sit inside grey.
2. **Check the colour estimates.** View `Estimated background` and `Estimated foreground` around the edge. If there are holes, raise *Local sample radius* or *Fallback sample radius*.
3. **Refine the alpha.** View `Alpha`. Start with *Hair gain* and *Hair gamma* at 1 and *Noise floor* at 0. Raise the gain gently if needed. Raise the floor only if noise is creating false wisps.
4. **Look for problem areas.** In `Confidence`, dark areas inside the edge are where the tool is unsure. In `Fit error`, bright areas are where the colour estimate doesn't match the plate.
5. **Merge it.** Go back to `Premult FG` and merge it over black, white and your real background. Don't add another Premult.

## Controls

| Control | Default | What it does |
| --- | --- | --- |
| Core inset (px) | 8 | How far the roto shrinks to find solid foreground. |
| Hair reach (px) | 32 | How far the roto expands to cover hair. |
| Local sample radius | 70 | Blur size used to sample nearby colours. |
| Fallback sample radius | 180 | Wider sample used where the local one finds too little. |
| Minimum sample weight | 0.005 | Higher values trust weak samples less. |
| Low contrast threshold | 0.008 | Below this contrast, the alpha moves back towards the roto. |
| Noise floor | 0 | Removes very low alpha values. |
| Hair gain | 1 | Strengthens the recovered alpha. |
| Hair gamma | 1 | Values above 1 lift faint hair. |
| Edge colour cleanup | 0 | Pulls edge colour towards the estimated foreground. High values can remove real colour detail. |
| QC error gain | 10 | Brightness of the `Fit error` view only. |

## The maths

Each edge pixel is modelled as `P = alpha*F + (1-alpha)*B`, where `F` is the foreground colour and `B` is the background colour.

- `F` and `B` are sampled from the trusted areas inside and outside the edge.
- `alpha = clamp(dot(P-B, F-B) / dot(F-B, F-B), 0, 1)`
- The output is `P - (1-alpha)*B`. Where there are no background samples, it falls back to a normal premult.
- Where confidence is low, alpha blends back to the roto.
- Values stay in signed HDR, and pixels with zero alpha output black.

## Limitations

- The background is assumed to be fairly smooth near the edge. Foliage, strong texture and multicoloured hair may need a clean plate, a separate key or detailed roto.
- `Confidence` is not a measure of accuracy, and a low `Fit error` can still hide a wrong alpha.
- For very thin subjects, check that the shrunken core still contains clean samples.
