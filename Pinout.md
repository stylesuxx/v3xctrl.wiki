Connect your peripherals according to the following pinout:

| GPIO | Pin | Protocol | Function |
|------|-----|----------|----------|
| - | 2, 4 | - | 5V |
| - | 6, 9, 14, 20, 25, 30, 34, 39 | - | GND |
| 2 | 3 | I2C | SDA (INA) |
| 3 | 5 | I2C | SCL (INA) |
| 14| 8 | UART0 | TX |
| 15| 10| UART0 | RX |
| 13| 33| PWM | Servo |
| 18| 12| PWM | Speed-controller |

> Some pins might be configurable, but wiring up like this will be the easiest, most consistent and reliable way.

The only really mandatory connections are PWM for Servo and Speed-controller. The INA is highly recommended for Voltage monitoring.

UART0 is the only available hardware UART and can be used for one of the following:
* Serial console - great for debugging
* GPS

## Power supply

Best option to power the RPI and Modem directly through the 5V rail with a clean BEC (or DC/DC converter) capable of pushing at least 2A. Technically you could also power the setup via ESC if you can run your ESC at 5V.

> Technically the RPi should be fine to 6V input on the 5V rail, but this is out of spec and not recommended. Keep in mind that the RPi Zero 2 W has no over voltage or over current protection so a reliable BEC is really a must.

## INAxxx - current/voltage sensor

Voltage is measured via bus pin, not the main pins over the shunt - those are only used for current sensing (which is not yet implemented).

Tested options:
* INA226
* INA231
* INA219
