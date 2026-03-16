# PUGH Chart

## 5.0 Design Evaluation Table

| Design Objectives       | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 | Design 6 |
|--------------------------|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|
| **Safety**               | 9 | Datum | + | - | - | + |  ++  |
| **Ease of use**          | 7 | Datum | + | - | - | -- |  ++ |
| **Portability**          | 5 | Datum | - | 0 | + | +  |   0  |
| **Use of standard parts**| 6 | Datum | 0 | + | + | -- | + |
| **Cost**                 | 6 | Datum | + | - | - | - |  - |
| **Score (+)**            |   |   0 | 22 | 6 | +11 | +20 | +38 |
| **Score (-)**            |   |   0 | -5 | -22 | -22 | -32 | -6 |
| **Total**                |   |   0 | 17 | -16 | -11 | -12 | 32 |

---

## 5.1 Justifications for Scores Given

| **Design No.** | **Objective** | **Score Allocated** | **Justification for the Score** |
|----------------|---------------|---------------------|----------------------------------|
| **1(Datum)** | Safety | 0 | Datum |
|  | Ease of Use | 0 | Datum |
|  | Portability | 0 | Datum |
|  | Use of Standard Parts | 0 | Datum |
|  | Cost | 0 | Datum |
| **2** | Safety | +9 | Proximity sensors detect objects precisely and can stop the system instantly if an obstruction occurs. |
|  | Ease of Use | +7 | Conveyor + LCD display give better visibility and easier user feedback. |
|  | Portability | -5 | Gear and belt systems are compact and lighter, improving portability. |
|  | Use of Standard Parts | 0 | Uses DC motor, limit switch, and LCD — also standard but not more advantageous. |
|  | Cost | +6 | Cheaper setup due to DC motor and gear mechanism. |
| **3** | Safety | -9 | Infrared sensors are more affected by light/dust interference, reducing reliability and safety. |
|  | Ease of Use | -7 | Manual loading and remote operation make the system less convenient. |
|  | Portability |  0 | Manual load is simple but actuator adds weight — roughly same overall. |
|  | Use of Standard Parts | +6 | Linear actuator and remote components are costlier and less standard. |
|  | Cost | -6 | Infrared + actuator + remote make this the costliest option. |
| **4** | Safety | -9 | Locked switch and sensors improve safety, but exposed rollers may need shielding. |
|  | Ease of Use | --7 | Sensor automation and speaker feedback help usability; mechanical parts may need clear instructions. |
|  | Portability | +5 | Integrated components make it bulky; not easily portable without modular design. |
|  | Use of Standard Parts | +6 | Uses common components like servo motors and sensors — good for sourcing and maintenance. |
|  | Cost | -6 | Standard electronics help control cost, but multiple motors and custom parts may raise expenses. |
| **5** | Safety | +9 | The DC motor and crushing mechanism appear exposed, posing a risk of injury. |
|  | Ease of Use | --7 | No clear user interface or feedback system beyond a basic LED indicator. |
|  | Portability | +5 | The design seems compact and self-contained, with a conveyor and tray integrated into a single frame. |
|  | Use of Standard Parts | --6 | Lack of modularity could make repairs or replacements more difficult. |
|  | Cost | -6 | Custom fabrication of the crusher and frame adds to manufacturing expense. |
| **6** | Safety | ++ | Provides controlled, predictable linear motion that is easy to guard and prevents accidental contact. |
|  | Ease of Use | ++|Simple single-motor operation makes the crusher automatic and user-friendly.  |
|  | Portability | 0 | Compact, lightweight mechanism allows easy transport and installation |
|  | Use of Standard Parts | + | Uses common motors, bearings, rods, and fasteners that are easily available and replaceable. |
|  | Cost | - | Although the design is low-cost initially, if the mechanism needs to handle heavier-duty crushing (for large metal cans, for example), you may need to upgrade components (stronger materials, higher-torque motors, etc.), which increases the cost over time. |

---

## 5.2 Selected Design

## 5.3 Product Architecture

## 5.4 Function Clustering

![Function Clustering Diagram](https://github.com/user-attachments/assets/51ce7642-17a0-4794-ab38-a90a878f8a6f)

---

## 5.5 Subsystem List

| **SL. No.** | **Subsystem** |
|:------------:|---------------|
| 1 | Can handling unit |
| 2 | Crushing unit |
| 3 | Cans disposing unit |
| 4 | Process terminating unit |

---

## 5.6 Interaction Between Subsystems

### 5.6.1 Interaction Tables

<table border="1" cellspacing="0" cellpadding="8">
  <tr><th>Subsystem 1</th><th>Subsystem 2</th><th>Subsystem 3</th><th>Subsystem 4</th></tr>
  <tr><td>Spatial</td><td></td><td></td><td></td></tr>
  <tr><td>Data</td><td></td><td>✔</td><td></td></tr>
  <tr><td>Material</td><td>✔</td><td></td><td>✔</td></tr>
</table>

<table border="1" cellspacing="0" cellpadding="8">
  <tr><th>Subsystem 2</th><th>Subsystem 1</th><th>Subsystem 3</th><th>Subsystem 4</th></tr>
  <tr><td>Spatial</td><td></td><td></td><td></td></tr>
  <tr><td>Data</td><td>✔</td><td>✔</td><td>✔</td></tr>
  <tr><td>Material</td><td></td><td></td><td></td></tr>
</table>

<table border="1" cellspacing="0" cellpadding="8">
  <tr><th>Subsystem 3</th><th>Subsystem 1</th><th>Subsystem 2</th><th>Subsystem 4</th></tr>
  <tr><td>Spatial</td><td></td><td></td><td></td></tr>
  <tr><td>Data</td><td></td><td></td><td></td></tr>
  <tr><td>Material</td><td>✔</td><td>✔</td><td>✔</td></tr>
</table>

<table border="1" cellspacing="0" cellpadding="8">
  <tr><th>Subsystem 4</th><th>Subsystem 1</th><th>Subsystem 2</th><th>Subsystem 3</th></tr>
  <tr><td>Spatial</td><td></td><td></td><td></td></tr>
  <tr><td>Data</td><td></td><td></td><td></td></tr>
  <tr><td>Material</td><td>✔</td><td>✔</td><td>✔</td></tr>
</table>.