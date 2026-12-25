# 24 V addressable LED strip controller

**English** · [Polski](README.pl.md)

A small ESP32-C3 board and a 3D printed box that run a 24 V addressable RGBW strip over Wi-Fi with [WLED](https://kno.wled.ge/). Works with Home Assistant.

![Open box](images/box-open.png)

- **Board:** 79 × 25 mm, two layers, through-hole parts only, so it is easy to solder by hand
- **Box:** 248 × 69 × 24 mm, 272 mm with the ears. The board, fuse holders and connectors click in without screws
- **Power:** 24 V only, three fuses, two feeds for up to about 10 m of 15 W/m strip

> [!WARNING]
> **This is version 1 and nobody has built or printed it yet.** The board passes KiCad's checks and the box has been checked on a computer only. Print the clip test first, and test the board in the order given below.
>
> **The box is for 24 V DC only.** Mains wiring to the power supply is a job for a qualified electrician.

## Files

| What | Where |
|---|---|
| Board, ready to order | [gerber.zip](hardware/pcb/fab/gerber.zip) |
| Board, KiCad project | [hardware/pcb](hardware/pcb) |
| Board, for etching at home (print at 100%) | [etching-1to1.pdf](hardware/pcb/fab/etching-1to1.pdf) |
| Box, to print | [hardware/enclosure/print](hardware/enclosure/print) |
| Box, source | [hardware/enclosure/source](hardware/enclosure/source) |
| Parts list | [BOM.csv](BOM.csv) |
| Drawings | [English](docs/en), [Polish](docs/pl) |
| Interactive 3D models | [viewer](viewer): download the folder and open `box.html` or `board.html` (needs internet) |

## How it is connected

![Wiring](docs/en/wiring.png)

The strip's +24 V does not pass through the board. The board only makes 5 V for itself and sends data.

![Schematic](docs/en/schematic.png)

## 1. Order the board

Upload `gerber.zip` to a board maker: 2 layers, 1.6 mm, 1 oz copper, any colour. No assembly and no stencil needed. For home etching use the PDF; without plated holes, solder the parts on every side where a track meets them.

## 2. Solder

![Parts](docs/en/board-parts.png)

Start with the lowest parts: R1, diodes, the U2 socket, C2, then C1, PS1, terminals and the ESP32.

- Diode stripe at the letter **K**, C1's longer leg at **+**, U2's notch towards the ESP32
- PS1 pin 1 on the D1 side, the ESP32's USB socket facing off the board
- Check that your ESP32-C3 SuperMini has two rows of 8 pins **15.24 mm** apart, with the 5V pin at the 5V label

Two words on the board are Polish: **DANE** means DATA, **ANTENA** means antenna.

## 3. Print the box

1. Print `clip-test` first and try your fuse holder and connectors in it. Their sizes vary between makers.
2. Print `base` and `lid`: 4 walls, 100% infill, no supports. The base lies diagonally on a 256 mm or larger bed. The lid prints with its lettering face down.
3. Use flame-retardant PETG (UL94 V-0). Ordinary PLA softens in the heat.

![Closed box](images/box-closed.png)

## 4. Test the board, then assemble

1. Leave out the ESP32 and the strip. Feed 24 V through the 1 A fuse and measure between **5V** and **G** at the ESP32's place: about 4.7–5 V. Anything else: switch off and look for a mistake.
2. Switch off and fit the ESP32.
3. Slide the board's back edge under the hooks, then press the front edge down. Press in the connectors and fuse holders.
4. Run the wires as in the drawing and secure every cable with a tie.
5. **Measure + and − at outputs 1 and 2 before you connect the strip.**

![Inside](images/box-inside.png)

## 5. Set up WLED

1. **Disconnect 24 V**, plug in USB and install WLED from [install.wled.me](https://install.wled.me).
2. LED type **SK6812/WS2814 RGBW**, data **GPIO 4**. Button (optional): **GPIO 3**.
3. On 24 V strips one pixel usually controls several LEDs. Enter the number of pixels, not LEDs.
4. If colours are swapped, change the colour order.
5. Set the current limit to about 6000 mA. It is only an estimate; the fuses are the real protection.
6. Use segments to control parts of the strip separately, also from Home Assistant.

## Safety

- Fuses 5 A, 5 A and 1 A. Never fit larger ones.
- Never join mains N with the 24 V negative.
- Mount the strip on an aluminium profile and keep the power supply uncovered and reachable.
- Do not use USB and 24 V at the same time.

## License

[CC BY-NC-SA 4.0](LICENSE.md). You may print, build and change this project. If you share it or your own version, credit **Bartosz Rożek** as the original author and keep the same license. Selling the original or a changed version is not allowed.

Made by Bartosz Rożek, with help from Claude (AI).
