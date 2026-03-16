# PUGH Chart

## 5.0 Design Evaluation Table

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Safety** | 8 | datum | - | + | + |
| **Ease to use** | 7 | datum | | - | - |
| **Portability** | 6 | datum | + | - | - |
| **Use of standard parts** | 4 | datum | - | + | + |
| **Cost** | 8 | datum | + | - | + |
| --- | --- | --- | --- | --- | --- |
| **Score(+)** | | | 43 | 16 | 40 |
| **Score (-)** | | | 16 | 43 | 19 |
| **Total** | **33** | **0** | **27** | **-27** | **21** |

---

## 5.1 Justifications for Scores Given

| Design No. | Objective | Score Allocated | Justification for the Score |
| :--- | :--- | :---: | :--- |
| **1** | Safety | datum | This design is used as the reference for comparison, so its safety level is considered the baseline. |
| **1** | Ease to use | datum | This design is treated as the base model, so ease of use is taken as the reference. |
| **1** | Portability | datum | Portability is used as a baseline to compare other designs. |
| **1** | Use of standard parts | datum | Standard parts usage is considered the reference level. |
| **1** | Cost | datum | Cost is used as a base value to compare other designs. |
| **2** | Safety | - | The foot-operated crushing mechanism can cause accidental operation or foot injury, so safety is slightly lower than the datum design. |
| **2** | Ease to use | + | Using a foot pedal allows hands-free operation, making the machine easier to operate. |
| **2** | Portability | + | The design structure is simple and compact, so it can be moved easily. |
| **2** | Use of standard parts | - | This design requires special guide tracks and custom components, so it uses fewer standard parts. |
| **2** | Cost | + | The mechanism is simple and requires fewer materials, which helps reduce the manufacturing cost. |
| **3** | Safety | + | The gravity-based crushing system reduces direct manual force, making the operation safer. |
| **3** | Ease to use | - | The crushing plate must be reloaded manually after each operation, making it less convenient to use. |
| **3** | Portability | - | The structure is large and heavy, so it is less portable. |
| **3** | Use of standard parts | + | The design mainly uses simple guide bars and mechanical components, which are standard parts. |
| **3** | Cost | - | The heavy structure and additional components increase the overall cost. |
| **4** | Safety | + | The lever mechanism provides controlled crushing force, which improves operator safety. |
| **4** | Ease to use | - | The user must apply manual force using the lever, which makes it slightly harder to operate compared to some other designs. |
| **4** | Portability | - | The vertical frame structure makes the machine bulky and less portable. |
| **4** | Use of standard parts | + | The mechanism uses common parts such as levers, hinges, and guide tracks, which are standard components. |
| **4** | Cost | + | The design is mechanically simple, so the manufacturing cost remains low. |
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