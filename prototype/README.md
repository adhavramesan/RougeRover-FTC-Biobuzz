# BIOBUZZ competition robot (concept, not approved by the team)

Mecanum drive, floating intake, lift and kicker, flywheel launcher on a turret with an adjustable hood.
Estimated mass about 10 kg with solid printed parts. 7 motors and 2 servos. Designed for a Dremel DigiLab 3D45 (parts under 250 x 150 x 165 mm) and REV parts.

## Contents
- `cad/main.asm.txt`: the assembly. `cad/*.part.txt`: each part (Partdown CAD language, mm, Z up).
- `cad/*.tab.txt`: the Try it, Build it, Full match and Aim shot tabs.
- `cad/*.test.txt` and `cad/*.stress.txt`: the six strength tests (estimates only, safety factor target 2).
- `cad/design.json`, `printer.txt`, `manifest.txt`: settings.

## Open it
Source lives in the "BIOBUZZ competition robot" 3D Builds artifact on claude.ai. These files are a copy of its project folder.
STEP, STL and 3MF files come from the Build it tab's download buttons.

## Known limits
- Strength results are estimates, not a safety check. Have someone qualified review before use.
- Guesses: screw patterns, ring bearing size, flywheel pulley, ball grip and weight, HIVE tilt (40 deg), about 7 balls to tip the HIVE.
- Holds 4 POLLEN but only 3 NECTAR. The intake cannot reach corner balls. The intake roller, front flap wheels and the turning launcher are exposed: switch off before reaching in.
- No robot code is written yet.
