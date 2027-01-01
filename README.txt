IVY GLOW
========

Version 4.2.0

New in 4.2: music in the colors of your screen. With the preset Sound Mountains
or the Equalizer, the lights move with bass and treble as before and take
their colors from Screen Ambience.

New in 4.1: IVY Touch, your Android phone in a window on the PC, over Wi-Fi.
It uses scrcpy, which it gets from its makers on your click.

New in 4.0: a new window with 34 themes, zoom, search, and parts you can pull
to the size you like.

New in 3.6: IVY Gear, the mouse can take the colors of the PC lights.

New in 3.5: IVY Halo, the LED strip in the room, from the PC (Bluetooth).

New in 3.3: Spin, one light in your color turning in every fan.

The whole IVY Toolbox is included, so this version also has IVY Light, Side
Monitors and IVY Frost.


WHAT IT IS
----------

The RGB lights inside the PC, in step with the light strip and the screen.
It takes the place of SignalRGB and uses far less processor and memory.

  - fans, cooler, graphics card, mainboard and memory in one picture, where
    you pick one part or all of them
  - the light effects of IVY Light, running across the PC and the strip as one
  - the colors of your screen, as a soft picture, one color, or carried on
    from the left or right side
  - processor and graphics card load and temperature, one color per part
  - Alt+C: the screen's colors on the strip, the PC and the side monitors

IVY Glow is a part of IVY Toolbox. The apps are one program with one
home screen. This project has the whole program, so it can be built and
installed on its own.


WHAT YOU NEED FIRST
-------------------

  - Windows 11 (that is what it was made and tested on)
  - a Gigabyte mainboard with RGB Fusion 2 (USB 048D:5702). Fans, strips,
    cooler and graphics card lights are driven through its ARGB headers.
  - memory lights (optional): the free PawnIO driver from pawnio.eu and two
    sticks of one known kind; anything else is left alone


HOW TO INSTALL
--------------

  1. On GitHub, open this project, click "Releases" on the right and
     download the .zip file of the newest version.
  2. Unzip it into a folder where it can stay, for example
     Documents\IVY Toolbox. Keep all the files together.
  3. Open "IVY Toolbox.exe". Windows may warn about an unknown program,
     because it is home-made and not signed.
  4. Close SignalRGB and other lighting programs. Two programs cannot drive
     the same lights. Then pick IVY Glow on the home screen.

Your settings are kept in the folder app\data (in the zip: data), next to
the program.


HOW TO USE IT
-------------

  Click a part in the picture to change just that one, or "Everything".
  "Strip and PC as one" makes the PC follow the light strip.
  If a color looks wrong, change "Color order" at the bottom.
  For the memory lights, install PawnIO, then press "Allow" under
  "RAM lights". Windows asks for permission once.


UPDATE
------

Close the program (right-click its icon next to the clock, then quit).
Copy the new files over the old ones, but keep your "data" folder.


REMOVE
------

Switch off "start with Windows" in the program. If you set the memory lights
or let it read the CPU temperature, press "Stop controlling the RAM" and
"Stop reading the temperature" first: that removes the two helpers. Then
close the program and delete its folder.


WHAT IS IN THIS PROJECT
-----------------------

  The files that belong to IVY Glow itself:
    src\glow.rs                  the parts and their colors
    src\fusion.rs                talks to the mainboard
    src\ram.rs                   the memory lights
    src\bin\ivy_ram.rs           the helper that may reach the memory
  The rest is shared by all the apps. TECHNICAL.md has the details.

  To build it yourself: install Rust (https://rustup.rs), then run
      cargo build --release --bin ivy_light --bin ivy_heat --bin ivy_ram
  and copy target\release\ivy_light.exe to app\IVY Toolbox.exe and
  target\release\ivy_heat.exe to app\IVY Light Temperature.exe and
  target\release\ivy_ram.exe to app\IVY Glow Memory.exe.

  The memory helper contains PawnIO's SmbusPIIX4 module by namazso (LGPL 2.1,
  source: github.com/namazso/PawnIO.Modules). Its license is in
  assets\SmbusPIIX4.COPYING.
