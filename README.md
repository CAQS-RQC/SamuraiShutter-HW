# SamuraiShutter
Fast compact in-house laser shutter.

Initial design from https://arxiv.org/abs/1509.01566, mechanical and electrical design improved by Tubingen U (Jonas Drotleff as contact). Our work is a fork of TubingenU.

- 3D models from Inventor 2026 but also exported as STP (3D print).
- PCB design files from KiCad 10 as well as manufacturing files (we use P-Ban for naked board and and Mouser for chips).
- Rough LTspice transient simulation for the output filter. 
- Some documentation from Tubingen U internal wiki.

# BOM and infos
## PCB
- Made at PBAN standard FR-4 1.6mm 2 layers
- Wires AWG28 (small)
    - PCB → motor
    - PCB → power supply
- SMA to trigger (**2-4ms delay expected, jitter is low** but delay will vary per unit ⇒ characterization needed.)

## Assembling the shutter
- Print the base mount + clamp + blade
    - Drill **slowly** using a “thread tap” on the thin sides
        - M3 on the sides (2 holes)
        - M4 on the bottom (1 central hole)
        - ***PLA will melt if you go too fast***
- Glue rubber on both sides following the lip guide
    - Ref. ? 
    - _I initially got 2mm rubber (ＭＢＬ－１００ 27068588) but broke the base mount lip trying to fit in the 1.7mm hole_. We will widen the hole to house this specific reference.
- Flatten the motor axle, so the blade doesn't slide easily.
- Put the blade on the motor.
- Clamp the motor using M3x6 screws
    - Ref. PNN7RE08JD

## Putting it on the optical table
### Classic post
Just use a standard optical post e.g. 20mm M4 and screw it in.
### Vibration isolation
Need to add a vibration isolation spacer e.g. RS 0714722.

- Tubingen does a stack post 9mm + 10mm isolation spacer + spacer 1mm = 20mm
- Maybe for us post 10mm + 10mm isolation spacer?
    - Seems like we don’t have 9mm posts in stock. If we need custom then let’s just make 10mm, *but maybe I’m missing something obvious?*
