# Changelog

## Software v1.2 – 2026-12-29

- **FujiNet:** A2Term calls bulletin boards through a FujiNet, with telnet. Choose the slot of its SmartPort in Setup > Modem and Port, and write the name or the address as the number, with the port after a colon: `bbs.example.com:6502`.
- ZMODEM and XMODEM work through the FujiNet too, and A2Term can start from a disk of the same FujiNet.
- The modem and the Uthernet II work as before. The phone book and the settings of versions 1.0 and 1.1 (the file PHONES) can be used in 1.2.

## Software v1.1 – 2026-12-28

- **Uthernet II:** A2Term calls bulletin boards through the network, with telnet. Choose the slot of the card in Setup > Modem and Port, and write the name or the address as the number, with the port after a colon: `bbs.example.com:6502`.
- **Network:** the address comes from the router (DHCP), or can be set in Setup > Network. Works in emulators whose card has a network of its own, such as GSSquared; if that network does not find names, A2Term asks Quad9 (9.9.9.9) or the DNS that you set.
- **ZMODEM:** receives several files at once with their names, sends files, and starts by itself when the bulletin board begins.
- **ProTERM Special:** a new kind of screen, with inverse text, MouseText and sounds. In Setup > Terminal, or for each number of the phone book.
- The phone book and the settings of version 1.0 (the file PHONES) can be used in 1.1.

## Software v1.0 – 2026-12-27

First version.

- Terminal of 80 columns with ANSI, VT100 and the characters of the IBM PC, in a window or on the full screen.
- Phone book with 12 numbers, dialing with Hayes commands, and calling again when the line is busy.
- 300 to 19200 baud, with the Super Serial Card and the ports of the IIc and the IIgs.
- XMODEM, capture to a file, sending of text files, older lines, and printing of the screen.
- Four disk images: with and without Apple II DeskTop, 32 MB, 800K and 140K.
