Circuit Connections

Circuit Diagram

The hardware connection diagram of the Autonomous Fire Fighting Robot.

Component Connections

Component| Module Pin| Arduino UNO Pin
Left Flame Sensor| AO| A0
Center Flame Sensor| AO| A1
Right Flame Sensor| AO| A2
Servo Motor| Signal| D3
L298N Motor Driver| IN1| D5
L298N Motor Driver| IN2| D6
L298N Motor Driver| IN3| D9
L298N Motor Driver| IN4| D10
Relay Module| IN| D7

Power and Pump Connections

- Flame sensors: VCC to 5V, GND to GND.
- Servo: VCC to 5V, GND to GND.
- Relay: VCC to 5V, GND to GND.
- Battery positive: L298N 12V and Relay COM.
- Relay NO: Water pump positive.
- Water pump negative: Battery negative.
- Maintain common ground between the modules.
