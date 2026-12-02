# Suspension geometry & kinematics (working name)

An open-source, 3D-first tool for designing and analysing suspension geometry:
camber, toe / bump steer, caster, KPI, scrub, trail, roll centre, anti-dive /
anti-squat, motion ratio. It supports both analysing existing cars and designing
from targets ("lock & solve").

**Status:** Phase 1, a clickable prototype. The full TypeScript app is not built yet.

- Concept, research and roadmap: [docs/research-and-concept.md](docs/research-and-concept.md)
- Example target set (Toyota MR2 rallycross): [docs/mr2-rx-targets.md](docs/mr2-rx-targets.md)
- Conventions: ISO 8855 (X forward, Y left, Z up), millimetres and degrees.
  Hardpoint names like `FL · Lower arm · inner forward` (concept doc §5.7).

## Clickable prototype
Open [prototype/suspension-prototype.html](prototype/suspension-prototype.html) in
a browser (double-click it). It needs an internet connection to load three.js.

- Double wishbone, MacPherson and multilink (five links, virtual steering axis) on either axle,
  with a separate front and rear multilink example. On the rear axle also strut with two lateral
  links and a trailing rod, and trailing arm (pure trailing arm, or semi-trailing when the pivot
  axis is swept).
- Diagram or Realistic drawing (button above the 3D view) for every suspension type. Realistic shows
  the parts as they look on a car. Double wishbone: lower arm on rubber bushings, upper arm on rod
  ends (heim / rose joints) with a ball joint at the upright, coilover. MacPherson: pressed lower arm
  on rubber bushings, strut clamped in the knuckle, spring and top mount. Multilink: five links on
  bushings with ball joints in a cast upright. Strut + links: strut, lateral links and trailing rod.
  Trailing arm: pressed arm on two bushings. All have hub, brake disc, caliper and a see-through (or
  solid) wheel. The numbers are the same.
- Isometric, front and side views. Click a point, drag the arrows, or type values. **Expand** shows
  one view over the whole window.
- Ackermann lines (front axle): the car from above with the line through each front wheel's axle, the
  rear axle line, and where the outer wheel's line would go at 100 %. Straight ahead it shows where
  the steering-arm lines meet.
- Upright build dimensions, measured from the hub so they go straight into CAD: every joint, the
  built-in angle (KPI + camber), the angle between spindle and ball-joint line, and what they mean for
  an upright made from a tube or from a plate.
- Static camber can be changed in two ways: a new upright (the hub sits at a new angle, KPI stays) or
  adjusted on the car (same upright, the upper joint or the top mount moves, KPI changes).
- **Reset all values** puts the variant back to a basic setup; Undo brings your values back.
- Wheel-travel, body-roll and rack sliders; Play animates bump and droop.
- Charts in heave, roll (camber to ground, roll steer, roll-centre height and sideways
  movement) and steering.
- mm / inch switch for everything shown (the model and the CSV stay in mm).
- Live graphs with a baseline to compare against; IC, roll centre and side-view IC
  constructions; read-outs at ride height.
- Design targets ("lock & solve"): tick KPI, caster, trail, camber gain, roll centre,
  anti-dive, bump steer, steering angle, Ackermann and more. Type a value or a range
  such as `9..12`, lock the points (or single X/Y/Z coordinates) that must stay, and
  press Solve. The proposal is shown in amber in the views and the charts; Apply or
  Discard it.
- Solve every type: the same ticked targets solved for every suspension type that fits the axle,
  side by side (targets met, largest move, full travel). Each result opens as a new variant.
- Steering layout: one button moves the rack (or toe link) between behind and in front
  of the axle, and shows arm angle, the arm angle for 100 % Ackermann, rack length and height.
- Springs and anti-roll bar: spring rate, sprung corner mass, tyre rate and bar size give wheel
  rate, ride rate, ride frequency (and the spring for a wanted frequency), and roll stiffness from
  springs and bar. Wheel rate and ride frequency can be charted through travel.
- Variants (A, B, C, D in the top bar) are whole designs side by side, for example MacPherson
  against double wishbone, or before and after. **+ Copy** makes a new variant from the one you
  have. The selector above the charts makes the dashed curves (and a grey ghost in 3D) show
  another variant. **Compare variants** lists them all and checks each against the design
  targets of the variant you are editing: the same target set for every layout.
- Whole car in roll: with a front-axle and a rear-axle variant, the app gives the roll axis
  height under the CG, the roll angle per g, and the front share of roll stiffness and of
  lateral load transfer.
- 101 engine checks run on load and compare the solver with values worked out by hand.

- Room inside the wheel: rim width, offset (ET) and rim wall define the wheel. Ball joints,
  arms, tie rods and the strut are checked against rim, tyre and hub face at full bump and
  droop combined with full lock. Parts that are too close turn red, and Solve can clear them.

Your edits are saved in the browser you use (local storage). Under **Save, open and share**:

- **Save design** downloads a `.json` file with everything (all variants, both suspension types,
  wheel, vehicle, springs, sweep, locks and targets). **Open design** loads it again.
- **Copy share link** copies a link that opens exactly this design. The design travels inside
  the link (after `#`), so nothing is stored on a server. The person opening it keeps their own
  design one Undo away.

## From the prototype into CAD
1. In the prototype, use **CAD exchange**. **Download CSV** saves the file (in the claude.ai
   preview: **Copy CSV**, paste into Notepad and save as `hardpoints.csv`).
2. **Fusion:** Utilities > Add-Ins > Scripts and Add-Ins, Scripts tab, green **+**, choose the
   folder `cad/fusion/ImportHardpoints`. Select **ImportHardpoints**, **Run**, pick the CSV.
   You get a sketch with points and link lines, and named construction points. Use a Z-up
   design.
3. **FreeCAD:** Macro > Macros..., set the macro location to `cad/freecad` (or copy the file
   to your macro folder), select **ImportHardpoints.FCMacro**, **Execute**, pick the CSV.
   You get named vertices and link lines that follow the vertices.

**Back from Fusion:** move the sketch points, then run **ExportHardpoints** (folder
`cad/fusion/ExportHardpoints`, installed the same way). In the prototype, **Import CSV** reads
the file. The design before the import becomes the baseline, so the charts show before and after.

The CSV columns are `name,id,corner,x_mm,y_mm,z_mm` (ISO 8855, mm, X from the front axle
line). Test the scripts' CSV handling with `py tests/test_cad_import.py`.

## Python prototype (older)
```
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
pytest
python -m hjuloppheng examples/double_wishbone_front.yaml
```

## Licence
MIT – see [LICENSE](LICENSE).
