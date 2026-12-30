# TechEdge Sky v1.0

Replaces a sky while keeping hair and fine edges, using a clean plate of the original sky.

Experimental. See [Status](../../README.md#status) for what has been tested, and [Install](../../README.md#install) to get started.

## Files

| File | What it is |
| --- | --- |
| `TechEdgeSky.nk` | The tool as a Group. Import it into your script. |
| `TechEdgeSky.gizmo` | The same tool for a permanent install in `.nuke`. |
| `TechEdgeSky_Demo.nk` | A synthetic test scene that needs no footage. Open it as a separate script. |
| `QC_TESTS.txt` | Record of the maths checks. |

## Inputs

All five inputs are required.

| Input | Name | What to connect |
| --- | --- | --- |
| 0 | Plate | The original plate, with the subject over the original sky. |
| 1 | OldSky | A clean plate of the original sky without the subject, lined up and matched in exposure. |
| 2 | NewSky | The replacement sky, already graded and positioned. |
| 3 | CoreMatte | Alpha that is white only inside the solid subject. Leave out soft or see-through edges. |
| 4 | EdgeSupport | Alpha that is white over every hair and mixed pixel, and black outside. |

All images must share the same scene-linear colour space, format and pixel aspect. The mattes must be in the alpha channel. Use degrained sources where practical, and regrain the final comp.

## Workflow

1. **Check the clean sky.** Set *Output / QC* to `Old sky difference`. Open sky should be close to black. If it isn't, fix the exposure, lens distortion or cloud movement in your clean plate first.
2. **Check the foreground colour.** View `Foreground estimate`. Start with *Local sample radius* at 35 for HD. Set the fallback RGB to a typical solid hair colour. Lower *Local colour influence* if skin or costume colour bleeds in.
3. **Refine the matte.** View `Final matte`. Start with gain and gamma at 1. Raise gamma slightly for faint hair. Raise the noise floor only if sky texture leaks in.
4. **Look for problem areas.** In `Fit error`, bright areas are where the colour estimate doesn't match the plate.
5. **Output.** `Composite` gives the finished comp over the new sky. `Premult FG` gives only the foreground, ready to merge over any background. Don't add another Premult.

## Controls

| Control | Default | What it does |
| --- | --- | --- |
| Local sample radius | 35 | Blur size used to sample foreground colour from the core. |
| Local colour influence | 1 | Mix between the sampled colour and the fallback colour. |
| Fallback foreground R, G, B | 0.08, 0.055, 0.04 | Hair colour used where there is no sample. |
| Minimum RGB contrast | 0.003 | Steadies the result where hair and sky are similar. High values can remove real hair. |
| Matte noise floor | 0 | Removes very low matte values. |
| Hair gain | 1 | Strengthens the recovered matte. |
| Hair gamma | 1 | Values above 1 lift faint hair. |
| Residual suppression | 0 | Fades colour at very low alpha. High values can remove real detail. |
| QC error gain | 10 | Brightness of the two diagnostic views only. |

## Try the demo

Open `TechEdgeSky_Demo.nk` and compare the alpha of `DemoHair5`, which is the correct matte, with the tool's `Final matte` view. This is a synthetic test, not a real shot.

## The maths

For plate `C`, original sky `B` and estimated foreground `F`:

- `D = C - B` and `V = F - B`
- `alpha = clamp(dot(D, V) / max(dot(V, V), contrast^2), 0, 1)`
- final alpha is `core + (1-core) * support * hair`
- recovered foreground is `C - (1-alpha)*B`
- composite is `foreground + (1-alpha)*newSky`

## Limitations

- The result depends on the clean sky. Errors in it show up directly in the matte.
- Hair that matches the sky colour, or detail that is clipped, can't be fully recovered.
- The tool does not do tracking, clean plate creation, relighting, grain matching or temporal smoothing.
- See-through or refractive objects, such as glass, may not work.
