# Episode 12: DC Motors with the L298N Driver

**Interface:** PWM + H-bridge

## Parts

- Arduino Uno
- L298N motor driver
- DC motor (3-6 V)
- Battery pack 6-9 V
- 10k potentiometer

## Wiring

- L298N ENA -> D5 (remove the ENA jumper), IN1 -> D7, IN2 -> D8
- Motor -> OUT1 and OUT2
- Battery + -> L298N 12V input, battery - -> L298N GND and Uno GND (shared ground)
- Potentiometer wiper -> A0
- Never power the motor from the Uno's 5V pin

## Code

Open [`12-dc-motor-l298n.ino`](12-dc-motor-l298n.ino) in the Arduino IDE, choose **Tools > Board > Arduino Uno**, select the port, and click **Upload**.
