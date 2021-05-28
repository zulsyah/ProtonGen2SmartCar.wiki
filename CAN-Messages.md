# Full documentation of CAN Messages used in Proton Gen2 SmartCar System

Protocol use : CAN 2.0A

Speed: 500000 bit/s

Endianness : Litte

1. First ordered list item
2. Another item
⋅⋅* Unordered sub-list. 
1. Actual numbers don't matter, just that it's a number
⋅⋅1. Ordered sub-list
4. And another item.

⋅⋅⋅You can have properly indented paragraphs within list items. Notice the blank line above, and the leading spaces (at least one, but we'll use three here to also align the raw Markdown).

⋅⋅⋅To have a line break without a paragraph, you will need to use two trailing spaces.⋅⋅
⋅⋅⋅Note that this line is separate, but within the same paragraph.⋅⋅
⋅⋅⋅(This is contrary to the typical GFM line break behaviour, where trailing spaces are not required.)

* Unordered list can use asterisks
- Or minuses
+ Or pluses


## List of nodes and it's respective CAN ID/Message
1. LCD 16x4 Node



1. [Paste Your Document In Here](#paste-your-document-in-here)
... [And a table of contents](#and-a-table-of-contents)
... [On the right](#on-the-right)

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