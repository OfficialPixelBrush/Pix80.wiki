# Necessary Knowledge
You'll need to know the basics of reading & writing Z80 Assembly, and while there are lots of resources for Programming it online, I think the best way to learn it is by just playing around with it to see what everything does!
Here's the pages I reference the most.
- [Z80 instruction set-  ClrHome](https://clrhome.org/table/)
- [Z80 CPU User Manual](http://www.zilog.com/docs/z80/um0080.pdf)

Another useful skill would be ability to read Hexadecimal and Binary Values, but this isn't a necessity.

# Code Samples
### printLCD
A simple "Hello, world!" Program, perfect for testing the 20x4 Character LCD.

[Assembly File](https://github.com/OfficialPixelBrush/Pix80/blob/main/IO/printLCD.asm) - [Binary File](https://github.com/OfficialPixelBrush/Pix80/blob/main/IO/printLCD.BIN)

### REDPANDA
A simple Program that displays a spinning, monochrome Red Panda on the left side of the display, explaiming "Hello, world!"

[Assembly File](https://github.com/OfficialPixelBrush/Pix80/blob/main/MISC/REDPANDA.ASM) - [Binary File](https://github.com/OfficialPixelBrush/Pix80/blob/main/MISC/REDPANDA.BIN)

It utilizes the 20x4 Character LCD.

### 10PRINT
A version of the classic Commodore Basic Program `10 PRINT CHR$(205.5+RND(1)); : GOTO 10`, remade for the Pix80.

[Assembly File](https://github.com/OfficialPixelBrush/Pix80/blob/main/MISC/10PRINT.ASM) - [Binary File](https://github.com/OfficialPixelBrush/Pix80/blob/main/MISC/10PRINT.BIN)

It utilizes the 20x4 Character LCD.

# Memory
- [Memory Map](#memory-map)

### Memory Map
The Default Memory Map of the Pix80 is extremely simplistic, simply splitting the RAM and ROM space in half.

```text
 0x0000 - 0x7FFF 0x8000 - 0xFFFF
 _______________________________
|               |               |
|      ROM      |      RAM      |
|_______________|_______________|

```

### I/O
I/O is implemented using a simple, but efficient system, utilizing Address Pins A0-A3 to address I/O Devices, theoretically allowing up to 16 Devices.

A0 is used as a simple toggle. For instance, on the Character LCD it's used to switch between Instruction Mode and Data Mode.

A1-A3 actually switch between different Devices, on the Character LCD it is connected to the Enable Pin.
