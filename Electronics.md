# Electronic Design for System
This project uses a Raspberry Pi as a central computer with added electronics designed to process the generated voltage input and output the PWM signal.

## Block Diagram
The input generated voltage from the DC Motor is really small (in the mV range). Therefore, an op-amp *(Operational Amplifier)* is added to amplify the signal. The Raspberry Pi does not read analog input signals, thus a 12-bit ADC *(Analogue-to-Digital Converter)* with 4 channels (ADS1015) is used to read the input voltage signal using the I2C communication bus. Depending on the input voltage readings obtained from the generator, a Pulse-Width-Modulation (PWM) control signal is sent to the servo motor which controls the blade pitch. This is done to keep the generator within proper operating limits.
![Electronics Block Diagram](https://github.com/GuitarCraftMiner/RealTime5-Team-2/blob/master/images/Electronics_BD.png)

## Schematic Diagram
![Electronics Schematic Diagram](https://github.com/GuitarCraftMiner/RealTime5-Team-2/blob/master/images/schematic%20diagram.png)
From this schematic could be generate the PCB board shown in the following figure.
![PCB Design](https://github.com/GuitarCraftMiner/RealTime5-Team-2/blob/master/images/PCB%20design.png)

## ADC circuit
The specifications of ADS1015 which has been chosen to convert signal will be provided in the table 1. 

Table 1: Specifications of ADS1015 and the recommendded operating conditions
|Feature|Pins|Min/Reccommendded|Max/Reccommendded|Unit|
|:---|:---|:---:|:---:|:---:|
|Power-supply voltage|VDD to GND|-3 / 2|7 / 5.5|V|
|Analog input voltage|AIN0, AIN1, AIN2, AIN3|GND-0.3 / ±0.256|VDD+0.3 / ±6.144|V|
|Digital input voltage|SDA, SCL, ADDR, ALERT/RDY|GND-0.3 / GND|5.5 / 5.5|V|
|Input current, continuous|Any pin ecept power supply pins|-10|10|mA|

*(Adapted from TEXAS INSTRUMENTS)*

At first ADS1015 was expected to receive analog voltage alone from the wind turbine model which is quite small, however, the result after it has been tested is not as the expectation. Therefore, it requires an amplifier which could increase the signal, LM324 which is provided by the university has been chosen for this circuit. 

Datasheets:
- [ADS1015](https://github.com/GuitarCraftMiner/RealTime5-Team-2/blob/master/Documents/ads1015.pdf)
- [LM324](https://github.com/GuitarCraftMiner/RealTime5-Team-2/blob/master/Documents/lm324-n.pdf)



