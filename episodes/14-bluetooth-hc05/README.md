# Episode 14: Bluetooth Control from Your Phone (HC-05)

**Interface:** UART (SoftwareSerial)

## Parts

- Arduino Uno
- HC-05 Bluetooth module
- 1k and 2k resistors
- LED + 220 ohm
- Phone with a Bluetooth serial app

## Wiring

- HC-05 VCC -> 5V, GND -> GND
- HC-05 TXD -> D10 (Uno RX)
- Uno D11 (TX) -> 1k -> HC-05 RXD, with 2k from HC-05 RXD to GND (divides 5V to about 3.3V)
- LED: D9 via 220 ohm

## Code

Open [`14-bluetooth-hc05.ino`](14-bluetooth-hc05.ino) in the Arduino IDE, choose **Tools > Board > Arduino Uno**, select the port, and click **Upload**.
