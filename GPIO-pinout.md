pins used for communication between the RPi side and the CosmosEx :

see https://github.com/atarijookie/ce-atari/blob/master/ce_main_app/gpio.h and
https://fr.pinout.xyz/

* pins for XILINX programming
* * PIN_TDO Pin  3 / BCM 2 (SDA)
* * PIN_TDI Pin  5 / BCM 3 (SCL)
* * PIN_TCK Pin  7 / BCM 4 (GPCLK0)
* * PIN_TMS Pin 11 / BCM 17
* pins for both STM32 programming 
* * PIN_RESET_HANS Pin 13 / BCM 27
* * PIN_RESET_FRANZ Pin 15 / BCM 22
* * PIN_TXD Pin 8 / BCM 14 (TXD)
* * PIN_RXD Pin 10 / BCM 15 (RXD)
* * PIN_TX_SEL1N2 Pin 12 / BCM 18 (PWM0)
* * PIN_BOOT0_FRANZ_HANS Pin 22 / BCM 25
* pins for communication with Franz and Hans
* * PIN_ATN_HANS Pin 16 / BCM 23
* * PIN_ATN_FRANZ Pin 18 / BCM 24
* * PIN_CS_HANS Pin 24 / BCM 8 (CE0)
* * PIN_CS_FRANZ Pin 26 / BCM 7 (CE1)
* * PIN_MOSI Pin 19 / BCM 10 (MOSI)
* * PIN_MISO Pin 21 / BCM 9 (MISO)
* * PIN_SCK  Pin 23 / BCM 11 (SCLK)

