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

| Design No. | Objective | Score Allocated | Justification for the Score |
| :--- | :--- | :---: | :--- |
| **1** | Safety | datum | This design is used as the reference for comparison, so its safety level is considered the baseline. |
|       | Ease to use | datum | This design is treated as the base model, so ease of use is taken as the reference. |
|       | Portability | datum | Portability is used as a baseline to compare other designs. |
|       | Use of standard parts | datum | Standard parts usage is considered the reference level. |
|       | Cost | datum | Cost is used as a base value to compare other designs. |
| **2** | Safety | - | The foot-operated crushing mechanism can cause accidental operation or foot injury, so safety is slightly lower than the datum design. |
|       | Ease to use | + | Using a foot pedal allows hands-free operation, making the machine easier to operate. |
|       | Portability | + | The design structure is simple and compact, so it can be moved easily. |
|       | Use of standard parts | - | This design requires special guide tracks and custom components, so it uses fewer standard parts. |
|       | Cost | + | The mechanism is simple and requires fewer materials, which helps reduce the manufacturing cost. |
| **3** | Safety | + | The gravity-based crushing system reduces direct manual force, making the operation safer. |
|       | Ease to use | - | The crushing plate must be reloaded manually after each operation, making it less convenient to use. |
|       | Portability | - | The structure is large and heavy, so it is less portable. |
|       | Use of standard parts | + | The design mainly uses simple guide bars and mechanical components, which are standard parts. |
|       | Cost | - | The heavy structure and additional components increase the overall cost. |
| **4** | Safety | + | The lever mechanism provides controlled crushing force, which improves operator safety. |
|       | Ease to use | - | The user must apply manual force using the lever, which makes it slightly harder to operate compared to some other designs. |
|       | Portability | - | The vertical frame structure makes the machine bulky and less portable. |
|       | Use of standard parts | + | The mechanism uses common parts such as levers, hinges, and guide tracks, which are standard components. |
|       | Cost | + | The design is mechanically simple, so the manufacturing cost remains low. |
---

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