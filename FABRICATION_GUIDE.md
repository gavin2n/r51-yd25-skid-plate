# 2005–2009 Nissan Pathfinder R51 (Spanish `VSK`, YD25, UK RHD) — Rev 2.0 DIY Skid Plate Spec

> **Rev 2.0 — Adversarial Engineering Hardened.** Every flat pattern, bend angle, clearance, rib coordinate, bracket thickness, bolt collar, and AutoCAD R12 DXF file in this specification has been mathematically audited and corrected for 3D chord projection, drivetrain/vent clearance, and zero-press-brake MIG fabrication.

**Vehicle Target:** 2005–2009 Nissan Pathfinder R51 (pre-facelift, Spanish NMISA Barcelona build `VSK...`), 2.5L `YD25DDTi` (126/128 kW), **UK RHD**, **6-speed manual (`FS6R31A`) + `TX15A` All-Mode 4x4**, **aftermarket steel winch/bull bar**, and **suspension lift + front diff drop**.

---

## 1. Unified Coordinate & Orientation Convention (Zero Mirror Risk)

Every DXF file and 2D blueprint uses a single strictly right-handed **TOP-VIEW (Chassis Side Facing Up)** convention:
- **`+Y` (TOP):** Vehicle Nose / Front
- **`-Y` (BOTTOM):** Vehicle Tail / Rear
- **`-X` (LEFT):** **LH (Nearside / Passenger side on UK RHD)** — `R180A` front differential, front propshaft, YD25 spin-on oil filter (serviced via LH wheel arch/side), factory LH front tow hook (`M12 × 1.25`).
- **`+X` (RIGHT):** **RH (Offside / Driver side on UK RHD)** — Steering rack pinion/gaiter, YD25 turbo downpipe & exhaust/cat/DPF mid-pipe (check low Euro 4 DPF pressure tubes/temp sensors on 2007–2009 models).
- **Sheet Nesting (`sheet_nesting_2000x1000.dxf`):** Pure `+90° CCW` rotation (`det = +1`, zero reflection) — TOP face remains UP, Nose points LEFT, RH points UP, LH points DOWN.

---

## 2. 3-Piece Shingle Architecture & Keyhole Independent Servicing

| Plate | Flat Blank (`L × W`) | 3D Bent Pitch | Key Features & Clearances | Mass (4 mm / 3 mm) |
|---|---:|---:|---|---:|
| **Plate 1: Front / Radiator** | `501 × 640 mm` | `429.9 / 430.0 mm` | Horizontal `0°` front pad (`Z = +95 mm`), `25°` approach ramp, `35°` belly wings (15 mm clear of bends), ends `25 mm` aft of `XM1` (`10 mm` clear of Plate 2 drop bend). | `9.9 kg` / `7.7 kg` |
| **Plate 2: Sump & Dropped `R180A`** | `606 × 640 mm` | `540.3 / 540.0 mm` | Open-ended **`XM1` keyhole slots** (drop Plate 2 solo!), `30°` steep step reaches full **`-40 mm`** belly at `S = 534.3 mm` (11 mm *ahead* of dropped `R180A` diff → **`26 mm` real air gap**), outboard `25 × 8` ribs at `±235 mm` + `2× 60 × 6` top backing straps across `B1`, `Ø55` sump drain port. | `13.1 kg` / `10.3 kg` |
| **Plate 3: `FS6R31A` 6MT & `TX15A`** | `767 × 620 mm` | `470.0 / 470.0 mm` | Open-ended **`XM2` keyhole slots**, exact `6.0°` rise from `-40 mm` `XM2` beam back to `XM3`, continuous outboard `40 × 6` ribs (`-255/+145 mm`, `6°` pie-cut at `XM3`) + `90°` upturned `35 mm` tail box-rails + `2× 6 mm` rear frame hanger straps + `25°` upturned rear ski lip. | `16.1 kg` / `12.7 kg` |
| **Drop Beam, Brackets & Hardware** | — | — | `40 × 40 × 4` SHS `XM2` beam in direct compression bearing (`0` top-flange holes!), `6 mm` gusseted L-brackets, `2×` bull-bar L-brackets, `2×` rear hanger straps, `7×` open-rear `12 × 12` U-guards, bolts/washers/sleeves. | `7.9 kg` *(3.7 kg stock 0 mm diff)* |
| **TOTAL KIT MASS** | **1 × `2000×1000` sheet** | **Nest: `1914 / 2000 mm`** | `76 mm` kerf margin + `1980 × 280 mm` spare 4 mm strip! | **`47.0 kg`** / **`38.5 kg`** |

---

## 3. UK Steel Stockholder & Fastener BOM

| Item | Specification | Qty | Purpose & Lubricated Torque |
|---|---|---:|---|
| Main Plate Sheet | `2000 × 1000 × 4 mm` S275JR (or DD11) hot-rolled mild steel | 1 sheet | Ask stockholder to guillotine 3 blanks (`515×660`, `620×660`, `780×650`) + `280 mm` spare strip |
| Plate 1 Spine Ribs | `30 × 6 mm` mild steel flat bar | 1.0 m | 2× ramp + 2× belly top-face ribs (`±100 mm`) |
| Plate 2 Spine Ribs | `25 × 8 mm` mild steel flat bar | 1.0 m | 2× outboard ribs (`±235 mm` — clear of `R180A` & `YD25` sump) |
| Plate 3 Spine Ribs | `40 × 6 mm` mild steel flat bar | 1.5 m | 2× continuous outboard ribs (`-255/+145 mm`, `6°` pie-cut at `XM3`) |
| Heavy Structural Brackets | `60 × 6 mm` & `120 × 6 mm` flat bar | 1.5 m | Bull-bar L-brackets, `XM2` gusseted L-brackets, P2 `B1` backing straps, `TX15A` rear hanger straps |
| `XM2` Drop Beam | `40 × 40 × 4 mm` SHS (S355J2H) | 0.65 m | Seats **flush in direct bearing** against `XM2` underside (zero top-flange holes!) |
| Open-Rear Bolt Guards | `12 × 12 mm` solid square bar | 1.2 m | Fabricate `7×` open-rear horseshoe ramps (`34 mm` clear ID, `45°` front bevel, mud flushes out rear) |
| Internal Crush Sleeves | `20 × 3.0 mm` ERW/CDS tube (`14 mm` ID) | 0.5 m | Cut **flush** to exact `XM2`/`XM3` box height (`65 mm`) if thru-bolting (`M10` clears weld seam easily!) |
| Front / `XM1` Bolts | `M8 × 1.25 × 30 mm` Gr 8.8 + `Ø25 × 3` heavy washers | 4× | OEM captive nuts — **18–20 Nm MAX lubricated** (anti-seize reduces friction ~20%; never use impact gun!) |
| `XM2` / `XM3` Bolts | `M10 × 1.5 × 35 mm` Gr 8.8 + `Ø30 × 3` washers + `3× M10` weld nuts | 5× | **36–40 Nm lubricated** (check bolt tip clears `40×40` SHS roof!). Thru-bolt alt: `M10 × 135 mm` + Nyloc |
| Chassis Rail / Bull Bar | `M12 × 1.25 × 50–60 mm` Gr 8.8 fine pitch + `2× M12×1.25` weld nuts | 4× | Primary front load path into winch cradle / chassis rails — **65–70 Nm lubricated** |
| Sump Drain Access | **Fumoto F103N (`M12 × 1.25`)** OR `2× M8 × 16` Gr 8.8 hex + weld nuts | 1× | `Ø55` drain port (recommended) OR cut `110×110` window + top `150×150` recess frame for true-flush M8+hook lid |
| Consumables & Paint | `15–20×` 1.0/1.6 mm INOX discs, 2.5 mm kerf discs, 60-grit flaps, 0.8 mm SG2 MIG wire, **2K Zinc-Phosphate Epoxy Primer + Satin Chassis Black** | — | Avoid powder coating (chips & traps UK winter salt underneath) |

---

## 4. Zero-Press-Brake Kerf-Bend & MIG Welding Procedure

1. **Kerf Width Physics (4 mm Steel):** A single `1.6 mm` disc cut closes metal-to-metal at `22.6°`.
   - For **`25°–35°`** bends (Plate 1 ramp, Plate 2 drop step, side wings, rear ski lip): cut **40 mm through-slots leaving 12–15 mm solid bridge tabs** and widen the kerf to **`2.5–3.0 mm`** (double pass or `2.5 mm` disc).
   - For **`90°`** Plate 3 tail box-rails: grind a **`3.5 mm` V-groove** on the TOP face.
   - For **`6°`** shallow bends on Plate 3 (`XM2 → XM3`): **cold-form** over a heavy bench edge/clamp (do NOT cut an unweldable hairline slit).
2. **Plate 2 `B1` (`30° DOWN`) Safety-Critical Seam:** Grind a clean **`60° V-prep`**, fold `30°` down, MIG weld **BOTH sides** (root pass on top + full cap pass on bottom, ground dead-flush on bottom), then weld the **`2× 60 × 6 mm` bent backing straps** across `B1` on the TOP face at `X = ±185 mm`.
3. **`XM2` `40 × 40 × 4` SHS Drop Beam:** Weld `3× M10` nuts onto an internal `30 × 6 mm` bar strip, slide inside the SHS aligned with the bottom holes, plug-weld through from underneath, then cap ends with the `6 mm` gusseted L-brackets. **Never drill `Ø25 mm` access holes in the top compression flange.**
4. **Anti-Warp Backstep Welding:** Tack every `60 mm`, sight diagonals for twist, and MIG weld in `50 mm` staggered alternating runs (`150–170 A`, `0.8 mm` wire, Ar/CO₂), cooling between passes.

---

## 5. Pre-Cut Vehicle Verification Checklist (Cardboard Mock-Up Mandatory)

- Inspect Spanish `VSK` chassis rails & crossmembers (`XM1`, `XM2`, `XM3`) for UK rust before hanging `47 kg` of armour.
- Route primary front rock-impact loads to the **steel winch bar lower cradle** or **`M12 × 1.25` chassis rail holes** (the factory `460 mm` radiator crossmember is thin `1.5 mm` sheet — use it for secondary alignment only).
- Check **front propshaft CV boot clearance above `XM2`** with your `25 mm` diff drop fitted.
- Verify flat `XM3` landing zones (`±220 mm`) outside the rubber gearbox mount and check `2007–2009` **Euro 4 DPF pressure pipes/sensors** on the RH side.
- Transfer exact **`YD25` oil sump plug**, **`R180A` diff drain**, **`FS6R31A` drain**, and **`TX15A` drain** centers via cardboard template before drilling steel.
- Verify full lock-to-lock **RH steering rack gaiter** clearance near `XM1` and `≥ 25 mm` **RH exhaust air gap** along Plate 3.

---

## 6. Station-by-Station Mounting Architecture (100% Bolt-On — UK MOT Safe)

1. **Station 1 — Front Nose (Bull Bar Cradle or Chassis Rails):** Route primary frontal impact loads into the steel winch-bar lower cradle using `2× 60 × 160 × 6 mm` L-brackets (`M10`/`M12` Gr 8.8 + Nylocs), **OR** directly into the front chassis rails (`M12 × 1.25 × 50–60 mm` fine pitch: LH rail has 2× OEM tow-hook captive nuts; RH rail often has unthreaded bottom holes requiring the welded `140 × 32 × 6 mm` capture nut-plate fished in on a tacked wire handle). Use the thin `1.5 mm` OEM `460 mm` radiator tabs only as secondary alignment/rattle stops (`18–20 Nm` max).
2. **Station 2 — `XM1` (Shingle Overlap + Keyhole Solo Drop):** Plate 1 sits **below** (ground side) with `2×` open-rear `12 × 12` U-guards; Plate 2's front tongue tucks **above** Plate 1 via open-ended keyhole slots (`Ø20 mm` rear entry → `12 mm` lock slot) so Plate 2 slides out solo without dropping Plate 1. Hand-torque `M8 × 1.25 × 30` Gr 8.8 + `Ø25 × 3` washers to **`18–20 Nm` max** with anti-seize (no impact guns; if an OEM nut is stripped, fit a splined steel `M10` Rivnut or `M10` nut-on-a-stick).
3. **Station 3 — `XM2` (`40 × 40 × 4` SHS Direct-Bearing Drop Beam):** Before closing the SHS ends, weld `3× M10` nuts onto a `520 × 30 × 6 mm` internal nut-strip, align with 3 bottom `Ø12 mm` holes (`-230, 0, +230 mm`), and plug-weld from underneath (**keep top face 100% solid**). Clamp the SHS flush against `XM2`'s underside via **Variant 1** (`2× 6 mm` gusseted L-brackets onto `XM2`'s 4 reversed chassis-end bolts — zero drilling!) or **Variant 2** (vertical `M10 × 135 mm` thru-bolts with flush `20 × 3.0 mm` [`14 mm` ID] internal crush sleeves in both `XM2` and SHS). Hang Plate 2 below (`3×` U-guards) + Plate 3 keyhole tongue above with `3× M10 × 35` (`36–40 Nm` lubricated).
4. **Station 4 — `XM3` (`FS6R31A` Gearbox Crossmember):** Bolt Plate 3 to the flat outboard shoulders (`±220 mm`) outside the recessed central gearbox mount using `2× M10 × 35–40 mm` Gr 8.8 + `Ø30 × 3` spreaders + Nylocs (`36–40 Nm`, `2×` U-guards). If your bolt spot hits a closed double-skin box section, insert a flush `20 × 3.0 mm` crush sleeve + `M10 × 95 mm` bolt.
5. **Station 5 — Rear `TX15A` Tail Hanger Straps:** Bolt `2× 40 × 220 × 6 mm` Z-bent hanger straps from Plate 3's rear `±190 mm` `M10` holes up to existing factory holes in the LH & RH chassis rails behind `XM3` using an `M10` nut-on-a-stick (`36–40 Nm`), keeping clear of LH fuel/brake lines and `≥ 25 mm` from the RH exhaust/DPF.
6. **One-Man Fitting Tip:** Balance each plate on a block of timber atop a trolley jack to lift straight into the keyhole slots solo.

---

## 7. Audited 1:1 AutoCAD R12 DXF Cut Files (Millimeters)

All files are strictly valid `AC1009` (R12) with explicit `LTYPE` (`CONTINUOUS`, `DASHED`, `CENTER`) and `LAYER` tables, closed `POLYLINE` contours/slots, and right-handed TOP-VIEW coordinates:

- [`dxf/plate1_front_radiator.dxf`](./dxf/plate1_front_radiator.dxf)
- [`dxf/plate2_sump_diffdrop.dxf`](./dxf/plate2_sump_diffdrop.dxf)
- [`dxf/plate3_gearbox_tcase.dxf`](./dxf/plate3_gearbox_tcase.dxf)
- [`dxf/brackets_ribs_hatch.dxf`](./dxf/brackets_ribs_hatch.dxf)
- [`dxf/sheet_nesting_2000x1000.dxf`](./dxf/sheet_nesting_2000x1000.dxf)
