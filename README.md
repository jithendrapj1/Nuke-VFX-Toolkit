# Nuke-VFX-Toolkit

Open-source tools for VFX compositing in [Foundry Nuke](https://www.foundry.com/products/nuke-family/nuke).

The tools are built from native Nuke nodes. There are no compiled plugins, so you can open any tool, see how it works and change it.

## Tools

| Tool | Use it when | You need | Status |
| --- | --- | --- | --- |
| [TechEdge Extract](TechEdge/TechEdgeExtract/README.md) v2.0 | You need hair and fine edges from a plate with no green or blue screen, and you have no clean background | Plate, rough roto | Experimental |
| [TechEdge Sky](TechEdge/TechEdgeSky/README.md) v1.0 | You are replacing a sky and can rebuild the original sky as a clean plate | Plate, clean sky, new sky, core matte, edge matte | Experimental |

Start with **TechEdge Extract** if you don't have a clean background.

## Status

Both tools are experimental. The matte maths has been checked on synthetic data outside Nuke. The tools have not been tested inside Nuke yet, so no Nuke version is listed as supported. Test them on your own shot before using them in production.

The checks are recorded in each tool's `QC_TESTS.txt`.

## Install

### Quick use, no install

1. Download the repository (**Code > Download ZIP**) and unzip it.
2. In Nuke, choose **File > Import Script** and pick `TechEdgeExtract.nk` or `TechEdgeSky.nk`.

The tool arrives as a normal Group and is saved inside your script. You can copy and paste it between scripts, and render machines don't need anything installed.

### Permanent menu install

1. Copy `TechEdgeExtract.gizmo` and `TechEdgeSky.gizmo` into your `.nuke` folder. On Windows this is `%USERPROFILE%\.nuke`.
2. Add these lines to the end of your `menu.py` in the same folder. Keep anything already in the file.

```python
import nuke
nuke.menu('Nodes').addCommand('TechEdge/Extract', 'nuke.createNode("TechEdgeExtract")')
nuke.menu('Nodes').addCommand('TechEdge/Sky', 'nuke.createNode("TechEdgeSky")')
```

3. Restart Nuke.

Gizmos must be installed on every machine that opens or renders the script. For farm renders, use the `.nk` version.

## How TechEdge works

Every pixel in a hair edge is a mix of the subject and the background behind it. TechEdge estimates both colours, works out how much of each is in the pixel, and removes the original background from the result. It does not blur or shrink the recovered matte.

Work in a scene-linear colour space. The foreground output is already premultiplied, so merge it straight over the new background and don't add another Premult.

## Limitations

- No tool can recover every hair from a plate without a green or blue screen. Results are weakest where hair and background are nearly the same colour, where highlights are clipped, or where the background is busy.
- There is no temporal smoothing. Check moving shots for flicker and animate the roto or controls if needed.

## Feedback and contributions

Bug reports, test results and pull requests are welcome. Please [open an issue](https://github.com/jithendrapj1/Nuke-VFX-Toolkit/issues) and include:

- your Nuke version and operating system
- the tool name and version
- what you expected, what happened, and any error text

## Licence

Released under the [MIT License](LICENSE).

Developed by Jithendra Pedhamalla, Lead VFX Compositor. [LinkedIn](https://www.linkedin.com/in/jithendra-pedhamalla)
