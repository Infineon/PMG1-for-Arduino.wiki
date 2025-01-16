# Overview

Welcome to the PMG1 world for Arduino.

In this page, we will introduce the information of PMG1 hardware kits; currently this software package supports 2 kits: <br/> 
<br/>
(1) PMGDuino 
The kit is built base on Infineon CYPM1321 USB PD microcontroller which supports:
* 2 Dual Power Role USB PD port with built-in NFET gate drivers and dead-battery feature
* USB 2.0 Full-Speed interface
* 128k-Byte Flash memory embedded
* 32k-Byte RAM memory embedded
* Supports USB PD Revision 3.1
* Support up to 28V VBUS extended power range (EPR)
* Configurable VBUS over-voltage protection (OVP), over-current protection (OCP), short-circuit protection (SCP) and reverse-current protection (RCP)
* VCONN FET with over-current protection (OCP)
* Built-in 12-bit SAR ADC
* Built-in lower power comparators

(2) CY7113
The kit is built base on Infineon CYPM1311 USB PD microcontroller which supports:
* 1 Dual Power Role USB PD port with built-in NFET gate drivers and dead-battery feature
* USB 2.0 Full-Speed interface
* 128k-Byte Flash memory embedded
* 32k-Byte RAM memory embedded
* Supports USB PD Revision 3.1
* Support up to 28V VBUS extended power range (EPR)
* Configurable VBUS over-voltage protection (OVP), over-current protection (OCP), short-circuit protection (SCP) and reverse-current protection (RCP)
* VCONN FET with over-current protection (OCP)
* Built-in 12-bit SAR ADC
* Built-in lower power comparators

# Hardware Information

## PMGDuino
This is the kit built based on CYPM1321 which supports up to 2 ports USB PD port and has the compatible pin assignment and footprint to [Arduino MKR ZERO](https://store-usa.arduino.cc/products/arduino-mkr-zero-i2s-bus-sd-for-sound-music-digital-audio-data?selectedStore=us) (based on SAMD MCU) except there is no hardware DAC embedded.

### Board Overview

The picture beneath shows the board outlook of PMGDuion kit and each of the board components are described followed.
![](https://github.com/Infineon/PMG1-for-Arduino/blob/main/img/PMGDuino_Layout_Outlook.png)

1. The Type-C PD connector of the port 0, which supports up to 28V (EPR) sinking mode (J6 power source input and outputting to J5) or sourcing mode (J7 power source input and outputting to J6); also this port supports USB full-speed data communication capability. <br/>
2. The Type-C PD connector of the port 0, which supports up to 28V (EPR) sinking mode (J9 power source input and outputting to J8) or sourcing mode (J10 power source input and outputting to J9). <br/>
3. The FET gates of power switch for souring/sinking control of port 0. <br/>
4. The FET gates of power switch for souring/sinking control of port 1. <br/>
5. The terminator of the sinking power outputting of port 0. <br/>
6. The terminator of the sinking power outputting of port 1. <br/>
7. The connector of the external power input of souring power inputting of port 0. <br/>
8. The connector of the external power input of souring power inputting of port 1. <br/>
9. The system/board power circuit; which is consisted of a 28V-to-5V buck regulator (U4), a external terminator of system/board power input (J11) and a system/board power source selection dump header (J12). The user can select any of the power source being as the system/board power including the power source from the external system/board source from J11, the power source either from VBUS of port 0 or port1, the external power source form pin 2 of J4, or the external power source from J7 or J10.
10. The USB PD microcontroller and the Arduino MKR ZERO pin compatible headers. <br/>
11. The header of SWD pins. <br/>
12. The switch button of reset input of USB PD microcontroller. <br/>
13. The switch button of switching the executing Application firmware or Bootloader firmware. <br/>
14. LEDs, one is used for USB PD connecting status indication (LED1), another 2 LEDs are used for the generic usage of the application (LED2 and LED3 for LED_BUILTIN and LED1 respectively). <br/>
15. The I2C pins which shares the pins on the Arduino headers. <br/>

### Pin Assignment

#### Arduino Header Pin Assignment

|J3        |         |                                              | J4       |         |                            |
|:--------:|---------|----------------------------------------------|:--------:|---------|----------------------------|
|Pin Number|Pin      |Function                                      |Pin Number|Pin      |Function                    |
|1         |AREF     |External ADC reference input                  |1         |+5V      |+5V power output            |  
|2         |A0/D15   |ADC pin 0 / Digital pin 15 / PWM              |2         |VIN      |VIN power source input      |
|3         |A1/D16   |ADC pin 1 / Digital pin 16                    |3         |+3V3     |+3.3V power output          |
|4         |A2/D17   |ADC pin 2 / Digital pin 17                    |4         |GND      |Grounding pin               |
|5         |A3/D18   |ADC pin 3 / Digital pin 18                    |5         |XRES     |Microcontroller reset input |
|6         |A4/D19   |ADC pin 4 / Digital pin 19                    |6         |D14      |Digital pin 14 / UART TX    |
|7         |A5/D20   |ADC pin 5 / Digital pin 20                    |7         |D13      |Digital pin 13 / UART RX    |
|8         |A6/D21   |ADC pin 6 / Digital pin 21                    |8         |D12      |Digital pin 12 / I2C SCL    |
|9         |D0       |Digital pin 0 / PWM                           |9         |D11      |Digital pin 11 / I2C SDA    |
|10        |D1       |Digital pin 1 / PWM                           |10        |D10      |Digital pin 10 / SPI CIPO   |
|11        |D2       |Digital pin 2 / PWM                           |11        |D9       |Digital pin 9 / SPI SCK     |
|12        |D3       |Digital pin 3 / PWM                           |12        |D8       |Digital pin 8 / SPI COPI    |
|13        |D4       |Digital pin 4 / PWM                           |13        |D7       |Digital pin 7               |
|14        |D5       |Digital pin 5 / PWM                           |14        |D6       |Digital pin 6               |

#### System/Board Power Source Select Header Pin Assignment

|J12 Pin  |System/Board Power Source Selection            |
|:-------:|-----------------------------------------------|
|Pin 1-2  |System/board power souring from J11            |
|Pin 3-4  |System/board power souring from VIN            |
|Pin 5-6  |System/board power souring from VBUS of port 0 |
|Pin 7-8  |System/board power souring from VBUS of port 1 |
|Pin 9-10 |System/board power souring from pin 1/3 of J7  |
|Pin 11-12|System/board power souring from pin 1/3 of J10 |

#### Pin Assignment of Header J7 and J10

|Pin   |Pin Assignment                                                                              |
|:----:|--------------------------------------------------------------------------------------------|
|Pin 1 |Dead-Battery power, the input power source to the external Power Management IC (PMIC)       |
|Pin 2 |Buck-Boost regulated power output of the external PMIC                                      |
|Pin 3 |Dead-Battery power, the input power source to the external Power Management IC (PMIC)       |
|Pin 4 |Buck-Boost regulated power output of the external PMIC                                      |
|Pin 5 |I2C SCL pin for the configuration of the external PMIC                                      |
|Pin 6 |Buck-Boost regulated power output of the external PMIC                                      |
|Pin 7 |I2C SDA pin for the configuration of the external PMIC                                      | 
|Pin 8 |Buck-Boost regulated power output of the external PMIC                                      |
|Pin 9 |Interrupt pin of the external PMIC for the identification of the power failure, e.g. OCP    |
|Pin 10|Buck-Boost regulated power output of the external PMIC                                      |
|Pin 11|Grounding pin                                                                               |
|Pin 12|Identification pin; high level if no external PMIC board is available, otherwise, low level | 
|Pin 13|Grounding pin                                                                               |
|Pin 14|Grounding pin                                                                               |
|Pin 15|Grounding pin                                                                               |
|Pin 16|Grounding pin                                                                               |
|Pin 17|Grounding pin                                                                               |
|Pin 18|Grounding pin                                                                               |

#### Pin Assignment of Header J2 (SWD)

|Pin   |Pin Assignment                              |
|:----:|--------------------------------------------|
|Pin 1 |+3.3V power input from the external SWD unit|
|Pin 2 |Grounding pin                               |
|Pin 3 |USB PD microcontroller reset pin (XRES)     |
|Pin 4 |SWD clock pin                               |
|Pin 5 |SWD data pin                                |

#### Pin Assignment of Header J1

|Pin   |Pin Assignment                          |
|:----:|----------------------------------------|
|Pin 1 |+5V power output pin                    |
|Pin 2 |Reserved pin, connected to digital pin 7|
|Pin 3 |I2C SCL pin, connected to digital pin 12|
|Pin 4 |I2C SDA pin, connected to digital pin 11|
|Pin 5 |Grounding pin                           |


### Support Features in Arduino and Limitations

#### ADC Functionality
* The AREF voltage range should be limited to +3.3V (absolute maximum voltage is +3.6V).
* The reference selection of ADC reference can either:
    - AR_DEFAULT/AR_INTERNAL: +2.4V reference voltage, converting range is 0~+2.4V.
    - AR_VDD: +3.3V reference voltage, converting range is 0~+3.3V.

#### PWM Functionality
* The PWM supporting frequency range is 20Hz ~ 6MHz (+/- 2%). 

### Warnings
* Not applying more than 1 power source to the board to avoid the damage.
* No toughing to the area 3, 4 and 9 of the board to avoid any damage.
* Each individual USB PD port can be configured and operated as either power sink mode or power source mode (default is power sink mode) at the time.

## CY7113
This is the kit built based on CYPM1311 which supports 1 ports USB PD port and support power sink mode only, please find this [Infineon CY7113 Product Webpage](https://www.infineon.com/cms/en/product/evaluation-boards/cy7113/) for detail information.

### Board Overview.
Please find this [Infineon CY7113 Product Webpage](https://www.infineon.com/cms/en/product/evaluation-boards/cy7113/) for detail information.<br/>
There are some hardware customizations required to make additional digital/analog pin working to this Duino package:
* Mount 0-ohm resistors to R64, R65, R67, R68, R69, R70 and R72.
* Mount 4.7k-ohm resistor to R49.
* Mount 1uF capacitor to C23. 

### Pin assignment
|J6        |         |                                                  | J7       |         |                                                  |
|:--------:|---------|--------------------------------------------------|:--------:|---------|--------------------------------------------------|
|Pin Number|Pin      |Function                                          |Pin Number|Pin      |Function                                          |
|1         |+3.3V    |+3.3V output                                      |1         |VDDD     |Power pin of VDDDIO (No power sourcing capability)|  
|2         |VDDIO    |Power pin of VDDDIO (No power sourcing capability)|2         |VCONN_SRC|USB PD VCONN power pin; for debugging purpose     |
|3         |GND      |Grounding pin                                     |3         |GND      |Grounding pin                                     |
|4         |CC1      |USB PD CC1 pin; for debugging purpose             |4         |P1.5*    |Digital pin 22                                    |
|5         |CC2      |USB PD CC2 pin; for debugging purpose             |5         |P1.6*    |Digital pin 21                                    |
|6         |P5.5     |LED_BUILTIN pin                                   |6         |P4.1     |Digital pin 20 / I2C SDA pin                      |
|7         |P3.3     |Application/Bootloader switch pin                 |7         |P4.0     |Digital pin 19 / I2C SCL pin                      |
|8         |RESET    |USB PD microcontroller reset pin (XRES)           |8         |P1.4*    |Digital pin 18 / PWM                              |
|9         |P3.5     |Digital pin 0 / UART RX                           |9         |P1.3*    |Digital pin 17 / PWM / SPI COPI                   |
|10        |P3.6     |Digital pin 1 / UART TX                           |10        |P6.3     |Digital pin 16                                    |
|11        |P3.3     |Not Applicable                                    |11        |P6.2     |Digital pin 15 / PWM                              |
|12        |P3.0     |Digital pin 2 / PWM                               |12        |P0.0     |Digital pin 14                                    |
|13        |P2.3*    |Digital pin 3                                     |13        |P6.1     |Digital pin 13                                    |
|14        |P2.4*    |Digital pin 4 / PWM                               |14        |P6.0     |Digital pin 12                                    |
|15        |P2.2     |Digital pin 5 / ADC pin 0                         |15        |GND      |Grounding pin                                     |
|16        |P2.1     |Digital pin 6 / ADC pin 1 / PWN                   |16        |P1.2     |Digital pin 11 / SPI CIPO                         |
|17        |P5.2     |Digital pin 7                                     |17        |P1.1     |Digital pin 10 / SPI CLK                          |
|18        |GND      |Grounding pin                                     |18        |VSYS_IN  |Not Applicable                                    |
|19        |P5.3*    |Digital pin 8                                     |19        |P5.0     |Digital pin 9                                     |
|20        |P5.5     |Not Applicable                                    |20        |P5.1     |Not Applicable; reserved for CapSense CMOD        |

Note:
* P2.1 and P2.2 are the shared pins of CapSense pins of the on-board CSD button 1 and button 2 detection.
* P6.0, P6.1, P6.2, P6.3 and P0.0 are the shared pins of CapSense pins of the on-board CSD SENSOR1~SENSOR5 detection. 
* Pin name with the * symbol identifies that the pin has the external 330-ohm pull-up resistor connected on the board.

### Support Features in Arduino and Limitations
#### ADC Functionality
* There are 2 ADC channel supported in this kit.
* The AREF voltage range should be limited to +3.3V (absolute maximum voltage is +3.6V).
* The reference selection of ADC reference can either:
    - AR_DEFAULT/AR_INTERNAL: +2.4V reference voltage, converting range is 0~+2.4V.
    - AR_VDD: +3.3V reference voltage, converting range is 0~+3.3V.

#### PWM Functionality
* The PWM supporting frequency range is 20Hz ~ 6MHz (+/- 2%). 

#### USB PD Power Mode
* This kit only supports USB PD Power sinking mode. <br/>
### Warnings
* Not applying more than 1 power source to the board to avoid the damage.
<br/>
<br/>
<br/>

## Important Notice
The information given in this document shall in no event be regarded as a guarantee of conditions or characteristics (“Beschaffenheitsgarantie”).
With respect to any examples, hints or any typical values stated herein and/or any information regarding the application of the product, Infineon Technologies hereby disclaims any and all warranties and liabilities of any kind, including without limitation warranties of non-infringement of intellectual property rights of any third party.
In addition, any information given in this document is subject to customer’s compliance with its obligations stated in this document and any applicable legal requirements, norms and standards concerning customer’s products and any use of the product of Infineon Technologies in customer’s applications.
The data contained in this document is exclusively intended for technically trained staff. It is the responsibility of customer’s technical departments to evaluate the suitability of the product for the intended application and the completeness of the product information given in this document with respect to such application.
