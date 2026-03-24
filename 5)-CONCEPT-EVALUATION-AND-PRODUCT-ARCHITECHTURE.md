# PUGH Chart

## 5.0 Design Evaluation Table

| Design Objectives              | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|--------------------------------|---------|----------|----------|----------|----------|
| Safety                         | 9       | datum    | +        | +        | -        |
| Ease of use                    | 7       | datum    | +        | +        | +        |
| Productivity (output rate)     | 8       | datum    | +        | +        | +        |
| Cost                           | 10      | datum    | -        | -        | -        |
| Weight                         | 6       | datum    | +        | -        | -        |
| Use of standard parts          | 6       | datum    | +        | +        | +        |
| Power consumption              | 4       | datum    | -        | -        | -        |
| Durability                     | 6       | datum    | +        | +        | +        |
| **Score (+)**                  |         |          | **137**  | **101**  | **65**   |
| **Score (-)**                  |         |          | **18**   | **34**   | **63**   |
| **Total**                      |         | **0**    | **119**  | **67**   | **2**    |



## 5.1 Justifications for Scores Given
## Task 3: Justification for the Scores Given

| Design | Objective | Score | Justification |
|--------|-----------|-------|---------------|
| 1 | Safety | datum | Manual needle operation involves direct human interaction and moderate risk. |
|   | Ease of use | datum | Requires continuous manual effort like feeding flowers and pulling garland. |
|   | Productivity | datum | Output depends fully on operator speed and is comparatively low. |
|   | Cost | datum | Uses minimum components like manual lever, wooden frame and simple spool. |
|   | Weight | datum | Simple wooden structure gives moderate overall weight. |
|   | Use of standard parts | datum | Only few common parts like spool and blade are used. |
|   | Power consumption | datum | Works manually and does not require electrical power. |
|   | Durability | datum | Simple construction reduces mechanical failure chances. |
| 2 | Safety | + | Motor-driven needle reduces direct hand contact and injury risk. |
|   | Ease of use | + | Hopper feeding and powered stitching reduce operator effort. |
|   | Productivity | + | Continuous motor motion increases garland making speed. |
|   | Cost | - | Motor and adaptor increase total manufacturing cost. |
|   | Weight | + | 3D printed frame makes machine lighter and portable. |
|   | Use of standard parts | + | Motor, adaptor and cutter are easily available. |
|   | Power consumption | - | Requires electrical energy unlike manual datum. |
|   | Durability | + | Controlled motion reduces sudden load variations. |
| 3 | Safety | + | Roller drive reduces manual pulling effort and improves safety. |
|   | Ease of use | + | Automatic feeding reduces user intervention. |
|   | Productivity | + | Rotary needle and motorized cutter improve output rate. |
|   | Cost | - | Battery, rollers and cutter increase system cost. |
|   | Weight | - | Additional subsystems increase machine mass. |
|   | Use of standard parts | + | Bearings, rollers and motors are standard components. |
|   | Power consumption | - | Battery charging and motors increase energy demand. |
|   | Durability | + | Smooth rotary motion reduces wear and impact loads. |
| 4 | Safety | - | Heated cutter and conveyor introduce higher operational risk. |
|   | Ease of use | + | Fully automatic feeding simplifies operation. |
|   | Productivity | + | Conveyor and vibratory feeding increase output rate. |
|   | Cost | - | Automation components increase manufacturing cost. |
|   | Weight | - | Conveyor and indexing mechanisms add weight. |
|   | Use of standard parts | + | SMPS, belts and motors are widely available. |
|   | Power consumption | - | Continuous automated working needs higher power. |
|   | Durability | + | Automated working improves consistency and life. |

## 5.2 Selected Design
<img width="885" height="401" alt="Screenshot 2026-03-24 115253" src="https://github.com/user-attachments/assets/abf4ca0c-f7ed-4cbd-a5e4-5944d0851c4e" />

## 5.3 Product Architecture

## 5.4 Function clustering
<img width="437" height="534" alt="Screenshot 2026-03-17 000614" src="https://github.com/user-attachments/assets/6ba79df2-09fe-49f1-a50a-54a4be71a159" />

## 5.5 Subsystem List
| SL. No. | Subsystem |
| :---: | :--- |
| 1 | Flower feeding system |
| 2 | Flower positioning system |
| 3 | Thread supply system |
| 4 | Needle stitching system |
| 5 | Garland transport system |
| 6 | Cutting system |
| 7 | Output collection system |
| 8 | Frame & support structure |
| 9 | Power supply |

---

## 5.6 Interaction Between Subsystems

### 5.6.1
| Subsystem ↓ / → | SS1 Feeder | SS2 Holder | SS3 Spool | SS4 Needle | SS5 Rollers | SS6 Cutter | SS7 Tray | SS8 Frame | SS9 Power |
|-----------------|-----------|------------|-----------|------------|-------------|------------|----------|-----------|-----------|
| **SS1 Feeder** | — | Flowers transferred for positioning | No direct interaction | Feeding supports stitching flow | Feeding zone before transport | No direct interaction | No direct interaction | Mounted on frame | Feed rate depends on power |
| **SS2 Holder** | Receives flowers from feeder | — | No direct interaction | Fixes flower at stitching point | Releases stitched flower to rollers | No direct interaction | No direct interaction | Rigidly mounted | Positioning depends on powered motion |
| **SS3 Spool** | No direct interaction | No direct interaction | — | Supplies thread to needle | Thread consumption affected by pulling | No direct interaction | No direct interaction | Supported structurally | Motor rotation unwinds spool |
| **SS4 Needle** | Works on flowers supplied | Receives positioned flower | Uses thread from spool | — | Stitch completion signals pulling | Stitch count defines cutting | No direct interaction | Mounted on frame | Driven by motor mechanism |
| **SS5 Rollers** | Receives loose flowers flow | Receives stitched output | Affects thread tension | Pulls after stitch cycle | — | Moves garland for cutting | Sends finished garland | Mounted on frame | Powered rotation |
| **SS6 Cutter** | No direct interaction | No direct interaction | No direct interaction | Cutting based on stitch data | Garland positioned by rollers | — | Drops garland to tray | Mounted structurally | Actuated using power |
| **SS7 Tray** | No direct interaction | No direct interaction | No direct interaction | No direct interaction | Receives garland output | Collects cut garland | — | Fixed to base | Operator may stop power |
| **SS8 Frame** | Supports feeder mounting | Supports holder alignment | Supports spool position | Supports needle mechanism | Supports roller path | Supports cutter mounting | Supports tray fixing | — | Holds motor & absorbs vibration |
| **SS9 Power** | Controls feeding speed | Controls holding actuation | Drives spool motion | Drives stitching motion | Drives roller rotation | Drives cutter action | Power OFF after collection | Mounted on frame | — |