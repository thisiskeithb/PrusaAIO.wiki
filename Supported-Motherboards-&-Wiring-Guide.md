> [!NOTE]
> To simplify wiring, I recommend picking up an [SKR Extension Cable Kit](https://www.printedsolid.com/products/skr-extend-cable-kit) which converts Prusa's wiring to JST connectors (not needed for BTT002).

> [!IMPORTANT]
> Prusa MK2.5S users must swap to 12V hotend cooling fan (4010) since the stock fan is 5V. Stock parts cooling fan (5015) is 12V, so that should work without an issue.

# Table of Contents

- [BigTreeTech](#bigtreetech)
  * [SKR V3.0 EZ](#skr-v30-ez)
  * [SKR V3.0](#skr-v30)
  * [SKR V2.0 (All Versions)](#skr-v20-all-versions)
  * [SKR V1.4 (All Versions)](#skr-v14-all-versions)
  * [SKR V1.3](#skr-v13)
  * [BTT002 V1.0](#btt002-v10)
  * [SKR Mini E3 V3.0](#skr-mini-e3-v30)
  * [SKR Mini E3 V3.0.1](#skr-mini-e3-v301)
  * [SKR Mini E3 V2.0](#skr-mini-e3-v20)
- [Makerbase / MKS](#makerbase--mks)
  * [Robin Nano V3 (All Versions)](#robin-nano-v3-all-versions)
  * [Eagle V1.0](#eagle-v10)
  * [SGEN_L V2.0](#sgen_l-v20)
  * [Robin E3 (All Versions)](#robin-e3-all-versions)
  * [Robin E3D (All Versions)](#robin-e3d-all-versions)

# BigTreeTech

## SKR V3.0 EZ

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/176595583-60f02bd2-d548-417c-a033-778920847cab.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/176595522-a9f90e92-f702-4c62-a088-a30c0bce3150.png">
  <img alt="SKR V3.0 EZ Pins Diagram" src="https://user-images.githubusercontent.com/13375512/176595522-a9f90e92-f702-4c62-a088-a30c0bce3150.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/bigtreetech/SKR-3/blob/master/Hardware%20(SKR%203%20EZ)/BIGTREETECH%20SKR%203%20EZ%20V1.0-PIN.pdf">SKR V3.0 EZ Pins Diagram</a>
</p>

|                            | Pin Number / Name               |
|----------------------------|---------------------------------|
| Hotend Heater              | `PB3` (HE0)                     |
| Bed Heater                 | `PD7` (BED)                     |
| Hotend Thermistor          | `PA2` (TH0)                     |
| Bed Thermistor             | `PA1` (TB)                      |
| Hotend Cooling Fan         | `PB6` (FAN1)                    |
| Part Cooling Fan           | `PB7` (FAN0)                    |
| Motherboard Fan (Optional) | `PB5` (FAN2)                    |
| PINDA V2 / SuperPINDA      | `PC13` (Probe)                  |
| PINDA V2 Thermistor        | `PA3` (TH1)                     |
| PINDA 5V                   | (5V pin in PWRDET)*             |
| BLTouch                    | `PE5` + `PC13` (SERVOS + Probe) |
| Filament Runout            | `PC2` (E0DET)                   |
| NeoPixels / RGB            | `PE6` (RGB)                     |
| X Motor                    | (XM)                            |
| Y Motor                    | (YM)                            |
| Z1 Motor                   | (ZAM)                           |
| Z2 Motor                   | (E1M)                           |
| Extruder Motor             | (E0M)                           |

> [!NOTE]
> \* PINDA 5V source can be any available/unused 5V pin

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.

## SKR V3.0

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/176595869-afa56844-14de-48d5-9936-3c3e6713f82d.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/176595824-15d29f69-625e-42f0-b190-e824073f361b.png">
  <img alt="SKR V3.0 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/176595824-15d29f69-625e-42f0-b190-e824073f361b.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/bigtreetech/SKR-3/blob/master/Hardware%20(SKR%203)/BIGTREETECH%20SKR%203-PIN.pdf">SKR V3.0 Pins Diagram</a>
</p>

|                            | Pin Number / Name               |
|----------------------------|---------------------------------|
| Hotend Heater              | `PB3` (HE0)                     |
| Bed Heater                 | `PD7` (BED)                     |
| Hotend Thermistor          | `PA2` (TH0)                     |
| Bed Thermistor             | `PA1` (TB)                      |
| Hotend Cooling Fan         | `PB6` (FAN1)                    |
| Part Cooling Fan           | `PB7` (FAN0)                    |
| Motherboard Fan (Optional) | `PB5` (FAN2)                    |
| PINDA V2 / SuperPINDA      | `PC13` (Probe)                  |
| PINDA V2 Thermistor        | `PA3` (TH1)                     |
| PINDA 5V                   | (5V pin in PWRDET)*             |
| BLTouch                    | `PE5` + `PC13` (SERVOS + Probe) |
| Filament Runout            | `PC2` (E0DET)                   |
| NeoPixels / RGB            | `PE6` (RGB)                     |
| X Motor                    | (XM)                            |
| Y Motor                    | (YM)                            |
| Z1 Motor                   | (ZAM)                           |
| Z2 Motor                   | (E1M)                           |
| Extruder Motor             | (E0M)                           |

> [!NOTE]
> \* PINDA 5V source can be any available/unused 5V pin

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.

## SKR V2.0 (All Versions)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/176592136-02b4346f-427f-4596-bc73-ee51066042f1.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/176592067-98bf7dae-95ba-45a8-a558-db0feb1596c5.png">
  <img alt="SKR V2.0 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/176592067-98bf7dae-95ba-45a8-a558-db0feb1596c5.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/bigtreetech/SKR-2/blob/master/Hardware/BIGTREETECH%20SKR%202-Pin.pdf">SKR V2.0 Pins Diagram</a>
</p>

|                            | Pin Number / Name              |
|----------------------------|--------------------------------|
| Hotend Heater              | `PB3` (HE0)                    |
| Bed Heater                 | `PD7` (BED)                    |
| Hotend Thermistor          | `PA2` (TH0)                    |
| Bed Thermistor             | `PA1` (TB)                     |
| Hotend Cooling Fan         | `PB6` (FAN1)                   |
| Part Cooling Fan           | `PB7` (FAN0)                   |
| Motherboard Fan (Optional) | `PB5` (FAN2)                   |
| PINDA V2 / SuperPINDA      | `PE4` (Probe)                  |
| PINDA V2 Thermistor        | `PA3` (TH1)                    |
| PINDA 5V                   | (5V pin in PWRDET)*            |
| BLTouch                    | `PE5` + `PE4` (SERVOS + Probe) |
| Filament Runout            | `PC2` (E0DET)                  |
| NeoPixels / RGB            | `PE6` (RGB)                    |
| X Motor                    | (XM)                           |
| Y Motor                    | (YM)                           |
| Z1 Motor                   | (ZMA)                          |
| Z2 Motor                   | (E1M)                          |
| Extruder Motor             | (E0M)                          |

> [!NOTE]
> \* PINDA 5V source can be any available/unused 5V pin

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.

## SKR V1.4 (All Versions)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/176593234-0764e41a-2d23-4677-8af2-6f1f6257e47f.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/176593182-03e865f9-5aa9-41a4-b2cf-d96f2b560d24.png">
  <img alt="SKR V1.4 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/176593182-03e865f9-5aa9-41a4-b2cf-d96f2b560d24.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/bigtreetech/BIGTREETECH-SKR-V1.3/blob/master/BTT%20SKR%20V1.4/Hardware/BTT%20SKR%20V1.4PIN.pdf">SKR V1.4 Pins Diagram</a>
</p>

|                       | Pin Number / Name                 |
|-----------------------|-----------------------------------|
| Hotend Heater         | `P2.7` (HE0)                      |
| Bed Heater            | `P2.5` (BED)                      |
| Hotend Thermistor     | `P0.24` (TH0)                     |
| Bed Thermistor        | `P0.25` (TB)                      |
| Hotend Cooling Fan    | `P2.4` (HE1)                      |
| Part Cooling Fan      | `P2.3` (FAN0)                     |
| PINDA V2 / SuperPINDA | `P0.10` (Probe)                   |
| PINDA V2 Thermistor   | `P0.23` (TH1)                     |
| PINDA 5V              | (5V pin in PWRDET)*               |
| BLTouch               | `P2.0` + `P0.10` (SERVOS + Probe) |
| Filament Runout       | `P1.26` (E0DET)                   |
| NeoPixels / RGB       | `P1.24` (NeoPixel)                |
| X Motor               | (XM)                              |
| Y Motor               | (YM)                              |
| Z1 Motor              | (ZMA)                             |
| Z2 Motor              | (E1M)                             |
| Extruder Motor        | (E0M)                             |

> [!NOTE]
> \* PINDA 5V source can be any available/unused 5V pin

> [!IMPORTANT]
> Prusa MK3/S/+: Driver DIAG pins must be cut or desoldered from Z, Z2 (E1), & E0 drivers or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Driver DIAG pins must be cut or desoldered from X, Y, Z, Z2 (E1), & E0 drivers or homing and filament runout will not work correctly.

## SKR V1.3

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/306eb9d3-62ad-46fc-acda-90a0248afdb1">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/cc14275d-5d38-4fbc-a9bb-e38d6175e53a">
  <img alt="SKR V1.3 Pins Diagram" src="https://github.com/user-attachments/assets/cc14275d-5d38-4fbc-a9bb-e38d6175e53a" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/bigtreetech/BIGTREETECH-SKR-V1.3/blob/master/BTT%20SKR%20V1.3/hardware/SKR-V1.3-PIN.pdf">SKR V1.3 Pins Diagram</a>
</p>

|                       | Pin Number / Name              |
|-----------------------|--------------------------------|
| Hotend Heater         | `P2.7` (HE0)                   |
| Bed Heater            | `P2.5` (BED)                   |
| Hotend Thermistor     | `P0.24` (TH0)                  |
| Bed Thermistor        | `P0.23` (TB)                   |
| Hotend Cooling Fan    | `P2.4` (HE1)                   |
| Part Cooling Fan      | `P2.3` (FAN)                   |
| PINDA V2 / SuperPINDA | `P1.25` (Z-)                   |
| PINDA V2 Thermistor   | `P0.25` (TH1)                  |
| PINDA 5V              | (5V pin in Z+)*                |
| BLTouch               | `P2.0` + `P1.25` (SERVOS + Z-) |
| Filament Runout       | `P1.28` (X+)                   |
| X Motor               | (X)                            |
| Y Motor               | (Y)                            |
| Z1 Motor              | (Z)                            |
| Z2 Motor              | (E1)                           |
| Extruder Motor        | (E0)                           |

> [!NOTE]
> \* PINDA 5V source can be any available/unused 5V pin

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.

## BTT002 V1.0

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/176593591-b30feceb-e08a-44ca-8e00-269159d62080.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/176593533-ab2a04e4-4f76-4df6-840b-ff00db7e4bb8.png">
  <img alt="BTT002 V1.0 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/176593533-ab2a04e4-4f76-4df6-840b-ff00db7e4bb8.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/bigtreetech/BTT002-V1.0/blob/master/Hardware/BTT002%20V1.0%20PIN.pdf">BTT002 V1.0 Pins Diagram</a>
</p>

|                       | Pin Number / Name           |
|-----------------------|-----------------------------|
| Hotend Heater         | `PE6` (HE)                  |
| Bed Heater            | `PE5` (BED OUT)             |
| Hotend Thermistor     | `PA2` (T0)                  |
| Bed Thermistor        | `PA1` (T2)                  |
| Hotend Cooling Fan    | `PB9` (FAN0)                |
| Part Cooling Fan      | `PB8` (FAN1)                |
| PINDA V2 / SuperPINDA | `PD1` (Z-PROBE)             |
| PINDA V2 Thermistor   | `PC3` (Shared with Z-PROBE) |
| PINDA 5V              | (Shared with Z-PROBE)       |
| BLTouch               | N/A                         |
| Filament Runout       | `PA15` (Shared with EXP3)   |
| NeoPixels / RGB       | N/A                         |
| X Motor               | (XM)                        |
| Y Motor               | (YM)                        |
| Z1 Motor              | (ZAM)                       |
| Z2 Motor              | (ZBM)                       |
| Extruder Motor        | (EM)                        |

> [!IMPORTANT]
> Prusa MK3/S/+: Driver DIAG pins must be cut or desoldered from Z & E drivers or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Driver DIAG pins must be cut or desoldered from X, Y, Z, & E drivers or homing and filament runout will not work correctly.

## SKR Mini E3 V3.0

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/176596662-08a55042-06f1-4e65-85ba-b04ba76a7b93.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/176596634-0f406cfe-9f71-4803-b70c-57ad9cdcd6a0.png">
  <img alt="SKR Mini E3 V3.0 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/176596634-0f406cfe-9f71-4803-b70c-57ad9cdcd6a0.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/blob/master/hardware/BTT%20SKR%20MINI%20E3%20V3.0/Hardware/BTT%20E3%20SKR%20MINI%20V3.0_PIN.pdf">SKR Mini E3 V3.0 Pins Diagram</a>
</p>

|                            | Pin Number / Name                    |
|----------------------------|--------------------------------------|
| Hotend Heater              | `PC8` (E0)                           |
| Bed Heater                 | `PC9` (HB)                           |
| Hotend Thermistor          | `PA0` (TH0)                          |
| Bed Thermistor             | `PC4` (THB)                          |
| Hotend Cooling Fan         | `PC7` (FAN1)                         |
| Part Cooling Fan           | `PC6` (FAN0)                         |
| Motherboard Fan (Optional) | `PB15` (FAN2)                        |
| SuperPINDA                 | `PC14` (Shared with Z-PROBE)         |
| SuperPINDA 5V              | (Shared with Z-PROBE)                |
| BLTouch                    | `PA1` + `PC14` (Shared with Z-PROBE) |
| Filament Runout            | `PC15` (E0-STOP)                     |
| NeoPixels / RGB            | `PA8` (Neo-PWR1)                     |
| X Motor                    | (XM)                                 |
| Y Motor                    | (YM)                                 |
| Z1 Motor                   | (ZAM)                                |
| Z2 Motor                   | (ZBM)                                |
| Extruder Motor             | (EM)                                 |

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z & E or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, & E or homing and filament runout will not work correctly.


## SKR Mini E3 V3.0.1

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/191929757-1fd4489f-fd56-4b56-8ce1-bd6a5b32f5ec.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/191929706-44bb7faf-7322-412e-84fd-758694731fb7.png">
  <img alt="SKR Mini E3 V3.0 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/191927882-cb9b5fff-ae80-4d57-b367-6406e426de98.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/blob/master/hardware/BTT%20SKR%20MINI%20E3%20V3.0.1/Hardware/BTT%20E3%20SKR%20MINI%20V3.0.1_PIN.pdf">SKR Mini E3 V3.0.1 Pins Diagram</a>
</p>

|                            | Pin Number / Name                    |
|----------------------------|--------------------------------------|
| Hotend Heater              | `PA15` (E0)                          |
| Bed Heater                 | `PB3` (HB)                           |
| Hotend Thermistor          | `PC5` (TH0)                          |
| Bed Thermistor             | `PC4` (THB)                          |
| Hotend Cooling Fan         | `PA8` (FAN1)                         |
| Part Cooling Fan           | `PC9` (FAN0)                         |
| Motherboard Fan (Optional) | `PC8` (FAN2)                         |
| SuperPINDA                 | `PA1` (Shared with Z-PROBE)          |
| SuperPINDA 5V              | (Shared with Z-PROBE)                |
| BLTouch                    | `PA0` + `PA1` (Shared with Z-PROBE)  |
| Filament Runout            | `PC15` (E0-STOP)                     |
| NeoPixels / RGB            | `PA14` (RGB-PWR1)                    |
| X Motor                    | (XM)                                 |
| Y Motor                    | (YM)                                 |
| Z1 Motor                   | (ZAM)                                |
| Z2 Motor                   | (ZBM)                                |
| Extruder Motor             | (EM)                                 |

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z & E or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, & E or homing and filament runout will not work correctly.

## SKR Mini E3 V2.0

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/205416772-aecf0b70-aa2d-43aa-aeaf-52a12203d3b6.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/205416780-9d802730-e00e-49c0-95fb-28af2e86d413.png">
  <img alt="SKR Mini E3 V3.0 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/205416780-9d802730-e00e-49c0-95fb-28af2e86d413.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/blob/master/hardware/BTT%20SKR%20MINI%20E3%20V2.0/Hardware/BTT%20SKR%20MINI%20E3%20V2.0-PIN.pdf">SKR Mini E3 V2.0 Pins Diagram</a>
</p>

|                       | Pin Number / Name                    |
|-----------------------|--------------------------------------|
| Hotend Heater         | `PC8` (E0)                           |
| Bed Heater            | `PC9` (HB)                           |
| Hotend Thermistor     | `PA0` (TH0)                          |
| Bed Thermistor        | `PC3` (THB)                          |
| Hotend Cooling Fan    | `PC7` (FAN1)                         |
| Part Cooling Fan      | `PC6` (FAN0)                         |
| SuperPINDA            | `PC14` (Shared with Z-PROBE)         |
| SuperPINDA 5V         | (Shared with Z-PROBE)                |
| BLTouch               | `PA1` + `PC14` (Shared with Z-PROBE) |
| Filament Runout       | `PC15` (E0-STOP)                     |
| NeoPixels / RGB       | `PA8` (NEOPIXEL)                     |
| X Motor               | (XM)                                 |
| Y Motor               | (YM)                                 |
| Z1 Motor              | (ZAM)                                |
| Z2 Motor              | (ZBM)                                |
| Extruder Motor        | (EM)                                 |

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z & E or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, & E or homing and filament runout will not work correctly.


# Makerbase / MKS

## Robin Nano V3 (All Versions)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/176692442-cfdc8dcc-c198-435c-a149-14ce07f82296.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/176692407-24e23f3a-a3d0-404e-9290-4f26f2b44e8a.png">
  <img alt="Robin Nano V3.0 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/176692407-24e23f3a-a3d0-404e-9290-4f26f2b44e8a.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/makerbase-mks/MKS-Robin-Nano-V3.X/blob/main/hardware/MKS%20Robin%20Nano%20V3.0_004/MKS%20Robin%20Nano%20V3.0_004%20PIN.pdf">Robin Nano V3.0 Pins Diagram</a>
</p>

|                            | Pin Number / Name            |
|----------------------------|------------------------------|
| Hotend Heater              | `PE5` (HE0)                  |
| Bed Heater                 | `PA0` (H-BED)                |
| Hotend Thermistor          | `PC1` (TH1)                  |
| Bed Thermistor             | `PC0` (TB)                   |
| Hotend Cooling Fan         | `PB1` (FAN2)                 |
| Part Cooling Fan           | `PC14` (FAN1)                |
| Motherboard Fan (Optional) | `PB0` (HE1)                  |
| PINDA V2 / SuperPINDA      | `PC8` (Z-)                   |
| PINDA V2 Thermistor        | `PA2` (TH2)                  |
| PINDA 5V                   | (5V pin in Z- or Z+)*        |
| BLTouch                    | `PA8` + `PC8` (BLTouch + Z-) |
| Filament Runout            | `PA4` (MT\_DET1)             |
| NeoPixels / RGB            | N/A                          |
| X Motor                    | (X)                          |
| Y Motor                    | (Y)                          |
| Z1 Motor                   | (Z1)                         |
| Z2 Motor                   | (E1)                         |
| Extruder Motor             | (E0)                         |

> [!NOTE]
> \* PINDA 5V source can be any available/unused 5V pin

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.


## Eagle V1.0

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/275348476-7228cc25-5fd5-43e8-9606-cc7adc352a91.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/275348502-198916cf-e800-42e1-b83f-066bf48f1752.png">
  <img alt="Eagle V1.0 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/275348502-198916cf-e800-42e1-b83f-066bf48f1752.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/makerbase-mks/MKS-EAGLE/blob/main/hardware/MKS%20Eagle%20V1.0_001/MKS%20Eagle%20V1.0_001%20PIN.pdf">Eagle V1.0 Pins Diagram</a>
</p>

|                            | Pin Number / Name            |
|----------------------------|------------------------------|
| Hotend Heater              | `PE5` (HE0)                  |
| Bed Heater                 | `PA0` (H-BED)                |
| Hotend Thermistor          | `PC1` (TH1)                  |
| Bed Thermistor             | `PC0` (TB)                   |
| Hotend Cooling Fan         | `PB1` (FAN2)                 |
| Part Cooling Fan           | `PC14` (FAN1)                |
| Motherboard Fan (Optional) | `PB0` (HE1)                  |
| PINDA V2 / SuperPINDA      | `PC8` (Z-)                   |
| PINDA V2 Thermistor        | `PA2` (TH2)                  |
| PINDA 5V                   | (5V pin in Z- or Z+)*        |
| BLTouch                    | `PA8` + `PC8` (BLTouch + Z-) |
| Filament Runout            | `PA4` (MT\_DET1)             |
| NeoPixels / RGB            | N/A                          |
| X Motor                    | (X)                          |
| Y Motor                    | (Y)                          |
| Z1 Motor                   | (Z1)                         |
| Z2 Motor                   | (E1)                         |
| Extruder Motor             | (E0)                         |

> [!NOTE]
> \* PINDA 5V source can be any available/unused 5V pin

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.


## SGEN_L V2.0

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/176692244-c4b7d7ab-c980-4444-ba3b-86a0a8ea4d09.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/176692227-9c9687ae-5b32-4b86-91d8-7c259435092a.png">
  <img alt="SGEN_L V2.0 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/176692227-9c9687ae-5b32-4b86-91d8-7c259435092a.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Hardware/MKS%20SGEN_L%20V2.0_003/MKS%20SGEN_L%20V2.0_003%20PIN.pdf">SGEN_L V2.0 Pins Diagram</a>
</p>

|                            | Pin Number / Name              |
|----------------------------|--------------------------------|
| Hotend Heater              | `P2.7` (HE0)                   |
| Bed Heater                 | `P2.5` (BED)                   |
| Hotend Thermistor          | `P0.23` (TH1)                  |
| Bed Thermistor             | `P0.24` (TB1)                  |
| Hotend Cooling Fan         | `P1.4` (FAN2)                  |
| Part Cooling Fan           | `P2.4` (FAN1)                  |
| Motherboard Fan (Optional) | `P2.6` (HE1)                   |
| PINDA V2 / SuperPINDA      | `P1.25` (Z-)                   |
| PINDA V2 Thermistor        | `P0.25` (TH2)                  |
| PINDA 5V                   | (5V pin in Z- or Z+)*          |
| BLTouch                    | `P1.24` + `P1.25` (SERVO + Z-) |
| Filament Runout            | `P1.28` (X+)                   |
| NeoPixels / RGB            | N/A                            |
| X Motor                    | (X)                            |
| Y Motor                    | (Y)                            |
| Z1 Motor                   | (Z1)                           |
| Z2 Motor                   | (E1)                           |
| Extruder Motor             | (E0)                           |

> [!NOTE]
> \* PINDA 5V source can be any available/unused 5V pin

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, Z2 (E1), & E0 or homing and filament runout will not work correctly.

## Robin E3 (All Versions)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/176692128-9026afd4-5b6d-4fc9-9c8a-bc8d60836bf1.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/176692040-f9b6db4c-0c31-44f4-aa93-10b3de8e2411.png">
  <img alt="Robin E3 Pins Diagram" src="https://user-images.githubusercontent.com/13375512/176692040-f9b6db4c-0c31-44f4-aa93-10b3de8e2411.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/MKS%20Robin%20E3%20V1.1_004/MKS%20Robin%20E3%20V1.1_004%20PIN.pdf">Robin E3 Pins Diagram</a>
</p>

|                       | Pin Number / Name             |
|-----------------------|-------------------------------|
| Hotend Heater         | `PC9` (HE0)                   |
| Bed Heater            | `PC8` (H-BED)                 |
| Hotend Thermistor     | `PA0` (ETEMP)                 |
| Bed Thermistor        | `PA1` (B-MOT)                 |
| Hotend Cooling Fan    | N/A (Wire to 24V)             |
| Part Cooling Fan      | `PA8` (FAN0)                  |
| SuperPINDA            | `PB1` (Probe)                 |
| SuperPINDA 5V         | (5V pin in Probe)*            |
| BLTouch               | `PA3` + `PB1` (SERVO + Probe) |
| Filament Runout       | `PB10` (MT-DET)               |
| NeoPixels / RGB       | `PA2` (NeoPixel)              |
| X Motor               | (X)                           |
| Y Motor               | (Y)                           |
| Z1 Motor              | (Z1)                          |
| Z2 Motor              | (Z2)                          |
| Extruder Motor        | (E)                           |

> [!NOTE]
> \* SuperPINDA 5V source can be any available/unused 5V pin

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z & E or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, & E or homing and filament runout will not work correctly.

## Robin E3D (All Versions)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/13375512/176691715-a13e635b-7610-49ee-a28c-97b3e2b235b2.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/13375512/176691603-a0d969d2-f0ba-47af-80e0-3bcc3fef3fe7.png">
  <img alt="Robin E3D Pins Diagram" src="https://user-images.githubusercontent.com/13375512/176691603-a0d969d2-f0ba-47af-80e0-3bcc3fef3fe7.png" width="75%">
</picture>

<p align="center">Source: <a href="https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/MKS%20Robin%20E3D%20V1.1_003/MKS%20Robin%20E3D%20V1.1_003%20PIN.pdf">Robin E3D Pins Diagram</a>
</p>

|                       | Pin Number / Name             |
|-----------------------|-------------------------------|
| Hotend Heater         | `PC9` (HE0)                   |
| Bed Heater            | `PC8` (H-BED)                 |
| Hotend Thermistor     | `PA0` (ETEMP)                 |
| Bed Thermistor        | `PA1` (B-MOT)                 |
| Hotend Cooling Fan    | N/A (Wire to 24V)             |
| Part Cooling Fan      | `PA8` (FAN0)                  |
| SuperPINDA            | `PB1` (Probe)                 |
| SuperPINDA 5V         | (5V pin in Probe)*            |
| BLTouch               | `PA3` + `PB1` (SERVO + Probe) |
| Filament Runout       | `PB10` (MT-DET)               |
| NeoPixels / RGB       | `PA2` (NeoPixel)              |
| X Motor               | (X)                           |
| Y Motor               | (Y)                           |
| Z1 Motor              | (Z1)                          |
| Z2 Motor              | (Z2)                          |
| Extruder Motor        | (E)                           |

> [!NOTE]
> \* SuperPINDA 5V source can be any available/unused 5V pin

> [!IMPORTANT]
> Prusa MK3/S/+: Motherboard DIAG jumpers must be installed for X & Y and removed for Z & E or homing and filament runout will not work correctly.
>
> Prusa MK2.5S: Motherboard DIAG jumpers must be removed for X, Y, Z, & E or homing and filament runout will not work correctly.
