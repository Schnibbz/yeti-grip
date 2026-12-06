<p align="center"><a href="https://github.com/Schnibbz"><img src="images/ys-header-yeti-grip.png" alt="No. 05, YETI GRIP, standing grip trainer for VOLTRA I. Version 1.0, palm rest 30 to 40 inches, design stage. YETI STRENGTH, designed by Schnibbz" width="100%"></a></p>

<p align="center"><a href="https://github.com/Schnibbz"><b>← YETI STRENGTH home</b></a> · all gear by <a href="https://github.com/Schnibbz">Schnibbz</a></p>

A standing crush-grip trainer loaded by a **VOLTRA I**. You stand at it with your palms flat on a fixed palm rest and
curl two rotating knurled grips up to meet it. The VOLTRA pulls the grips down through a single vertical rope, so the load is
whatever the VOLTRA is set to, within a 250 lb everyday / 400 lb isometric design basis.

The frame is a closed load loop: the VOLTRA pulls the bar down and itself up, and your palms push the frame down. With your palms
on the rest the training forces stay inside the frame; the feet reach 22-1/2" toward you so it resists tipping without floor anchors.

<img src="images/yeti-grip-hero.png" alt="Red powder-coated frame, black palm rest, two knurled stainless grips on a bar between sliding carriages, and a VOLTRA I docked on the base crossbar" width="100%">

> **Status, v1.0: design, not built yet.** Every dimension comes from the CAD model and was checked against it numerically. The
> strength numbers are hand calculations. Nothing has been load-tested. It has been through several rounds of design review, but
> it is unbuilt and untested. Build and use it at your own risk.

> **⚠ Unload the VOLTRA before touching any pin, knob, the rope or the carabiner.** Always pin both posts in the same hole. Read
> the warnings at the front of the build guide before you use it.

## Size

| | |
|---|---|
| Footprint | **25-1/4" wide × 35" deep** (27-5/8" wide over the clamp knobs) |
| Height | 30-3/4" to 40-3/4" at the post caps |
| Palm-rest top | **30" to 40"**, 11 settings 1" apart (should suit roughly 5'4" to 6'7"; not yet tested) |
| Start span (palm rest to grips) | **2-1/2" to 4-1/2"** in 1/2" steps |
| Closed span (JD collars against the rest) | 2.24" |
| Grips | 2 × JD Gym Equipped 8" rotating, Ø1.33", 18.10" outside to outside |
| Steel | 3 × 3 and 2-1/2 × 2-1/2 × 11 ga square tube plus laser-cut plate, about 95 lb |

<img src="drawings/drawing-1-general-arrangement-red.png" alt="General arrangement drawing: front, side and plan views with overall dimensions" width="100%">

## How it works

| Part | Detail |
|---|---|
| Base | Two 35" 3×3 feet with gussets (22-1/2" in front of the posts), joined by a 3×3 crossbar welded between them, level with the feet. |
| Height | 2-1/2" upper posts telescope into the lower posts, guided by printed liners at two points. A knurled-head 5/8" magnetic pin through one of 11 holes sets the height; a knurled stainless clamp knob (JD) on a nylon-tipped set screw takes out the rattle. |
| Palm rest | A 1/2 × 1-1/2 **4140** flat (laser-cut) in a wraparound PETG-CF cover, bolted to tall tabs on the upper posts. The grips close on plastic. |
| Moving bar | A 19-1/8" precision-ground stainless bar carrying two JD rotating grips between JD collars. One-piece Ruland collars hold the bar ends on shelves welded to two 4" carriages . |
| Carriages | 3×3 sleeves riding the upper posts on printed liners with UHMW tape. |
| Rest stop | A 5/8" pin under each carriage sets the start span: three holes front to back and two side to side give five positions 1/2" apart. The pin carries a steel tube saddle and a 3/4" **TPU bumper ring**; the carriage lands on the rubber. |
| Load | A rated **pear-shaped quick link** (Péguet Maillon Rapide, 8 mm stainless) hangs over the bar at centre, held there by two printed spacers. The **Beyond Power carabiner** clips into it, the VOLTRA rope clips into that and runs plumb down to the port. All off the shelf. |
| VOLTRA mount | A [YETI DOCK](https://github.com/Schnibbz/yeti-dock) bracket straddles the base crossbar on a retained 1" pin, with the DIY Dock on its web. |

<img src="images/yeti-grip-detail-carriage.png" alt="Close-up of a carriage on the upper post: rest-stop pin and black bumper ring under the carriage, spare rest holes, end collar on its shelf, the knurled grip, collars and the centre quick link and carabiner" width="100%">

<img src="images/yeti-grip-detail-centre.png" alt="Close-up of the bar centre: a stainless pear-shaped quick link hangs over the bar between the two JD collars and printed spacers, with the brushed aluminium Beyond Power carabiner and the VOLTRA rope below" width="100%">

<img src="images/yeti-grip-detail-knob.png" alt="Close-up of a lower post: the knurled chrome-faced 5/8 inch height pin and the knurled stainless JD clamp knob on the outboard face" width="100%">

<img src="images/yeti-grip-detail-base.png" alt="Close-up of the base: the dock bracket over the crossbar with a knurled 1 inch pin, the stainless DIY Dock and the VOLTRA I" width="100%">

## Files

| File | What |
|---|---|
| [`docs/yeti-grip-build-guide.pdf`](docs) | **Start here.** Warnings, parts list, tools, build steps, proof load, set-up, strength notes, and both drawing sheets |
| [`drawings/`](drawings) | General arrangement and fabrication drawings (PNG + PDF), including the cut list |
| [`laser/`](laser) | DXF + STEP for one OSH Cut order: palm-rest flat (1/2" 4140), gussets, shelves and stepped tabs (1/4" A36) |
| [`print/yeti-grip-palm-cover-L-petgcf.stl`, `-R-`](print) | Palm-rest cover halves, PETG-CF (4 h 56 min for both) |
| `print/yeti-grip-liner-…-standard-…` | Liners: lower-post tops (2), carriage ends (4), upper-post feet (2). Also in **tight** and **loose**: print standard first; use tight if it rattles, loose if it binds |
| [`print/yeti-grip-rest-bumper-ring-TPU95A-x2.stl`](print) | Rest-stop bumper rings, **TPU 95A**, 100% infill |
| [`print/yeti-grip-foot-cap-TPU95A-x4.stl`](print) | Foot caps, **TPU 95A**: end plug and 1/4" floor sole in one piece, press-fit into the feet (no glue, nothing to peel off) |
| [`print/yeti-grip-centre-spacer-x2.stl`](print) | Spacers that keep the quick link at the centre of the bar |
| [`laser-kd/`](laser-kd) | Bolt-together base variant: base plates, saddle flanges, crossbar end plates (1/4" A36) |
| [`jigs/`](jigs) | Drill guides for the height row and the rest-stop holes |

Everything prints without supports. Square tube and powder thickness vary, which is why the liners come in three fits instead of
asking you to print a test piece.

## What it costs

About **$895–1,205** for one (typically $1,005–1,085), at late-2026 prices.

| Group | Est. |
|---|---|
| Moving bar: 2 JD grips + collars ($310), 2 Ruland collars, precision bar, pear quick link, Beyond Power carabiner | ~$435–470 |
| Steel tube + one OSH Cut plate order | ~$255–350 |
| Magnetic pins (4 × 5/8", 1 × 1"), JD knurled knobs, post plugs, UHMW tape, screws | ~$95–185 |
| Powder coat | ~$100–200 |

The JD grips are made to order and take 7–8 weeks, so order them first. The powder coat is the biggest swing.
The full line-by-line list is in the build guide.

## Build it

The build guide has every step, as a checklist. The short version:

1. **Order** the JD grips, the collars, the bar, the OSH Cut plate and the tube.
2. **Print** the jigs, the cover, the bumper rings and foot caps (TPU), the centre spacers and one set of liners.
3. **Cut** the tube; grind the internal weld seam where the liners sit.
4. **Drill** the posts with the jigs, straight through both walls in one setup.
5. **Weld** the base and gussets; then the carriage shelves.
6. **Fit** the palm-rest tabs with the posts centred on temporary liners, then weld their sides and top.
7. **Dry fit**, **powder coat**, and fit the final liners.
8. **Assemble**, **proof-load** with dead weight at 1.25× your planned max, and start light.

## Variant: bolt-together base

Want it to ship in a box? The **knock-down** variant replaces the welded base with bolted joints. The feet are plain drilled tubes,
each lower post gets a welded saddle that straddles its foot, and a crossbar with Rogue-style end plates (turned on their side) sits **between the feet**,
sharing two 5/8" through-bolts per foot (rack-standard hardware, with crush sleeves). Four bolts in all. Everything above the feet is the same, VOLTRA height included. It packs into about **36 × 12 × 9"** and costs about $50–75 more.
Files: [`laser-kd/`](laser-kd); the differences are in the appendix of the build guide.

<img src="images/yeti-grip-kd-detail-base.png" alt="Bolt-together base: the crossbar sits between the feet; its end plate and the saddle flanges (all 3 × 9-1/2 inch) share two through-bolts in each foot" width="100%">

## Load

Design basis: 250 lb everyday with a safety factor of at least 3, and a 400 lb isometric with a safety factor of at least 2.
Hand calculations:

- **Bar** (17-4 PH H1150): about 3.0 at 400 lb with the widest hand position.
- **Palm-rest flat** (4140): about 3.6 at 400 lb in the worst hand position.
- **Palm-rest tabs**: about 7. **Shelves and welds**: 10.6–17.
- **Rest stop**: a steel tube saddle on the pin spreads a dropped rep over the whole 3/4" TPU bumper ring (estimates per load and span in the guide).
- **Tipping**: about 59–79 lb toward you, 33–44 lb sideways or away. Keep your palms on the rest and don't hang on it.
- **Load attachment**: Péguet 8 mm stainless pear quick link, rated 1,455 lb working load (3.6× the 400 lb isometric), over the bar; the Beyond Power carabiner below it.
- **It has not been load-tested.** Check that every pin is fully home before each session.

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): make it for yourself, share it and remix it with credit.
**Not for commercial use**, and remixes keep the same license.

VOLTRA and Beyond Power are trademarks of Beyond Power. JD Gym Equipped and Ruland are their own companies' marks. This is an
independent design, not made or endorsed by any of them. The VOLTRA in the pictures is a simplified stand-in, not a model of the
real product.

<br>

<p align="center"><a href="https://github.com/Schnibbz"><img src="images/ys-footer.png" alt="YETI STRENGTH. Schnibbz, designed in the USA." width="100%"></a></p>
