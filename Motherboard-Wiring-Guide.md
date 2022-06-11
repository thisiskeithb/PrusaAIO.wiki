To simplify wiring, I recommend picking up an [SKR Extension Cable Kit](https://www.printedsolid.com/products/skr-extend-cable-kit) which converts Prusa's wiring to JST connectors (not needed for BTT002).

## Table of Contents

- [BigTreeTech](#bigtreetech)
  * [SKR V3.0 (All Versions)](#skr-v30-all-versions)
  * [SKR V2.0 (All Versions)](#skr-v20-all-versions)
  * [SKR V1.4 (All Versions)](#skr-v14-all-versions)
  * [BTT002](#btt002)
  * [SKR Mini E3 V3.0](#skr-mini-e3-v30)
- [Makerbase / MKS](#makerbase--mks)
  * [Robin Nano V3.0](#robin-nano-v30)
  * [SGEN_L V2.0](#sgen_l-v20)
  * [Robin E3/E3D (All Versions)](#robin-e3e3d-all-versions)

## BigTreeTech

### SKR V3.0 (All Versions)

|                       | Pin #                                                                                                                                                                                                                                                 |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hotend Heater         | `PB3` (HE0)                                                                                                                                                                                                                                           |
| Bed Heater            | `PD7` (BED)                                                                                                                                                                                                                                           |
| Hotend Thermistor     | `PA2` (TH0)                                                                                                                                                                                                                                           |
| Bed Thermistor        | `PA1` (TB)                                                                                                                                                                                                                                            |
| Hotend Cooling Fan    | `PB6` (FAN1)                                                                                                                                                                                                                                          |
| Part Cooling Fan      | `PB7` (FAN0)                                                                                                                                                                                                                                          |
| PINDA V2 / SuperPINDA | `PC13` (Probe)                                                                                                                                                                                                                                        |
| PINDA V2 Thermistor   | `PA3` (TH1)                                                                                                                                                                                                                                           |
| PINDA +5V *           | `PC15` (PWRDET)                                                                                                                                                                                                                                       |
| BLTouch               | `PE5` + `PC13` (SERVOS + Probe)                                                                                                                                                                                                                       |
| Filament Runout       | `PC2` (E0DET)                                                                                                                                                                                                                                         |
| NeoPixels / RGB       | `PE6` (RGB)                                                                                                                                                                                                                                           |
| X Motor               | (XM)                                                                                                                                                                                                                                                  |
| Y Motor               | (YM)                                                                                                                                                                                                                                                  |
| Z1 Motor              | (ZAM)                                                                                                                                                                                                                                                 |
| Z2 Motor              | (E1M)                                                                                                                                                                                                                                                 |
| Extruder Motor        | (E0M)                                                                                                                                                                                                                                                 |
| Pins Diagram          | [SKR V3.0](https://github.com/bigtreetech/SKR-3/blob/master/Hardware%20(SKR%203)/BIGTREETECH%20SKR%203-PIN.pdf) / [SKR V3.0 EZ](https://github.com/bigtreetech/SKR-3/blob/master/Hardware%20(SKR%203%20EZ)/BIGTREETECH%20SKR%203%20EZ%20V1.0-PIN.pdf) |

*\* Note: PINDA +5V source can be any available/unused +5V pin*

### SKR V2.0 (All Versions)

|                       | Pin #                                                                                               |
|-----------------------|-----------------------------------------------------------------------------------------------------|
| Hotend Heater         | `PB3` (HE0)                                                                                         |
| Bed Heater            | `PD7` (BED)                                                                                         |
| Hotend Thermistor     | `PA2` (TH0)                                                                                         |
| Bed Thermistor        | `PA1` (TB)                                                                                          |
| Hotend Cooling Fan    | `PB6` (FAN1)                                                                                        |
| Part Cooling Fan      | `PB7` (FAN0)                                                                                        |
| PINDA V2 / SuperPINDA | `PE4` (Probe)                                                                                       |
| PINDA V2 Thermistor   | `PA3` (TH1)                                                                                         |
| PINDA +5V *           | `PC15` (PWRDET)                                                                                     |
| BLTouch               | `PE5` + `PE4` (SERVOS + Probe)                                                                      |
| Filament Runout       | `PC2` (E0DET)                                                                                       |
| NeoPixels / RGB       | `PE6` (RGB)                                                                                         |
| X Motor               | (XM)                                                                                                |
| Y Motor               | (YM)                                                                                                |
| Z1 Motor              | (ZMA)                                                                                               |
| Z2 Motor              | (E1M)                                                                                               |
| Extruder Motor        | (E0M)                                                                                               |
| Pins Diagram          | [SKR V2.0](https://github.com/bigtreetech/SKR-2/blob/master/Hardware/BIGTREETECH%20SKR%202-Pin.pdf) |

*\* Note: PINDA +5V source can be any available/unused +5V pin*

### SKR V1.4 (All Versions)

|                       | Pin #                                                                                                                         |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Hotend Heater         | `P2.7` (HE0)                                                                                                                  |
| Bed Heater            | `P2.5` (BED)                                                                                                                  |
| Hotend Thermistor     | `P0.24` (TH0)                                                                                                                 |
| Bed Thermistor        | `P0.25` (TB)                                                                                                                  |
| Hotend Cooling Fan    | `P2.4` (HE1)                                                                                                                  |
| Part Cooling Fan      | `P2.3` (FAN0)                                                                                                                 |
| PINDA V2 / SuperPINDA | `P0.10` (Probe)                                                                                                               |
| PINDA V2 Thermistor   | `P0.23` (TH1)                                                                                                                 |
| PINDA +5V *           | `PC1.0` (PWRDET)                                                                                                              |
| BLTouch               | `P2.0` + `P0.10` (SERVOS + Probe)                                                                                             |
| Filament Runout       | `P1.26` (E0DET)                                                                                                               |
| NeoPixels / RGB       | `P1.24` (NeoPixel)                                                                                                            |
| X Motor               | (XM)                                                                                                                          |
| Y Motor               | (YM)                                                                                                                          |
| Z1 Motor              | (ZMA)                                                                                                                         |
| Z2 Motor              | (E1M)                                                                                                                         |
| Extruder Motor        | (E0M)                                                                                                                         |
| Pins Diagram          | [SKR V1.4](https://github.com/bigtreetech/BIGTREETECH-SKR-V1.3/blob/master/BTT%20SKR%20V1.4/Hardware/BTT%20SKR%20V1.4PIN.pdf) |

*\* Note: PINDA +5V source can be any available/unused +5V pin*

### BTT002

|                       | Pin #                                                                                             |
|-----------------------|---------------------------------------------------------------------------------------------------|
| Hotend Heater         | `PE6` (HE)                                                                                        |
| Bed Heater            | `PE5` (BED OUT)                                                                                   |
| Hotend Thermistor     | `PA2` (T0)                                                                                        |
| Bed Thermistor        | `PA1` (T2)                                                                                        |
| Hotend Cooling Fan    | `PB9` (FAN0)                                                                                      |
| Part Cooling Fan      | `PB8` (FAN1)                                                                                      |
| PINDA V2 / SuperPINDA | `PD1` (Z-PROBE)                                                                                   |
| PINDA V2 Thermistor   | `PC3` (Shared with Z-PROBE)                                                                       |
| PINDA +5V *           | (Shared with Z-PROBE)                                                                             |
| BLTouch               | N/A                                                                                               |
| Filament Runout       | `PA15` (Shared with EXP3)                                                                         |
| NeoPixels / RGB       | N/A                                                                                               |
| X Motor               | (XM)                                                                                              |
| Y Motor               | (YM)                                                                                              |
| Z1 Motor              | (ZAM)                                                                                             |
| Z2 Motor              | (ZBM)                                                                                             |
| Extruder Motor        | (EM)                                                                                              |
| Pins Diagram          | [BTT002](https://github.com/bigtreetech/BTT002-V1.0/blob/master/Hardware/BTT002%20V1.0%20PIN.pdf) |

*\* Note: PINDA +5V source can be any available/unused +5V pin*

### SKR Mini E3 V3.0

|                       | Pin #                                                                                                                                                                      |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hotend Heater         | `PC8` (E0)                                                                                                                                                                 |
| Bed Heater            | `PC9` (HB)                                                                                                                                                                 |
| Hotend Thermistor     | `PA0` (TH0)                                                                                                                                                                |
| Bed Thermistor        | `PC4` (THB)                                                                                                                                                                |
| Hotend Cooling Fan    | `PC7` (FAN1)                                                                                                                                                               |
| Part Cooling Fan      | `PC6` (FAN0)                                                                                                                                                               |
| PINDA V2 / SuperPINDA | `PC14` (Shared with Z-Probe)                                                                                                                                               |
| PINDA V2 Thermistor   | N/A                                                                                                                                                                        |
| PINDA +5V *           | (+5V pin in SPI1 header)                                                                                                                                                   |
| BLTouch               | `PA1` + `PC14` (Shared with Z-Probe)                                                                                                                                       |
| Filament Runout       | `PC15` (E0-STOP)                                                                                                                                                           |
| NeoPixels / RGB       | `PA8` (Neo-PWR1)                                                                                                                                                           |
| X Motor               | (XM)                                                                                                                                                                       |
| Y Motor               | (YM)                                                                                                                                                                       |
| Z1 Motor              | (ZAM)                                                                                                                                                                      |
| Z2 Motor              | (ZBM)                                                                                                                                                                      |
| Extruder Motor        | (EM)                                                                                                                                                                       |
| Pins Diagram          | [SKR Mini E3 V3.0](https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/blob/master/hardware/BTT%20SKR%20MINI%20E3%20V3.0/Hardware/BTT%20E3%20SKR%20MINI%20V3.0_PIN.pdf) |

*\* Note: PINDA +5V source can be any available/unused +5V pin*

## Makerbase / MKS

### Robin Nano V3.0

|                       | Pin #                                                                                                                                                            |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hotend Heater         | `PE5` (HE0)                                                                                                                                                      |
| Bed Heater            | `PA0` (BED)                                                                                                                                                      |
| Hotend Thermistor     | `PC1` (TH0)                                                                                                                                                      |
| Bed Thermistor        | `PC0` (TB1)                                                                                                                                                      |
| Hotend Cooling Fan    | `PB1` (FAN2)                                                                                                                                                     |
| Part Cooling Fan      | `PC14` (FAN1)                                                                                                                                                    |
| PINDA V2 / SuperPINDA | `PC8` (Z-)                                                                                                                                                       |
| PINDA V2 Thermistor   | `PA2` (TH1)                                                                                                                                                      |
| PINDA +5V *           | `PC4` (Z+)                                                                                                                                                       |
| BLTouch               | `PA8` + `PC8` (BLTouch + Z-)                                                                                                                                     |
| Filament Runout       | `PA4` (MT\_DET1)                                                                                                                                                 |
| NeoPixels / RGB       | N/A                                                                                                                                                              |
| X Motor               | (X)                                                                                                                                                              |
| Y Motor               | (Y)                                                                                                                                                              |
| Z1 Motor              | (Z1)                                                                                                                                                             |
| Z2 Motor              | (E1)                                                                                                                                                             |
| Extruder Motor        | (E0)                                                                                                                                                             |
| Pins Diagram          | [Robin Nano V3.0](https://github.com/makerbase-mks/MKS-Robin-Nano-V3.X/blob/main/hardware/MKS%20Robin%20Nano%20V3.0_004/MKS%20Robin%20Nano%20V3.0_004%20PIN.pdf) |

*\* Note: PINDA +5V source can be any available/unused +5V pin*

### SGEN_L V2.0

|                       | Pin #                                                                                                                                        |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Hotend Heater         | `P2.7` (HE0)                                                                                                                                 |
| Bed Heater            | `P2.5` (BED)                                                                                                                                 |
| Hotend Thermistor     | `P0.23` (TH1)                                                                                                                                |
| Bed Thermistor        | `P0.24` (TB1)                                                                                                                                |
| Hotend Cooling Fan    | `P1.4` (FAN2)                                                                                                                                |
| Part Cooling Fan      | `P2.4` (FAN1)                                                                                                                                |
| PINDA V2 / SuperPINDA | `P1.25` (Z-)                                                                                                                                 |
| PINDA V2 Thermistor   | `P0.25` (TH2)                                                                                                                                |
| PINDA +5V *           | `P1.24` (Z+)                                                                                                                                 |
| BLTouch               | `P1.24` + `P1.25` (SERVO + Z-)                                                                                                               |
| Filament Runout       | `P1.28` (X+)                                                                                                                                 |
| NeoPixels / RGB       | N/A                                                                                                                                          |
| X Motor               | (X)                                                                                                                                          |
| Y Motor               | (Y)                                                                                                                                          |
| Z1 Motor              | (Z1)                                                                                                                                         |
| Z2 Motor              | (E1)                                                                                                                                         |
| Extruder Motor        | (E0)                                                                                                                                         |
| Pins Diagram          | [SGEN_L V2.0](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Hardware/MKS%20SGEN_L%20V2.0_003/MKS%20SGEN_L%20V2.0_003%20PIN.pdf) |

*\* Note: PINDA +5V source can be any available/unused +5V pin*

### Robin E3/E3D (All Versions)

|                       | Pin #                                                                                                                                                                                                                                                                                                          |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hotend Heater         | `PC9` (HE0)                                                                                                                                                                                                                                                                                                    |
| Bed Heater            | `PC8` (H-BED)                                                                                                                                                                                                                                                                                                  |
| Hotend Thermistor     | `PA0` (ETEMP)                                                                                                                                                                                                                                                                                                  |
| Bed Thermistor        | `PA1` (B-MOT)                                                                                                                                                                                                                                                                                                  |
| Hotend Cooling Fan    | N/A (Wire to 24V)                                                                                                                                                                                                                                                                                              |
| Part Cooling Fan      | `PA8` (FAN0)                                                                                                                                                                                                                                                                                                   |
| PINDA V2 / SuperPINDA | `PB1` (Probe)                                                                                                                                                                                                                                                                                                  |
| PINDA V2 Thermistor   | N/A                                                                                                                                                                                                                                                                                                            |
| PINDA +5V *           | (+5V pin in AUX1 header)                                                                                                                                                                                                                                                                                       |
| BLTouch               | `PA3` + `PB1` (SERVO + Probe)                                                                                                                                                                                                                                                                                  |
| Filament Runout       | `PB10` (MT-DET)                                                                                                                                                                                                                                                                                                |
| NeoPixels / RGB       | `PA2` (NeoPixel)                                                                                                                                                                                                                                                                                               |
| X Motor               | (X)                                                                                                                                                                                                                                                                                                            |
| Y Motor               | (Y)                                                                                                                                                                                                                                                                                                            |
| Z1 Motor              | (Z1)                                                                                                                                                                                                                                                                                                           |
| Z2 Motor              | (Z2)                                                                                                                                                                                                                                                                                                           |
| Extruder Motor        | (E)                                                                                                                                                                                                                                                                                                            |
| Pins Diagram          | [Robin E3](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/MKS%20Robin%20E3%20V1.1_004/MKS%20Robin%20E3%20V1.1_004%20PIN.pdf) / [Robin E3D](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/MKS%20Robin%20E3D%20V1.1_003/MKS%20Robin%20E3D%20V1.1_003%20PIN.pdf) |


*\* Note: PINDA +5V source can be any available/unused +5V pin*