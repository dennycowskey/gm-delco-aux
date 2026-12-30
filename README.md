# A 3.5 mm AUX input for my old GM Delco cassette radio

[Český návod s fotkami](CESKY.md) · GM/ELECLA 93425101 · 1996 Chevrolet Suburban (GMT400) · TDA7313D

I wanted to play music from a Carpuride screen and keep the original five-band EQ and cassette deck in the dash. The socket ended up on the back of the radio. From the driver's seat it still looks like this.

<img src="photos/front.webp" alt="GM cassette radio with five EQ sliders and the DNR button" width="510">

**What worked for me:** stereo audio from a W701 Plus over a homemade 3 m shielded cable. The trick was to feed the radio where it normally gets the amplified tape signal. This replaces the sound from the cassette. You can still use the tape selector, but you won't hear music recorded on the tape.

## Check your board first

Mine is the Mexican-market Suburban radio marked **GM/ELECLA 93425101**. Similar Delco faces can hide different boards. Look for the **TDA7313D** in the middle of the photo. The photo helps identify the chip. Don't copy the loose wires in the shot.

![TDA7313D in the middle of my radio board](photos/tda7313d.webp)

On mine the tape pair is **pin 13 (L3, left)** and **pin 9 (R3, right)**. [TDA7313 pinout, page 1, top view](https://www.ame.cz/TDA7313-a261375.pdf#page=1). Check the pin 1 mark and trace your tape circuit before cutting anything. The chip has three stereo inputs and the radio maker picks which one is tape.

Here are the exact solder pads on my board, marked **13 = left (L)** and **9 = right (R)**. They are connected to the chip inputs, so there is no need to solder directly onto its tiny legs.

<img src="photos/tda7313d-pins.jpg" alt="TDA7313D input solder pads marked 13 (left) and 9 (right)" width="500">

## What I soldered

I used two 47 kΩ resistors, two 10 kΩ resistors, two 10 µF / 50 V electrolytics, a stereo 3.5 mm panel jack, shielded cable and a scrap of perfboard about 30 mm square.

![Two identical attenuators with the positive capacitor leads towards the radio](wiring.svg)

1. Disconnect power before opening or soldering. Find the two traces from the tape preamp to the input pair. I desoldered the two original tape-path coupling capacitors, one for each channel, to disconnect the preamp outputs. Check continuity with the radio unpowered and use the pad on the chip side of each removed capacitor, leading to pin 13 or 9. I soldered small header pins into those pads so I could unplug the AUX board later. Don't mix the two sources together or feed the tape head.
2. On the jack, tip is left, ring is right and sleeve is signal ground. Check the lugs with a plug and meter. Both sleeve labels in the drawing mean the same connection. Use the radio's verified audio ground. Never use a speaker minus terminal.
3. For each channel, run the jack signal through 47 kΩ. From that junction run 10 kΩ to ground and a 10 µF capacitor to the matching radio input. **The capacitor's positive lead faces the radio.** I measured about 4.3 V DC on those inputs in both FM and TAPE. Keep that voltage out of the player.
4. With the little board disconnected from the player and radio, expect about 57 kΩ from each jack channel to sleeve. Check for shorts. Before drilling, take the metal panel away from the electronics, clear out the chips and check the plug will fit behind the dash. Insulate and secure the board.

<img src="photos/jack.webp" alt="Finished rear AUX jack with the 3.5 mm label" width="460">

Here are the two header pins after soldering. The new AUX board feeds them through its own coupling capacitors. I used a separate wire for the verified signal ground.

<img src="photos/tda7313d-headers.jpg" alt="Two header pins soldered into the original capacitor pads for detachable AUX leads" width="500">

## The little board that stopped the distortion

Turning up my phone used to make the music sound like a blown speaker. The two resistors on each side bring the signal down to about 18% before the radio loads it. The capacitors keep the radio’s DC bias off the jack.

Here’s the little board I actually soldered. Nothing fancy: four resistors, two capacitors and two pin headers on a scrap of perfboard.

<img src="photos/aux-perfboard.jpg" alt="The finished DIY AUX attenuator board with four resistors, two electrolytic capacitors and pin headers" width="510">

![Perfboard layout, top and mirrored underside](perfboard-en.svg)

I used perfboard with a separate copper pad at each hole. Flip it like a page, keeping row 10 at the top. The cap leads are close together, so here’s my cheat sheet.

| Channel | 47 kΩ | 10 kΩ | Capacitor − / + | Insulated links |
|---|---|---|---|---|
| Left | B09–E09 | B07–E07 | G09 / H09 | A08–B09, E07–E09–G09, H09–J08 |
| Right | B05–E05 | B03–E03 | G05 / H05 | A07–B05, E03–E05–G05, H05–J07 |

Join A06, B07, B03 and J06 to the same ground. I ran the common wire along row 01. A wire passing over a pad doesn't connect to it.

## What came off the cassette deck

![Small TOM-1 board on the side of the cassette mechanism](photos/tape-board.webp)

This is the little side board I desoldered from the deck wiring. Take a photo and label the wires before you start. Keep the two wires for the tape switch shown below. Leave the TDA7313D on the main board.

## How to select AUX

![Original cassette detect switch on its metal bracket](photos/tape-switch.webp)

**Original cassette switch.** I kept this little switch so a cassette can select AUX. Closing it brings up TAPE and I hear the player. Opening it takes me back to FM. Check that you can get the tape back out with the motor disconnected before pushing it all the way in.

**Optional button.** If your switch is a simple maintained contact, a latching pushbutton can take its place. With power off, check which pair closes on insertion and opens on eject. Reproduce that contact only, with no external voltage. If the deck also needs movement pulses, this alone may not work. I haven't built the button version.

## First listen

Start with the player and radio turned down. Select TAPE, play a left/right test and bring the level up slowly. The first version with only series resistors still sounded rough when I turned my phone up. Adding the 10 kΩ resistors made the biggest difference. If loud tracks break up, back off the player first.

The finished radio plays through the rear jack. I tested it with a Carpuride W701 Plus and a 3 m stereo cable. I still need to check for engine noise in the truck. If you've done this on another radio, please share the number on the case, a clear board photo and which input pair worked for you.
