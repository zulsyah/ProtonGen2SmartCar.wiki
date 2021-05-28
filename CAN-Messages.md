# Full documentation of CAN Messages used in Proton Gen2 SmartCar System

Protocol use : `CAN 2.0A`

Speed        : `500000 bit/s`

Endianness   : `Little`

## Table of Content

- [List of nodes and it's respective CAN ID/Message](#list-of-nodes-and-it-s-respective-can-id-message)
    + [LCD 16x4 Node](#lcd-16x4-node)

## List of nodes and it's respective CAN ID/Message

1. #### Alarm Remote Node
   Message ID : `0x001`

   Length : `7 byte`

Byte | Name | DataType | Min | Max | Description / Remarks
-----| ---- | -------- | --- | --- | --------------------- |
`byte[0]` | Lock using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |
`byte[1]` | Unlock using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |
`byte[2]` | Remote Start using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |
`byte[3]` | Open Trunk using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |
`byte[4]` | Make siren using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |
`byte[5]` | Turn off/on PKE mode on compatible alarm system | `bool` | 0 | 1 | 0: False, 1: True |
`byte[6]` | Mute siren using alarm default remote | `bool` | 0 | 1 | 0: False, 1: True |

> This is dump command, will not get any feedback

2. #### Car Ignition Node
   Message ID : `0x002`

   Length : `5 byte`

Byte | Name | DataType | Min | Max | Description / Remarks
-----| ---- | -------- | --- | --- | --------------------- |
`byte[0]` | [1-0] Reset Ignition | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [2-1] ACC Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [3-2] ON Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [4-3] ON2 Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [5-4] STARTER Switch | `int2` | 0 | 2 | 0: False, 1:T rue, 2: False (Will engage starter for 2 seconds) |
`byte[1]` | [2-0] HS CAR START SEQUENCE | `int3` | 0 | 4 | 0: OFF, 1: ACC, 2: ON, 3: START, 4: FAULT |
`byte[2]` | [1-0] Immobilizer Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[2]` | [2-1] Fuel Pump Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[4]` | [2-0] Keyfob Position | `int3` | 0 | 4 | 0: Keyout, 1: Keyin, 2: ACC, 3: ON, 4: START, 5: FAULT |
`byte[5]` | [2-0] Ignition Status, vIN sensor | `int3` | 0 | 4 | 0: OFF, 1: ACC, 2: ON, 3: START, 4: FAULT |

> HS means Human Simulated

3. #### Car Light Node
   Message ID : `0x002`

   Length : `5 byte`

Byte | Name | DataType | Min | Max | Description / Remarks
-----| ---- | -------- | --- | --- | --------------------- |
`byte[0]` | [1-0] Reset Ignition | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [2-1] ACC Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [3-2] ON Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [4-3] ON2 Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [5-4] STARTER Switch | `int2` | 0 | 2 | 0: False, 1:T rue, 2: False (Will engage starter for 2 seconds) |
`byte[1]` | [2-0] HS CAR START SEQUENCE | `int3` | 0 | 4 | 0: OFF, 1: ACC, 2: ON, 3: START, 4: FAULT |
`byte[2]` | [1-0] Immobilizer Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[2]` | [2-1] Fuel Pump Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[4]` | [2-0] Keyfob Position | `int3` | 0 | 4 | 0: Keyout, 1: Keyin, 2: ACC, 3: ON, 4: START, 5: FAULT |
`byte[5]` | [2-0] Ignition Status, vIN sensor | `int3` | 0 | 4 | 0: OFF, 1: ACC, 2: ON, 3: START, 4: FAULT |

> HS means Human Simulated

4. #### Air Conditioning Node
   Message ID : `0x002`

   Length : `5 byte`

Byte | Name | DataType | Min | Max | Description / Remarks
-----| ---- | -------- | --- | --- | --------------------- |
`byte[0]` | [1-0] Reset Ignition | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [2-1] ACC Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [3-2] ON Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [4-3] ON2 Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[0]` | [5-4] STARTER Switch | `int2` | 0 | 2 | 0: False, 1:T rue, 2: False (Will engage starter for 2 seconds) |
`byte[1]` | [2-0] HS CAR START SEQUENCE | `int3` | 0 | 4 | 0: OFF, 1: ACC, 2: ON, 3: START, 4: FAULT |
`byte[2]` | [1-0] Immobilizer Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[2]` | [2-1] Fuel Pump Switch | `int2` | 0 | 2 | 0: False, 1: True, 2: False |
`byte[4]` | [2-0] Keyfob Position | `int3` | 0 | 4 | 0: Keyout, 1: Keyin, 2: ACC, 3: ON, 4: START, 5: FAULT |
`byte[5]` | [2-0] Ignition Status, vIN sensor | `int3` | 0 | 4 | 0: OFF, 1: ACC, 2: ON, 3: START, 4: FAULT |

> HS means Human Simulated

20. #### LCD 16x4 Node
   Message ID : `0x21`

   Length : `8`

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