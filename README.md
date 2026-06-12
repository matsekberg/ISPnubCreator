ISPnubCreator
=============

Creates a hex file for [ISPnub](http://www.fischl.de/ispnub/) from a given programming instruction script.
ISPnubCreator is written in Java.

ISPnub is a standalone AVR programmer module based on ATmega1284p. Once programmed with a generated hex file,
it can program target microcontrollers via SPI without a PC.


Requirements
------------

- Java Runtime Environment (JRE) 8 or later
- [Apache Ant](https://ant.apache.org/) (for building from source)


Build
-----

Use Ant to build the JAR from source:

```
ant jar
```

This produces `ISPnubCreator.jar` in the project directory.


Usage
-----

```
java -jar ISPnubCreator.jar <scriptfile> [outfile]
```

- `<scriptfile>` — path to your `.ispnub` programming instruction script (required)
- `[outfile]` — name of the generated hex file (optional, defaults to `ispnub.hex`)

After generating the hex file, flash it into the ISPnub module using avrdude:

```
avrdude -c YOURPROGRAMMER -p atmega1284p -U hfuse:w:0xD9:m -U lfuse:w:0xE2:m -U flash:w:ispnub.hex -U lock:w:0x3C:m
```


Script Language
---------------

The programming instruction script is a plain text file. Each line contains one command.
Comments start with `;` and can appear anywhere on a line.

### Commands

| Command | Syntax | Description |
|---------|--------|-------------|
| `CONNECT` | `CONNECT <sck_hz>` | Connect via SPI with the given SCK frequency (Hz). Rounded to the nearest supported value. |
| `DISCONNECT` | `DISCONNECT` | Disconnect SPI. |
| `SPIWRITE` | `SPIWRITE <b0>, <b1>, <b2>, <b3>` | Send a 4-byte SPI command to the target. |
| `SPIVERIFY` | `SPIVERIFY <b0>, <b1>, <b2>, <b3>, <expected>` | Send a 4-byte SPI command and verify that the response byte matches `<expected>`. |
| `FLASH` | `FLASH <hexfile>, <startaddr>, <pagesize>` | Write a hex file to the target's flash memory. |
| `EEPROM` | `EEPROM <hexfile>, <startaddr>, <pagesize>` | Write a hex file to the target's EEPROM. |
| `WAIT` | `WAIT <n>` | Wait `n × 10 ms`. |
| `DECCOUNTER` | `DECCOUNTER <n>` | Set the programming cycle counter to `n`. Each programming run decrements it. |
| `END` | `END` | Mark the end of the script. |

**Supported SCK frequencies:** 62500, 125000, 250000, 500000, 1000000, 2000000, 4000000 Hz

Numeric values can be written in decimal (e.g. `2000000`) or hexadecimal (e.g. `0x1E`).


### Example Script

Programs an ATmega8 from `../test/main.hex`:

```
CONNECT 2000000                           ; connect with SCK = 2 MHz
SPIVERIFY 0x30, 0x00, 0x00, 0x00, 0x1E   ; check signature byte 0x00 (0x1E = Atmel)
SPIVERIFY 0x30, 0x00, 0x01, 0x00, 0x93   ; check signature byte 0x01 (0x93 = 8KB flash)
SPIVERIFY 0x30, 0x00, 0x02, 0x00, 0x07   ; check signature byte 0x02 (0x07 = ATmega8)
SPIWRITE  0xAC, 0x80, 0x00, 0x00         ; chip erase
WAIT 2                                    ; wait 20 ms
FLASH ../test/main.hex, 0, 64            ; flash hex file, start address 0, page size 64 words
DISCONNECT                                ; disconnect SPI
DECCOUNTER 10                             ; allow 10 programming cycles
END
```

Generate the ISPnub hex file:

```
java -jar ISPnubCreator.jar test.ispnub ispnub.hex
```


License
-------

ISPnubCreator, creator for ISPnub hex files

Copyright (C) 2013  Thomas Fischl (http://www.fischl.de)

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
