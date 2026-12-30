<p align="center">
  <img src="assets/hero.svg" width="100%" alt="hudshift: eight shift lights over a rev band, running through the gears. Looks factory. Isn't.">
</p>

<p align="center">
  <b>OEM+ shift lights for the head-up display your BMW already has.</b><br>
  In the style of the M3 and M4. Drawn by the car's own HUD. No extra hardware.
</p>

<p align="center">
  <a href="#will-it-fit">Will it fit?</a> &nbsp;·&nbsp;
  <a href="#make-it-yours">Make it yours</a> &nbsp;·&nbsp;
  <a href="#data-sheet">Data sheet</a> &nbsp;·&nbsp;
  <a href="docs/add-your-car.md"><b>Add your car</b></a> &nbsp;·&nbsp;
  <a href="#get-it">Get it</a>
</p>

<br>

<p align="center">
  <img src="assets/live.webp" width="100%" alt="Video through the windshield: the engine revs up, the amber fields fill, then the whole display turns red"><br>
  <sub>Not a render. Filmed through the windshield of a 340i, revving at a standstill. The shift point is turned down to 3,000 rpm, out of respect for the neighbours.<br>The phone makes the red look orange. Your eyes won't.</sub>
</p>

## Your passenger won't notice. That's the compliment.

OEM+ means the upgrade looks as if it left the factory with the car. That is the whole idea.

| OEM+ | What that means here |
|:--|:--|
| **One look, done properly** | Eight fields, a rev band and your gear, with the proportions, colours and manners of the M3 and M4. |
| **There when you drive, gone when you don't** | Sport brings it up. In Comfort your HUD stays exactly as BMW left it. |
| **Your car comes first** | A call, the station list, an open door, a turn arrow: hudshift clears the glass and comes back when they are done. |
| **Extras stay in the drawer** | Oil temperature and a G meter are next in line. Both stay off until you want them. |

## Anatomy

<p align="center">
  <img src="assets/anatomy.svg" width="100%" alt="Drawing of the display: six amber fields, 250 rpm each; red at the shift point, loaded in advance; engine speed in steps of 100 rpm; a shift point for every gear">
</p>

| <img src="assets/state-1.svg" width="100%" alt="Comfort: only the speed"> | <img src="assets/state-2.svg" width="100%" alt="Sport: amber fields build up"> | <img src="assets/state-3.svg" width="100%" alt="Shift: everything is red"> | <img src="assets/state-4.svg" width="100%" alt="Late: it blinks"> |
|:--|:--|:--|:--|
| Nothing to see. As it should be. | Amber counts you in. | All red. Pull the paddle. | 200 rpm past it, it blinks. |

## Make it yours

All of this sits in the iDrive menu, and none of it needs your attention: every setting has a default that just works.

### Two ways to say "shift"

| <img src="assets/live-all-red.webp" width="400" alt="Video: the whole display turns red"> | <img src="assets/live-red-fields.webp" width="400" alt="Video: the two red fields light up, the band keeps its colours"> |
|:--|:--|
| **Everything red.** The default. You catch it from the corner of your eye. From 200 rpm past the shift point it blinks. | **Red fields only,** the way of the M3. The band keeps its colours, and the display flashes red just below the rev limiter. |

### Something next to the gear

There is room for one extra on each side of the gear. Both sides stay empty until you fill them. **Coming next:** they are built and run in the simulator, their first drive is still ahead.

| <img src="assets/extra-oil.svg" width="400" alt="Oil temperature to the left of the gear"> | <img src="assets/extra-g.svg" width="400" alt="G meter to the right of the gear"> |
|:--|:--|
| **Oil temperature.** Blue below 80 °C, amber above 118 °C, red from 130 °C. If the coolant reaches 120 °C, its temperature takes over, in red. | **G meter.** The ring marks 0.8 g. The dot turns amber there and red at 1 g. After a corner its peak stays for three seconds. |

### Every setting

| Setting | Choices | Default |
|:--|:--|:--|
| Shift point | 3,000 rpm up to 100 below the limiter, in steps of 100 | your car's own |
| Signal | everything red, red fields only | everything red |
| Drive modes | ECO PRO, COMFORT, SPORT, SPORT+, TRACTION, DSC off | SPORT, SPORT+, TRACTION, DSC off |
| Left of the gear | nothing, oil temperature, G meter | nothing |
| Right of the gear | nothing, oil temperature, G meter | nothing |

### For tinkerers

The menu moves all gears together. For everyone who wants more, the first release brings `hudshift.env`, a small text file on the head unit. Every number of your car can be changed there, gear by gear, without building anything:

```sh
# Only the lines you want to change. The rest comes from your car's entry.
LIGHTS_2=4800,6300     # second gear: first amber, red
LIGHTS_3=5000,6500
OIL=40:3500,60:5000    # below 40 °C no later than 3,500 rpm, below 60 °C no later than 5,000
```

A line that makes no sense is ignored and named in the log, so a typo never leaves you without shift lights.

## Data sheet

| Item | Value |
|:--|--:|
| Shift lights | 6 amber, 2 red |
| Shift point | per gear, yours to move from 3,000 to 6,900 rpm |
| Red signal | loaded in advance, one switch at the shift point |
| Looks ahead | 110 ms |
| Red on the glass | 53 ms early to 13 ms late (three throttle blips, measured on the clips above) |
| Warning | blinks at 5 Hz, from 200 rpm past the shift point |
| Cold oil | lights come earlier until 80 °C |
| Extra hardware | none |

## One entry, a whole family of cars

```cpp
"B58B30M0, 8HP50", 7000,                                  // engine and gearbox, rev limiter
{0, 5000, 3200, 2143, 1720, 1314, 1000, 822, 640},        // gear ratios
{{4900, 6400}, {4300, 5800}, {4900, 6400}, {4900, 6400}, ...},   // first amber, red
{{40, 4000}, {50, 4500}, {60, 5000}, {70, 5500}, {80, 6000}}   // cold oil: rpm limits
```

Shift points belong to an engine and its gearbox, not to a badge. These are computed for the stock engine, from BMW's own figures. So one entry fits every car that shares them:

| Engine and gearbox | Cars |
|:--|:--|
| B58B30M0 with the 8-speed automatic (8HP50) | 340i and 440i of the F3x generation |

The M140i and M240i share engine and gearbox too. They fit if they have the display. The newer M340i and M440i do not, they have other ratios and another display.

Yours isn't here yet? [The guide](docs/add-your-car.md) explains every number, no C++ needed.

## Will it fit?

| You need | Which one |
|:--|:--|
| Head-up display | from the factory, with the 6WA instrument cluster |
| Head unit | NBT Evo with iDrive 6 |
| Gearbox | the 8-speed automatic. Manual and dual clutch are untested |

So far it has been driven in exactly one car, an F30 340i. If yours is the second, [I'd love to hear from you](https://github.com/sabifa/hudshift/issues).

## Where it stands

| Status | What |
|:--|:--|
| **Works in the car** | the band and the lights, both signals, blinking, shift point and drive modes in the menu, making room for the car's own messages |
| **Next in the car** | oil temperature and G meter, the earlier lights with cold oil, turn arrows side by side with the released NBT-AAD |
| **With the first release** | the code, your car from a list, `hudshift.env`, installation by your AI agent |

## Get it

Not released yet. hudshift is at home in one car, and the code moves here once it has proven itself on the road. **Watch this repository** to hear about the first version.

There won't be an installer to download. You will hand [one sentence](docs/install.md) to your AI agent, and it does the rest: it checks your car, shows you hudshift in your own windshield before anything is installed, and asks before it changes a file. It also takes hudshift out again. Prefer to type? The same page works by hand.

## Licence and thanks

[PolyForm Noncommercial 1.0.0](LICENSE.md): use it, change it, share it. Don't sell it. Want to help? [Start here](CONTRIBUTING.md). Built on [NBT-AAD](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto), which showed how to talk to this display.

<sub>A private hobby project, not affiliated with or endorsed by BMW. BMW, M3 and M4 are trademarks of BMW AG and are named here only to say what this fits and what it is modelled on. You drive, you are responsible.</sub>
