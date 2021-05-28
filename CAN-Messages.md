# Full documentation of CAN Messages used in Proton Gen2 SmartCar System

Protocol use : `CAN 2.0A`

Speed        : `500000 bit/s`

Endianness   : `Little`

## Table of Content

- [List of nodes and it's respective CAN ID/Message](#list-of-nodes-and-it-s-respective-can-id-message)
    + [LCD 16x4 Node](#lcd-16x4-node)

## List of nodes and it's respective CAN ID/Message
1. #### LCD 16x4 Node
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