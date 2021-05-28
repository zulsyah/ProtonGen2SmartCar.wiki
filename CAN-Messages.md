# Full documentation of CAN Messages used in Proton Gen2 SmartCar System

## Table of Content

- [Introduction](#introduction)
- [List of nodes and it's respective CAN ID/Message](#list-of-nodes-and-it-s-respective-can-id-message)
    + [Alarm Remote Node](#alarm-remote-node)
    + [Car Ignition Node](#car-ignition-node)
    + [Push-Start Ignition Node (optional)](#push-start-ignition-node--optional-)
    + [Air Conditioning Node](#air-conditioning-node)
- [Accessories Node](#accessories-node)
    + [LCD Display](#lcd-display)

## Introduction

This Wiki shows all the CANBus data for this project

- Protocol use : `CAN 2.0A`
- Speed        : `500000 bit/s`
- Endianness   : `Little`

## List of nodes and it's respective CAN ID/Message

1. #### Alarm Remote Node

   - Car RAW Data SendOut Ignition
     + Message ID : `0x001`
     + Length : `7 byte`

       Byte | Name | DataType | Min | Max | Description / Remarks
       -----| ---- | -------- | --- | --- | --------------------- |
       `byte[0]` | Lock using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |
       `byte[1]` | Unlock using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |
       `byte[2]` | Remote Start using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |
       `byte[3]` | Open Trunk using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |
       `byte[4]` | Make siren using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |
       `byte[5]` | Turn off/on PKE mode on compatible alarm system | `bool` | 0 | 1 | 0: False, 1: True |
       `byte[6]` | Mute siren using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |

   > This is dump node, will not get any feedback
---
2. #### Car Ignition Node

   - Car RAW Data SendOut Ignition
     + Message ID : `0x002`
     + Length : `5 byte`

       Byte | Name | DataType | Min | Max | Description / Remarks
       -----| ---- | -------- | --- | --- | --------------------- |
       `byte[0]` | Reset Ignition | `bool` | 0 | 2 | 0: False, 1: True |
       `byte[1]` | Keyfob Chime Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: Fault|
       `byte[2]` | ACC Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: Fault |
       `byte[3]` | ON Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: Fault |
       `byte[4]` | ON2 Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: Fault |
       `byte[5]` | STARTER Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: Fault (Use with caution!)|

   - Car HS SendOut Ignition
     + Message ID : `0x003`
     + Length : `1 byte`

       Byte | Name | DataType | Min | Max | Description / Remarks
       -----| ---- | -------- | --- | --- | --------------------- |
       `byte[0]` | HS CAR START SEQUENCE | `int3` | 0 | 4 | 0: OFF, 1: ACC, 2: ON, 3: START, 4: FAULT |

   - Car OEM Alarm SendOut IMMO/FUELPUMP
     + Message ID : `0x004`
     + Length : `2 byte`

       Byte | Name | DataType | Min | Max | Description / Remarks
       -----| ---- | -------- | --- | --- | --------------------- |
       `byte[0]` | Immobilizer Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: Fault |
       `byte[1]` | Fuel Pump Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: Fault |

   - Car Ignition Node Status
     + Message ID : `0x050`
     + Length : `3 byte`

       Byte | Name | DataType | Min | Max | Description / Remarks
       -----| ---- | -------- | --- | --- | --------------------- |
       `byte[0]` | Keyfob Status | `int2` | 0 | 2 | 0: Keyout, 1: Keyin, 2: Fault|
       `byte[1]` | Keyfob Position | `int3` | 0 | 4 | 0: OFF, 1: ACC, 2: ON, 3: START, 4: FAULT |
       `byte[2]` | Ignition RAW Status, vIN sensor | `int3` | 0 | 4 | 0: OFF, 1: ACC, 2: ON, 3: START, 4: FAULT |

   > HS means Human Simulated
---
3. #### Push-Start Ignition Node (optional)

   - Car RAW Data SendOut Ignition
     + Message ID : `0x005`
     + Length : `5 byte`

       Byte | Name | DataType | Min | Max | Description / Remarks
       -----| ---- | -------- | --- | --- | --------------------- |
       `byte[0]` | Reset Ignition | `bool` | 0 | 2 | 0: False, 1: True |
       `byte[1]` | Brake Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: Fault |
       `byte[2]` | Push-start Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: Fault |
       `byte[3]` | HS CAR START SEQUENCE | `bool` | 0 | 4 | 0: False, 1: True |
       `byte[4]` | HS COLD CAR START SEQUENCE | `bool` | 0 | 4 | 0: False, 1: True, 2: Fault |

   > HS means Human Simulated
---
4. #### Air Conditioning Node

   - Car RAW AC SendOut ACPanel
     + Message ID : `0x005`
     + Length : `5 byte`

       Byte | Name | DataType | Min | Max | Description / Remarks
       -----| ---- | -------- | --- | --- | --------------------- |
       `byte[0]` | Compressor Switch | `int2` | 0 | 2 | 0: False, 1: True 2: Fault |
       `byte[1]` | Recirculate Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: Fault |
       `byte[2]` | Blower Fan Speed | `int32` | 0 | 255 | 1~100 Percentage, 255: Fault |
       `byte[3]` | AC Power | `int32` | 0 | 255 | 1~100 Percentage, 255: Fault |
       `byte[4]` | Blower mode | `int3` | 0 | 4 | 0: Face, 1: Face and Leg, 2: Leg, 3: Leg and Defroster, 4: Defroster |

## Accessories Node
1. #### LCD Display

   - LCD 16x4 I2C RAW SendOut Display
     + Message ID : `0x100`
     + Length : `8 byte`

       Byte | Name | DataType | Min | Max | Description / Remarks
       -----| ---- | -------- | --- | --- | --------------------- |
       `byte[0]` | LCD Data | `byte` | | | Data for LCD |
       `byte[1]` | LCD Data | `byte` | | | Data for LCD |
       `byte[2]` | LCD Data | `byte` | | | Data for LCD |
       `byte[3]` | LCD Data | `byte` | | | Data for LCD |
       `byte[4]` | LCD Data | `byte` | | | Data for LCD |
       `byte[5]` | LCD Data | `byte` | | | Data for LCD |
       `byte[6]` | LCD Data | `byte` | | | Data for LCD |
       `byte[7]` | LCD Data | `byte` | | | Data for LCD |