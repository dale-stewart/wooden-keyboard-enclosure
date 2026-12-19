# Wooden Keyboard Enclosure

A walnut replacement enclosure for a Logitech wave-style keyboard (K850 / MK850 type), carved on a Laguna iQ CNC router.

## Goals

- Replace the plastic upper and lower case with walnut.
- Keep the original electronics: membrane, rubber dome sheet, PCB, battery contacts and keycaps.
- Keep the original palm rest.
- Make the key-frame in wood too. In the original it is molded into the upper shell and guides the keycaps.

## Photos

All photos are taken from directly above on a cutting mat with an inch ruler.

| File | Contents |
|---|---|
| `01-bottom-case-exterior.jpg` | Bottom case, outside: screw holes, rubber feet, battery door, tilt-leg slots, receiver slot. (Slightly blurry; needs a retake.) |
| `02-bottom-case-interior-membrane-pcb.jpg` | Bottom case, inside: membrane in place, PCB at lower right, screw bosses, ribs. |
| `03-top-case-underside-domes.jpg` | Top case, underside: rubber dome sheet over the key-frame, screw bosses, back ribs. |
| `04-assembled-top-with-keys.jpg` | Assembled keyboard from above, keycaps and palm rest in place. |
| `05-palm-rest.jpg` | Palm rest pad on its own. |

Overall size is roughly 18" × 8", so the case fits on the iQ bed in one piece.

## How the keys work

- Each keycap stem slides in a guide molded into the upper shell and presses a rubber dome onto the membrane.
- The keycaps snap in, and the frame holds them captive: clips on the keycap hook under a ledge on the underside of each key opening.
- Keycaps can be removed with needle-nose pliers.

## Design approach

### Constraints of a 3-axis router
- **No undercuts.** The catch ledges under the key openings can't be cut from the top. There are two ways to make them:
  - **Machine both sides:** cut the openings from the top, flip the board onto alignment pins, and pocket the underside so the ledge is left behind.
  - **Laminate two layers:** a thin top plate has the tight openings and forms the ledge, and a thicker layer underneath has larger openings that give the clips room.
- **Inside corners** are rounded to match the radius of the bit that cuts them. Key openings need small bits, or extra relief cut into the corners.
- **The original case's snap clips and hollow screw bosses won't be copied.** The wood parts will be held together with screws and brass threaded inserts.
- **The wave-shaped top surface** will be carved in 3D with ball-end bits.

### Walnut considerations
- **Thin ledges** in walnut can split along the grain when a keycap snaps in. If the test piece shows this happening, the fallback is a thin hidden layer of hard maple or baltic birch glued under the walnut to form the ledges.
- **Wood movement:** expect up to about 1/16" of seasonal change across the ~8" depth.
  - Run the grain along the length of the keyboard.
  - Use quartersawn stock if possible.
  - Make the screw holes across the width slots instead of round holes.
- **Glue-up:** the blank will likely need two or three boards glued together. Let it rest for a few days before machining.
- **Finish:** use a thin finish that soaks in (oil or wipe-on poly) inside the key openings, and keep finish off the catch ledges.
- **Floor:** the membrane needs a dead-flat surface to rest on.
- **Wireless signal:** wood doesn't block it, but keep metal hardware away from the PCB's antenna area.

### Bits to buy
| Bit | What it's for |
|---|---|
| 1/4" compression spiral | Cutting the outline and clearing the large pockets |
| 1/4" ball nose | Roughing the wave-shaped top surface |
| 1/8" ball nose | Finishing passes on the wave surface |
| 1/8" two-flute downcut | Key openings, with crisp top edges |
| 1/16" two-flute (buy spares) | Tight inside corners and the ledge pockets underneath |
| 60° or 90° V-bit | Chamfers and engraving |

Check that you have a 1/8" collet for the iQ's spindle, since the small bits use 1/8" shanks.

## Plan

1. Collect the measurements and photos listed below.
2. **Test piece:** one row of key openings with clearances graded from tight to loose, cut in walnut with the production bits. Snap real keycaps into it to find the right clearance and to check whether walnut ledges hold up.
3. **Parametric model** (CadQuery or OpenSCAD), driven by the measurements, exporting STEP and DXF files for CAM.
4. Test cut the full case in MDF, then cut it in walnut.

## Still to collect

The full list of photos and measurements still needed is in [CHECKLIST.md](CHECKLIST.md).
