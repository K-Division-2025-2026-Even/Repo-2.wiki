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


| Design No. | Objective                     | Score Allocated | Justification for the Score |
|------------|------------------------------|-----------------|-----------------------------|
| 1 | Safety | datum | Baseline because manual needle operation involves direct human interaction and moderate risk is present. |
| 1 | Ease of use | datum | Baseline as operation requires continuous manual effort like feeding flowers and pulling garland. |
| 1 | Productivity (output rate) | datum | Baseline since garland production rate depends fully on operator speed and is comparatively low. |
| 1 | Cost | datum | Baseline because this concept uses minimum components like manual lever, wooden frame and simple spool system. |
| 1 | Weight | datum | Baseline as wooden and simple structure gives moderate machine weight without additional mechanisms. |
| 1 | Use of standard parts | datum | Baseline since only few common components like thread spool and blade are used. |
| 1 | Power consumption | datum | Baseline because machine does not require electrical power and works manually. |
| 1 | Durability | datum | Baseline as simple construction reduces chances of mechanical failure but depends on operator handling. |

| 2 | Safety | + | Motor-driven needle reduces direct hand contact and injury risk. |
| 2 | Ease of use | + | Hopper feeding and powered stitching reduce operator effort. |
| 2 | Productivity (output rate) | + | Continuous motor motion increases garland making speed. |
| 2 | Cost | - | Addition of motor and power adaptor increases overall cost. |
| 2 | Weight | + | Full 3D printed frame makes the machine lighter and portable. |
| 2 | Use of standard parts | + | DC motor, blade cutter and adaptor are easily available standard components. |
| 2 | Power consumption | - | Machine requires electrical energy unlike manual datum. |
| 2 | Durability | + | Controlled mechanical motion reduces sudden manual load variations. |

| 3 | Safety | + | Roller drive reduces manual pulling and improves operational safety. |
| 3 | Ease of use | + | Automatic feeding and powered movement reduce user intervention. |
| 3 | Productivity (output rate) | + | Rotary needle and motorized cutter enable faster continuous operation. |
| 3 | Cost | - | Additional mechanisms like battery, rollers and cutter increase cost. |
| 3 | Weight | - | Extra subsystems increase overall structural mass. |
| 3 | Use of standard parts | + | Bearings, rollers and motors are standard industrial components. |
| 3 | Power consumption | - | Battery charging and motor usage increase energy demand. |
| 3 | Durability | + | Smooth rotary mechanisms reduce impact loads and wear. |

| 4 | Safety | - | Heated cutter and conveyor introduce higher risk due to moving and hot parts. |
| 4 | Ease of use | + | Fully automatic feeding and movement simplify operation. |
| 4 | Productivity (output rate) | + | Continuous vibratory feeding and conveyor improve output rate. |
| 4 | Cost | - | Multiple automation components increase manufacturing cost. |
| 4 | Weight | - | Belt conveyor and indexing system add to machine weight. |
| 4 | Use of standard parts | + | SMPS, belts and motors are widely available standard parts. |
| 4 | Power consumption | - | Continuous automated operation requires higher electrical power. |
| 4 | Durability | + | Steady automated working reduces misuse and improves consistency. |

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