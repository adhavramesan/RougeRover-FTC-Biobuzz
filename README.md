# Rogue Rovers · FTC #40005

**BIOBUZZ 2026–27 · Team prototype under review**

Our teammate proposed a mecanum robot with a floating intake, lift, kicker and turret-mounted flywheel. The adjustable hood changes the launch angle. We're evaluating this design for our January 15 scrimmage. The current estimates are seven motors, two servos and about 10 kg with solid printed parts. We still need to weigh the build and test it on the field.

## Explore the prototype

Start with the [designer’s notes](prototype/README.md) and [main assembly](prototype/cad/main.asm.txt). The files use Partdown 2 with millimetres and Z up. GitHub displays the source as text. To get a 3D model, export STEP from **Build it** in the original Claude 3D Builds project.

| Source | What to review |
| --- | --- |
| [Build it](prototype/cad/build_it.tab.txt) | Printing, cutting and assembly order |
| [Try it](prototype/cad/try_it.tab.txt) | Driver interaction and turret movement |
| [Aim shot](prototype/cad/aim_shot.tab.txt) | Launch angle and speed assumptions |
| [Full match](prototype/cad/full_match.tab.txt) | Match simulation assumptions |
| [Intake impact case](prototype/cad/intake_hit.test.txt) | One of six simulated load cases. All six require physical validation. |

Keep this first export together when proposing changes. Include the original dimension, proposed change and test results in each design review.

## First build priorities

| Question | How we'll check it |
| --- | --- |
| Can we build it with our kit? | Match the motor models, screw patterns, turret bearing and pulley to parts on hand. |
| Can it pick up POLLEN near a wall? | Try ten approaches each from the left, centre and right. Record corner misses separately. |
| Can it feed one piece at a time? | Run the lift and kicker with the launcher disabled. Count jams and double feeds at several turret angles. |
| Can it score consistently? | Record range, hood angle, flywheel speed, battery voltage and hits from one marked position. |

We’ll use these results to decide whether to change the intake reach, add guards or revise the launcher. The Java control software is still planned.

## Our team and match strategy

We are creating our first competition robot as a group. Many of us are new to FTC. We have both school and Unique World Robotics facilities where we can use a REV system, 3D printer and aluminium and polycarbonate cutters and drills. There is also another team at our school – MetalMech. A previous team’s robot was analysed as part of that team’s work. Now, however, Rogue Rovers is creating its own robot.

We aim to create a robot which may be driven, gathered and scored using a consistent location. We will use this to record information relating to both computer aided design (CAD) and Java programming as well as making notes to provide to officials.

Our driver will gather POLLEN and direct the turret to locate a scoring area. Some robots in analysed matches stopped by the boundary of the playing area – either with a wheel, cord or sign – and disrupted their scoring process. As a result we positioned the robot’s wheels behind protective side covers and created interchangeable sign sections.

We aim to perform scoring operations quickly and reliably. Initially we will implement a static scoring operation. Later, once we understand how range, battery charge and wheel speed impact on scoring accuracy, we will try moving scoring operations.

1. Approach POLLEN (or position by the base of a FLOWER).
2. Centre and feed items into a line. Stop gathering at the allowed ‘in hand’ point and count items in progress.
3. Recognise the appropriate target for your team and check the HIVE. Maintain hold of an item until the correct target has been recognised.
4. Accelerate the flywheel and position the turret. Position the robot’s scoring hood.
5. Fire one item and confirm it has left. Then wait for the wheels to re-accelerate.

As mentioned, our initial robot is designed for gathering POLLEN. Separately, we will decide how to place items into the top of a FLOWER for scoring.

Prior to attending any matches, refer to both the official FTC game description and team information at https://ftc-resources.firstinspires.org/ftc/game/cm-html. We assume that the initial 18” cube will be used and that teams may carry a maximum of four items. Please also check the latest information regarding ‘in hand’, NECTAR, shooting direction, team signs and both robot and electrical restrictions prior to going to matches.
