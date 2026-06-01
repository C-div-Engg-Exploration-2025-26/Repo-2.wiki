# Task 1 - Assign Weights to the Objectives

| Objectives | Weights |
|------------|---------|
| Balance Accuracy | 9 |
| Ease of Control | 7 |
| Portability | 7 |
| Use of Standard Components | 6 |
| Cost | 6 |

# Task 2 - Write Pugh Chart for the 4 Alternative Designs

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|-------------------|---------|----------|----------|----------|----------|
| Balance Accuracy | 9 | Datum | (++) | (+) | (++) |
| Ease of Control | 7 | Datum | (+) | -- | 0 |
| Portability | 7 | Datum | - | (+) | 0 |
| Use of Standard Components | 6 | Datum | 0 (-) | - | - |
| Cost | 6 | Datum | (++) | -- | - |
| Score (+) | | 0 | 37 | 16 | 18 |
| Score (-) | | 0 | 7 | 32 | 12 |
| Total | | 0 | 30 | -16 | 6 | 

# Task 3 - Justification for the Scores Given

## Design 1

| Objective | Score Allocated | Justification for the Score |
|-----------|----------------|-----------------------------|
| Balance Accuracy | Datum | Basic inverted pendulum provides stable balancing. |
| Ease of Control | Datum | Simple control makes the system easy to control and tune. |
| Portability | Datum | Compact design with only two wheels makes the robot portable. |
| Use of Standard Components | Datum | Uses common components like MPU6050, DC motors and Arduino. |
| Cost | Datum | Low cost because all components are easily available and inexpensive. |

## Design 2

| Objective | Score Allocated | Justification for the Score |
|-----------|----------------|-----------------------------|
| Balance Accuracy | (++) | Higher precision in attitude estimation and stabilization. |
| Ease of Control | (+) | Simpler control algorithm and reduced computation. |
| Portability | - | Less compact than simple two-wheel design. |
| Use of Standard Components | 0 | Neither clearly better nor worse than datum. |
| Cost | (++) | Better lower cost than basic design. |

## Design 3

| Objective | Score Allocated | Justification for the Score |
|-----------|----------------|-----------------------------|
| Balance Accuracy | (+) | Bipedal systems can achieve good balance using inverted pendulum per leg, but are inherently less stable than wheeled bots. |
| Ease of Control | -- | Control is significantly complex. Much harder than wheel-based systems. |
| Portability | (+) | Typically compact and lightweight compared to bulky wheel systems; slight advantage. |
| Use of Standard Components | (+) | Requires custom linkages, joints, actuators, and control systems - less use of standard parts. |
| Cost | -- | Expensive due to multiple motors, sensors, and complex control hardware/software. |

## Design 4

| Objective | Score Allocated | Justification for the Score |
|-----------|----------------|-----------------------------|
| Balance Accuracy | (++) | Ball balances accurately. |
| Ease of Control | 0 | Neither clearly better nor worse than datum. |
| Portability | 0 | Neither clearly better nor worse than datum. |
| Use of Standard Components | - | Components are less easily available as compared to datum. |
| Cost | - | Little higher overall cost than others. |