# A2Term

A terminal program for the Apple II, to call bulletin boards with a Hayes modem as in the 1980s. It has windows, menus and a mouse, in the graphical style of the Apple II DeskTop. For the Apple IIe with 128K, the IIc and the IIgs.

![Connected to a bulletin board](docs/terminal.png)

Designed by José Ricci, Rotterdam, The Netherlands. Code written with Claude. A2Term is the sister of [A2Works](https://github.com/mac512cl/a2works) and [A2Basic](https://github.com/mac512cl/a2basic).

## Download

Every version is on the [Releases](../../releases) page, with what changed in it. Get the [latest one](../../releases/latest):

- `A2Term-X.Y-disks.zip`: the disk images, the guide and the manual.
- `A2Term-X.Y-Manual.pdf`: how to install and use A2Term.

## What it does

- **Phone book** with 12 bulletin boards, each with its own speed and format. Choose one on the start screen and A2Term dials.
- **Hayes modems:** dials with AT commands, reads the answer of the modem, and calls again when the line is busy. The commands can be changed, so modems that go through the Internet work in the same way.
- **Speeds** from 300 to 19200 baud, with XON/XOFF or RTS so that nothing is lost.
- **Screen** of 80 columns with ANSI and VT100 commands and the line drawings of the IBM PC, in a window or on the full screen with 24 rows. The last 102 lines that left the screen can be read again.
- **Files:** receives and sends with XMODEM (checksum, CRC, and 1K blocks when receiving), captures what comes to a text file, and sends text files as if they were typed.
- **Printing** of the screen on Epson and ImageWriter printers.

| Start screen | Modem and port | Older lines |
| --- | --- | --- |
| ![Start screen](docs/start-screen.png) | ![Modem and port](docs/port.png) | ![Older lines](docs/older-lines.png) |

## What you need

- An Apple IIe with 128K (extended 80-column card and double hi-res), an Apple IIc or an Apple IIgs.
- On a IIe, a Super Serial Card or a card that works like it. The IIc and the IIgs have their own ports.
- A modem that takes Hayes (AT) commands: an old one, or a modern one that connects to the Internet.
- An 800K drive, a hard disk, a card that holds disk images, or one 5.25-inch drive.
- A mouse is optional.

| Disk image | Contents |
| --- | --- |
| `A2Term-DeskTop-32MB.hdv` | Hard disk with Apple II DeskTop and A2Term |
| `A2Term-DeskTop-800K.po` | Apple II DeskTop and A2Term |
| `A2Term-800K.po` | Starts A2Term directly |
| `A2Term-140K.po` | Starts A2Term directly, for 5.25-inch drives |

## Status

This is the first version. It has been tested in emulators of the IIe (enhanced and not enhanced) and of the IIgs, with a simulated modem, and XMODEM against the program lrzsz. It has not yet been tested on a real Apple II, with a real modem, or on a IIc. Suggestions and error reports are welcome in [Issues](../../issues).

## More

- [GUIDE.md](GUIDE.md): short user guide.
- [CHANGELOG.md](CHANGELOG.md): what changed in every version.

## Terms of use

A2Term is free for personal use. Commercial use is not allowed. See [LICENSE.txt](LICENSE.txt).

The disk images also contain software by others, which these terms do not cover:

- The graphical toolkit and, on the disks with DeskTop in their name, the DeskTop programs, from the [Apple II DeskTop](https://github.com/a2stuff/a2d) project.
- ProDOS 8, which is based on Apple's ProDOS, and Apple's BASIC.SYSTEM 1.7.

Apple and Hayes are trademarks of their owners. A2Term is not related to them.
