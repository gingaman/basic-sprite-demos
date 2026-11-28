# Commodore 64 BASIC V2 sprite demos

A historical companion to the HTML5, Python, C and C++ sprite tutorials. Unlike Canvas or SDL, these examples use the Commodore 64 VIC-II hardware sprites directly.

The same robot artwork is reduced to four 24 x 21 monochrome sprite frames (63 bytes plus padding each). The listings load these into RAM at $3000 and set sprite pointers at $07F8. They assume the default VIC bank, default screen at $0400 and a normal freshly reset C64. Do not combine with a BASIC program extending into the sprite RAM.

- 01-animation.bas: one sprite, four frames, space pauses, N steps, +/- changes delay, Q quits.
- 02-movement.bas: four hardware sprites, joystick port 2 controls the first, the others bounce independently. The VIC-II sprite collision register at $D01E triggers a red border. Q quits.

Use a C64 emulator such as VICE or real hardware. Load the listings into a BASIC editor or convert with VICE petcat:

    petcat -w2 -o animation.prg -- 01-animation.bas
    petcat -w2 -o movement.prg -- 02-movement.bas

Then load the PRG and RUN. Keyboard case conventions depend on the emulator. Timing uses the BASIC TI jiffy clock, not a modern render loop. The collision register reports opaque-pixel collisions, unlike the bounding-box tests in the other versions. The C64's sprite hardware performs drawing while BASIC sets position and pointers.

These are original educational listings; not yet tested in an emulator or on hardware.
