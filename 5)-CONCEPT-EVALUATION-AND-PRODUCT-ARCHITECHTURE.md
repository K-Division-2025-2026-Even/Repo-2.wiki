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
| 1 | Ease of use | datum | Requires continuous manual effort like feeding flowers and pulling garland. |
| 1 | Productivity | datum | Output depends fully on operator speed and is comparatively low. |
| 1 | Cost | datum | Uses minimum components like manual lever, wooden frame and simple spool. |
| 1 | Weight | datum | Simple wooden structure gives moderate overall weight. |
| 1 | Use of standard parts | datum | Only few common parts like spool and blade are used. |
| 1 | Power consumption | datum | Works manually and does not require electrical power. |
| 1 | Durability | datum | Simple construction reduces mechanical failure chances. |
| - |      -      |   -    |                             -                          |
| 2 | Safety | + | Motor-driven needle reduces direct hand contact and injury risk. |
| 2 | Ease of use | + | Hopper feeding and powered stitching reduce operator effort. |
| 2 | Productivity | + | Continuous motor motion increases garland making speed. |
| 2 | Cost | - | Motor and adaptor increase total manufacturing cost. |
| 2 | Weight | + | 3D printed frame makes machine lighter and portable. |
| 2 | Use of standard parts | + | Motor, adaptor and cutter are easily available. |
| 2 | Power consumption | - | Requires electrical energy unlike manual datum. |
| 2 | Durability | + | Controlled motion reduces sudden load variations. |
| - |      -      |   -    |                             -                          |
| 3 | Safety | + | Roller drive reduces manual pulling effort and improves safety. |
| 3 | Ease of use | + | Automatic feeding reduces user intervention. |
| 3 | Productivity | + | Rotary needle and motorized cutter improve output rate. |
| 3 | Cost | - | Battery, rollers and cutter increase system cost. |
| 3 | Weight | - | Additional subsystems increase machine mass. |
| 3 | Use of standard parts | + | Bearings, rollers and motors are standard components. |
| 3 | Power consumption | - | Battery charging and motors increase energy demand. |
| 3 | Durability | + | Smooth rotary motion reduces wear and impact loads. |
| - |      -      |   -    |                             -                          |
| 4 | Safety | - | Heated cutter and conveyor introduce higher operational risk. |
| 4 | Ease of use | + | Fully automatic feeding simplifies operation. |
| 4 | Productivity | + | Conveyor and vibratory feeding increase output rate. |
| 4 | Cost | - | Automation components increase manufacturing cost. |
| 4 | Weight | - | Conveyor and indexing mechanisms add weight. |
| 4 | Use of standard parts | + | SMPS, belts and motors are widely available. |
| 4 | Power consumption | - | Continuous automated working needs higher power. |
| 4 | Durability | + | Automated working improves consistency and life. |

## 5.2 Selected Design

## 5.3 Product Architecture

## 5.4 Function Clustering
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
| Subsystem 1 | Subsystem 2 | Subsystem 5 |
| :--- | :--- | :--- |
| **Spatial** | Feeder outlet aligned with holding clamp position | Feeding zone located before transport rollers |
| **Data** | Operator adjusts feed rate based on holding capacity | Feeding stops when transport is paused |
| **Material** | Flowers transferred from feeder to holder | Loose flowers enter garland path |

### 5.6.2
| Subsystem 2 | Subsystem 4 | Subsystem 8 |
| :--- | :--- | :--- |
| **Spatial** | Holder fixes flower at stitching point | Holder mounted rigidly on structure |
| **Data** | Stitch cycle starts after proper positioning | Alignment maintained through structural design |
| **Material** | Flower is penetrated by needle & thread | Mechanical load transferred to frame |

### 5.6.3
| Subsystem 3 | Subsystem 4 | Subsystem 9 |
| :--- | :--- | :--- |
| **Spatial** | Spool placed near needle path | Motor rotation influences spool unwinding |
| **Data** | Thread tension adjusted during stitching | Speed variation changes thread consumption |
| **Material** | Thread supplied continuously for garland | Energy converted into thread motion |

### 5.6.4
| Subsystem 4 | Subsystem 5 | Subsystem 6 |
| :--- | :--- | :--- |
| **Spatial** | Needle zone before pulling rollers | Stitching defines cutting location |
| **Data** | Pull starts after stitch completion | Stitch count decides cut timing |
| **Material** | Stitched garland moves forward | Garland passed for separation |

### 5.6.5
| Subsystem 5 | Subsystem 6 | Subsystem 7 |
| :--- | :--- | :--- |
| **Spatial** | Roller path leads to blade | Transport outlet near collection tray |
| **Data** | Movement stops during cutting | Operator monitors garland length |
| **Material** | Garland positioned for cutting | Finished garland delivered |

### 5.6.6
| Subsystem 6 | Subsystem 7 | Subsystem 9 |
| :--- | :--- | :--- |
| **Spatial** | Cutter placed above tray | Power unit positioned near cutting mechanism for easy actuation. |
| **Data** | Cutting action triggered manually / automatically | Power control signal determines cutter ON/OFF timing. |
| **Material** | Garland segment falls into tray | Electrical / mechanical energy supplied to perform cutting action. |

### 5.6.7
| Subsystem 7 | Subsystem 8 | Subsystem 9 |
| :--- | :--- | :--- |
| **Spatial** | Tray fixed to machine base | Output tray located away from power components for safe collection. |
| **Data** | Collection capacity monitored | Operator may switch off power after tray is filled. |
| **Material** | Weight transferred to structure | No direct material transfer; only finished garland handling after powered operations. |

### 5.6.8
| Subsystem 8 | Subsystem 9 | Subsystem 9 (cont.) |
| :--- | :--- | :--- |
| **Spatial** | Motor mounted on frame | Frame provides mounting space and alignment support for power unit. |
| **Data** | Vibrations controlled by structure | Structural rigidity helps maintain stable motor performance. |
| **Material** | Load & force distribution | Motor weight and vibration loads are absorbed by the frame structure. |