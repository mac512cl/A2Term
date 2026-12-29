# A2Term 1.2: User Guide

Designed by José Ricci. Rotterdam, The Netherlands, December 29, 2026.
Code written with Claude.

This is a short guide. The complete manual, `A2Term-1.2-Manual.pdf`, comes with
the disk images. OA is the Open Apple key (Command on a IIgs).

## Installation

Choose the disk image that suits your machine. They are in ProDOS block order.

| Image | When to use it |
|---|---|
| `A2Term-DeskTop-32MB.hdv` | Emulators, and devices that work as a hard disk |
| `A2Term-DeskTop-800K.po` | 3.5-inch drives, with Apple II DeskTop |
| `A2Term-800K.po` | 3.5-inch drives, to start straight in A2Term |
| `A2Term-140K.po` | 5.25-inch drives |

- **A hard disk you already have:** copy the file A2TERM.SYSTEM and the folder A2TERM to the same folder.
- Leave the disk in the drive and do not write-protect it: A2Term reads parts of itself from it and keeps the phone book there.
- A2Term uses the memory of the /RAM disk. It warns you before it starts if /RAM holds files.

## The modem

1. Connect the modem to the serial port: slot 2 is usual on a IIe, and the modem port on a IIc or IIgs.
2. On a Super Serial Card, set the jumper block to MODEM, and switch SW2-6 to on (interrupts). Without interrupts, use 1200 baud or less.
3. Choose Setup > Modem and Port (OA-P): the slot, the speed of the modem, and 8N1.
4. Choose Terminal on the start screen (OA-O), type AT and press Return. The modem should answer OK.

## The Uthernet II

With this network card no modem is needed.

1. Connect the card to your router. If it does not give out addresses (DHCP), set one in Setup > Network. In an emulator, leave that empty; if it does not find names, A2Term asks the public server Quad9 (9.9.9.9), or the DNS that you set there.
2. Choose Setup > Modem and Port (OA-P), and the slot of the card. The start screen then says Uthernet II.
3. The number is the name or the address, and the port after a colon: `bbs.example.com:6502`. Without a port it is 23.

## The FujiNet

A FujiNet on a SmartPort (IIc, IIgs, or a SmartPort card in a IIe) works too, without a modem.

1. Give the FujiNet your Wi-Fi network with its own program, CONFIG.
2. Choose Setup > Modem and Port (OA-P), and the slot of the SmartPort: 5 on a IIc and a IIgs, often 5 or 7 on a IIe, and 7 in the emulator FujiNet Go. The start screen then says FujiNet.
3. The number is written as for the Uthernet II. While the FujiNet calls, the Apple II waits for some seconds.

## Calling

1. Choose Phone Book (OA-B), mark a free line and press E. Fill in the name and the number, and choose OK.
2. Back on the start screen, choose the name and press Return, or click it.
3. When you are done, leave the bulletin board with its own command, or choose Phone > Hang Up (OA-H).

OA-N dials a number that is not in the book.

## Keys

Menus open with Escape and the arrows, or with the mouse. OA-? shows the keys.

| Key | What it does | Key | What it does |
|---|---|---|---|
| OA-O | Open the terminal | OA-F | Full screen, and back |
| OA-B | Phone book | OA-Up, OA-Down | Older lines |
| OA-N | Dial a number | OA-E | Send Escape |
| OA-H | Hang up | OA-L | Clear the screen |
| OA-R | Receive a file | OA-D | Start screen, without hanging up |
| OA-S | Send a file | OA-P | Modem and Port |
| OA-K | Start or end the capture | OA-M | Send the setup of the modem |
| OA-T | Send a text file | OA-Q | Quit |

On the full screen, the key Escape goes to the other side.

## The screen

Choose in Setup > Terminal, or for each number of the phone book:

- **ANSI, VT100:** for most bulletin boards.
- **ProTERM Special:** for bulletin boards of the Apple II with screens for ProTERM, with MouseText and sounds.
- **Plain text:** no commands are followed.

## Files

- **Receive:** ask the bulletin board to send with ZMODEM, or with XMODEM if it has no ZMODEM. With ZMODEM the dialog opens by itself, and SAME.NAME keeps the names. With XMODEM press OA-R when it says that it is ready, and choose the kind of file and the name.
- **Send:** tell the bulletin board that you will send with ZMODEM or XMODEM, press OA-S, and choose the same and the file.
- **Capture** (OA-K) keeps what comes in a text file until you press OA-K again.
- Both need the format 8N1. With XMODEM, files get some extra bytes at the end, up to a full block: that is how it works.

## Problems

| What you see | What to do |
|---|---|
| No port in the slot | Choose the slot in Setup > Modem and Port |
| Nothing comes back after AT | Check the cable, the speed and, on a Super Serial Card, the jumper block |
| No answer from the network | Check the cable and the router (DHCP), or set an address in Setup > Network |
| There is no computer with that name | Check the name, set another DNS in Setup > Network, or try an address with numbers |
| No answer. Is the name right? | With a FujiNet: check the name and the port |
| Strange characters | Other speed, or 7E1 instead of 8N1 |
| Everything you type appears twice | Turn off Show what I type |
| You do not see what you type | Turn on Show what I type |
| Letters are missing | Use XON/XOFF or RTS, a lower speed, and SW2-6 on |
| All text on one line | Setup > Terminal, Next line after each Return that comes |

## Terms of use

A2Term is free for personal use. See `LICENSE.txt`.
