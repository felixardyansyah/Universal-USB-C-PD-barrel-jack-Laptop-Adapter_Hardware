<p 
  align="center">
  <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/IMG_3640.JPG?raw=true" alt="CH32X035F8U6 PIN CONNECTION" width="600">
</p>


# Universal USB-C PD Barrel-Jack Laptop Adapter Board (Dell 1-Wire & HP Smart-Pin)

I want to make adapter board for many laptop that is still used barrel jack many in my area for example older Asus, Acer, Dell, Lenovo, ETC. yes you can use exisiting trigger board but there is some limitation you cannot tell what power the cahrger have and there is a risk for brownout becouse of transition from 5V to 20V soo it doesnt want to charge you have to manualy unplug and plug it or well wait for the charger to negoatited first and importantly cheap and small with size below 50x30 mm.
33mm x 15.2mm


## 1. Overall Design Pick and Reason
of course with the background in mind i decided to use this part to make board compact and cheap.

- **MCU:** `CH32X035F8U6` cheapest MCU that i can find with built-in hardware USB-PD PHY and supported in platformIO that also help with other people that already using this chip for their own usb PD Analyzer
- **Power switch for 20V:** `TW30P25CC` to disable power while is still in 5V and also very cheap for what it is with small form factor of DFN-8(3x3) with good characteristic.
- **Power switch for HP Smart Center:** `UMC3N` mainly for size and built in prebiased PNP and NPN transitor into one chip, use for switching power information for the HP smart pin sadly its relatively expensive for what it is.
- **Power Regulator:** `MG7533T3` mainly pick becouse prices relatively cheap becouse it can hadnle very wide voltage input that USB PD outputing, yes it doesnt have much current but the current application doesnt use that much power but its very small.
- **USB C Connector:** `UC17-0B06F65011` becouse of the cost reason i pick this usb C connector, it have big current current capabilities of 5A but it only have 6 pin that doesnt countain USB data line only CC line.
- **LED Indicator:** `CT-1615UOWGC-P6-1` with 3 led color inside in compact size and the prices affordable

## 3. Hardware Design

### 3.1. MCU (The brain) 

<p 
  align="center">
  <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/Screenshot_20261228_033515.png?raw=true" alt="CH32X035F8U6 PIN CONNECTION" width="600">
</p>

For the MCU, main task just mosly controlling the initialy for USB PD negotiation with the charger or powerbank and then handle basic task, with that in mind many of unnecesary componen not in used for example oscillator that in turn make the board slightly smaller as you clearly see for debugging and flashing we need to use WCH-LinkE via 1.25 mm header as you can clearly see below.

<p 
  align="center">
  <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/Screenshot_20261228_033746.png?raw=true" alt="CH32X035F8U6 PIN CONNECTION" width="600">
</p>

<p 
  align="center">
  <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/Screenshot_20261228_033634.png?raw=true" alt="LED Indication" width="600">
</p>

sadly that method is kinda annoying if there is some changes or issue in the future but it increase complexity and back when i designed this i only care about the to lower the cost, but in hindsight is kinda bad idea. For the feedback to the user it show with 3 Color with 620 ohm for current limiter. below is what Each MCU pin is use for for this project

| MCU Pin | Net Name | Function |
| :--- | :--- | :--- |
| `VDD` | `3V3` | 3.3V power |
| `GND` | `GND` | Ground |
| `PA0` | `DELL_CPIN` | Dell 1-Wire ID |
| `PA1` | `HP3` | HP Smart Pin (45W) |
| `PA2` | `HP2` | HP Smart Pin (65W) |
| `PA3` | `HP1` | HP Smart Pin (90W) |
| `PA4` | `P_ENABLE` | VBUS MOSFET Driver |
| `PA5` | `LED3` | Status LED (Orange) |
| `PA6` | `LED2` | Status LED (White) |
| `PA7` | `LED1` | Status LED (Green) |
| `PC14` | `CC1` | USB-C CC1 (PD) |
| `PC15` | `CC2` | USB-C CC2 (PD) |


### 3.2. Power and Control

<p 
  align="center">
  <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/Screenshot_20261228_033547.png?raw=true" alt="Power Regulator" width="600">
</p>

for powering the MCU the MG7533T3 is straight forward becouse is a Linear Drop Out or LDO regulator that just dump excess power as heat when regulating the voltage. But as you can clearly in the circuit diagram there is only capacitor to regulated the output voltage to the MCU with the values of 1uF, where i get the information just follow the LDO datasheet ":)". But i add 4.7 uF just in case but after testing i really dont need it soo i just leave it unpopulated.

<p 
   align="center">
   <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/Screenshot_20261228_033615.png?raw=true" alt="Mosfet Driver" width="600">
</p>

to prevent brownout i need to control when the VBUS (USB Voltage) still at 5V doesnt send it to the laptop but when USB PD negation and success and the voltage reach 20V then it release the power to the laptop, in some laptop sending 5v first and then 20V just stop laptop from receving the power thinking is a bad charger. 

Controlling P-Channel MOSFET TW30P25CC i need to voltage divider it first for safety becouse if i switch it on direcly using NPN Prebiased Transistor DTC114EKAT146 the gate voltage will be at -20V ***(THAT IS REACHING MAXIMUM RATING OF THE MOSFET)*** so we need to voltage divide it by half, by doing that we keep it safe while run it at the best performance at -10V. The reason why i use 5.1K resistor is becouse i already using it for the USB CC line to pull it down to the Ground soo reusing the same component help to lower additional componen item (thanks LCSC i can buy electronic component very cheaply in high quantity too).

<p 
   align="center">
   <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/Screenshot_20261228_033620.png?raw=true" alt="Power CONNECTION" width="600">
</p>

Connecting power from the board to the laptop, this board is designed to grab cut cable from dead laptop power brick or a replacement cord for that to work i made my own custom footprint with VBUS and GROUND output to be bigger while making middle pin that is COM pin (COM for comunication in this case) smaller to reduce space usage.


### 3.3. USB C

<p 
   align="center">
   <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/Screenshot_20261228_033534.png?raw=true" alt="USB C Wiring" width="600">
</p>

For USB C connector implementation itself is very simple really 5.1k resistor for each CC line and connected to my MCU respective CC line that is PC15 for CC2 and PC14 to CC1. In this application i decided to put resistor between metal housing USB C connector and ground connector just to prevent some unwanted effect in some scenario, But you can just jumper it directly and will be fine.

***note you can actualy just flip the cc1 cc2 connector in reverse if you have problem with wiring clearance it mostly being used for communcation for power data advertising, handshaking, etc***

### 3.4. Dell One wire and HP Smart Pin

For safety reason i put a jumper for seperating HP Smartpin logic and Dell one wire becouse of how they work with HP it using voltage divider with charger or in this case trigger board is putting upper resistor while laptop provide the lower one in typical voltage divider, while Dell just use pull up resistor to 3.3V inside the Laptop to make One wire protocol based on dallas DS2501.

As you realise by now, wait does that mean if not connected to anything HP Smart pin voltage is floating around 20V, **YES** it is soo to prevent some unexpected magic smoke coming from the MCU. I decided to put jumper to add some safety of less than 0.13mm clearance it is beter than nothing at this rate, unfortunate side of doing this if if you want to use HP or Dell you need to manually put solder bridge

<p 
   align="center">
   <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/Screenshot_20261228_033737.png?raw=true" alt="CPIN schema" width="600">
</p>

<p 
   align="center">
   <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/Screenshot_20261229_050452.png?raw=true" alt="Jumper Pin" width="600">
</p>

Switching power advertisement of the HP Smartpin according to avaible power from the charger is using UMC3N x 3 for 45W, 65W, and 90W. with UMC3N you only need needed resistor value to match the watt you want to advertise as you can clearly see how it connected picture and the watt table:

| Power Rating | Resistor Value |
| :---: | :---: |
| 230W | 100kΩ |
| 150W | 121kΩ |
| 120W | 182kΩ |
| 90W | 294kΩ |
| 65W | 383kΩ |
| 45W | 500kΩ |

- **HP resistor value src:** [ParkyTowers - HP PSU](https://www.parkytowers.me.uk/thin/hp/hp_psu.shtml)

<p 
   align="center">
   <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/Screenshot_20261228_033450.png?raw=true" alt="HP Power Switch 45W" width="600">
</p>


## 4. Enclosure / 3D Case
For the cases there is 2 Version. Smaller one intended for replacement power cable that have rubber grommet or cable relief while the longer one is intended for cut cable, becouse is missing cable relief i need to add it with some sort of simple clamp mechanism.

<p 
   align="center">
   <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/IMG_3637.JPG?raw=true" alt="3D Case For Cable With integrated Cable Relief" width="600">
</p>

3D Case For Cable With integrated Cable Relief

<p 
   align="center">
   <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/IMG_3640.JPG?raw=true" alt="3D Case For Cable With integrated Cable Relief" width="600">
</p>

3D Case For Cut Cable from dead power brick with screw pressure clamp


- Custom 3D-printed shell files are located in the `Case/` folder of the hardware repository.

## 5. Schematic

<p 
   align="center">
   <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/SCH_V2_2026-12-28_page-0001.jpg?raw=true" alt="Schematic Page 1" width="600">
</p>

<p 
   align="center">
   <img src="https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/img/SCH_V2_2026-12-28_page-0002.jpg?raw=true" alt="Schematic Page 2" width="600">
</p>




## 6. Firmware & Hardware
- **Firmware Repo:** [Universal-USB-C-PD-barrel-jack-Laptop-Adapter-firmware](https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter-firmware)
- **Hardware & Case Repo:** [Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware](https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware)

## 7. License
- **Firmware:** [MIT License](https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter-firmware/blob/main/LICENSE)
- **Hardware & Case:** [CERN-OHL-S v2](https://github.com/felixardyansyah/Universal-USB-C-PD-barrel-jack-Laptop-Adapter_Hardware/blob/main/LICENSE)
