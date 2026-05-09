Coins supports coloring and formatting of components using the minimessage format. This means that all color codes go in diamond brackets. Anything you see in diamond brackets is a defined color. So-called 'legacy' color codes (&-codes) are not supported.
- Official minimessage documentation: https://docs.papermc.io/adventure/minimessage/format/
- Tool to try out coloring and formatting: https://webui.advntr.dev/

Minimessage allows for much customization, like shadow color, translatables, rainbow, gradients, fonts, or even sprites and heads to be included in the components. Some of these features do not work on Spigot. Paper has support for every feature.

## Colors
It is important to understand that any color is supported! You can use a hex code in diamond brackets, like `<#FF00000>` to use this color. But next to that, the following named colors can also be used:

<img width="768" height="512" alt="Color codes in Coins" src="https://github.com/user-attachments/assets/3febd8ac-2fc6-4426-a84c-da65e7357e45" />

As the [minimessage documentation](https://docs.papermc.io/adventure/minimessage/format/) also states, you can color components and items with shadow, rainbow, gradient, transition, and more!

## Decoration
As the [minimessage documentation](https://docs.papermc.io/adventure/minimessage/format/) states, the following decorations can be used:
| Name | Tag |
| ---- | --- |
| Bold | `<bold>`, `<b>` |
| Italic | `<italic>`, `<i>`, `<em>` |
| Underlined | `<underlined>`, `<u>` |
| Strikethrough | `<strikethrough>`, `<st>` |
| Obfuscated | `<obfuscated>`, `<obf>` |

## Examples

### Deposit message
`'<up>↑ <money>{currency}{amount}'`

<img width="137" height="29" alt src="https://github.com/user-attachments/assets/72b27f47-3d7a-45fb-904b-1886526ae11c" />

`'<up>↑ <white><head:9f2143d0-349c-4d4b-b0ae-9013f39a59dd> <money>{amount}'`

<img width="124" height="34" alt="afbeelding" src="https://github.com/user-attachments/assets/dbd43bec-8b08-4180-885e-8e4f7c62b4c7" />

### Gradient
`'<#f9e76d>{amount} <gradient:#e39a33:#f9ce64>Coins'`

<img width="181" height="67" alt="afbeelding" src="https://github.com/user-attachments/assets/3c35056b-8606-4455-a8b2-99ef0b6c2a75" />

### Translatable
`'<minecoin_gold><lang:options.clouds.fancy> <lang:trim_material.minecraft.gold>'`

<img width="327" height="71" alt="afbeelding" src="https://github.com/user-attachments/assets/06ec773e-5347-491e-9f81-f0fa28e126de" />

### Head and rainbow
`'<white><head:jeb_> <rainbow>Rainbow Coin'`

<img width="210" height="48" alt="afbeelding" src="https://github.com/user-attachments/assets/093c02e0-499e-4c52-a909-ff29388642e3" />

### Item sprite
`'<gold><sprite:"minecraft:items":item/raw_gold>'`

<img width="95" height="51" alt="afbeelding" src="https://github.com/user-attachments/assets/f65aba58-4693-481c-af54-8bae503cba8b" />
