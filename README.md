<p align="center">
  <img src="assets/hero.svg" width="100%" alt="hudshift, OEM+ shift lights: eight lights over a rev band, running through the gears">
</p>

<p align="center">
  <b>M3/M4 style shift lights for BMW's factory head-up display</b><br>
  hudshift runs on the head unit (NBT Evo) and draws on the HUD the car already has. No extra hardware is needed.
</p>

<p align="center">
  <a href="#supported-cars">Supported cars</a> &nbsp;·&nbsp;
  <a href="#settings">Settings</a> &nbsp;·&nbsp;
  <a href="#data-sheet">Data sheet</a> &nbsp;·&nbsp;
  <a href="#status">Status</a> &nbsp;·&nbsp;
  <a href="docs/add-your-car.md">Add your car</a>
</p>

<br>

<p align="center">
  <img src="assets/live.webp" width="100%" alt="Video through the windshield: the engine revs up, the amber fields fill, then the whole display turns red"><br>
  <sub>Filmed through the windshield of a parked 340i, with the shift point set to 3,000 rpm.</sub>
</p>

## About

hudshift adds the shift lights of the M3 and M4 to the factory head-up display. The goal is an OEM+ look, as if they came with the car. There is only one design, closely modelled on the one in the M cars.

- It only shows up in the drive modes you choose, by default in Sport and above. In Comfort the HUD looks the way BMW made it.
- BMW's own messages have priority. If a call, the station list, a door warning or a turn arrow comes up, hudshift disappears and returns afterwards.
- Extras like the oil temperature are off by default.

## The display

<p align="center">
  <img src="assets/anatomy.svg" width="100%" alt="Drawing of the display: six amber fields, 250 rpm each; red at the shift point, loaded in advance; engine speed in steps of 100 rpm; a shift point for every gear">
</p>

| <img src="assets/state-1.svg" width="100%" alt="Comfort: only the speed"> | <img src="assets/state-2.svg" width="100%" alt="Sport: amber fields build up"> | <img src="assets/state-3.svg" width="100%" alt="Shift: everything is red"> | <img src="assets/state-4.svg" width="100%" alt="Late: it blinks"> |
|:--|:--|:--|:--|
| In Comfort hudshift is off | In Sport the amber fields fill up towards the shift point | At the shift point everything turns red | 200 rpm above the shift point it starts to blink |

## Settings

Everything is set in the iDrive menu.

| Setting | Choices | Default |
|:--|:--|:--|
| Shift point | 3,000 rpm up to 100 below the limiter, in steps of 100 | depends on the car |
| Signal | everything red, red fields only | everything red |
| Drive modes | ECO PRO, COMFORT, SPORT, SPORT+, TRACTION, DSC off | SPORT, SPORT+, TRACTION, DSC off |
| Left of the gear | nothing, oil temperature, G meter | nothing |
| Right of the gear | nothing, oil temperature, G meter | nothing |

### Shift signal

<table>
<tr><td width="50%"><img src="assets/live-all-red.webp" width="100%" alt="Video: the whole display turns red"></td><td width="50%"><img src="assets/live-red-fields.webp" width="100%" alt="Video: the two red fields light up, the band keeps its colours"></td></tr>
<tr><td><b>Everything red</b> (default). You notice it without looking straight at it.</td><td><b>Red fields only</b>, like in the M3. The band keeps its colours, and just below the limiter the whole display flashes red.</td></tr>
</table>

### Next to the gear

There is space for one extra on each side of the gear. Both extras work in the simulator but have not been tested in a car yet.

<table>
<tr><td width="50%"><img src="assets/extra-oil.svg" width="100%" alt="Oil temperature to the left of the gear"></td><td width="50%"><img src="assets/extra-g.svg" width="100%" alt="G meter to the right of the gear"></td></tr>
<tr><td><b>Oil temperature.</b> Blue below 80 °C, amber above 118 °C, red from 130 °C. If the coolant reaches 120 °C, it shows the coolant instead.</td><td><b>G meter.</b> The ring is at 0.8 g. The dot turns amber there and red at 1 g. The peak of a corner stays visible for three seconds.</td></tr>
</table>

### Single gears

The shift point in the menu moves all gears by the same amount. If you want to change single gears, the first release will read a text file on the head unit called `hudshift.env`:

```sh
# Only the lines you want to change. The rest comes from the entry of your car.
LIGHTS_2=4800,6300     # second gear: first amber, red
LIGHTS_3=5000,6500
OIL=40:3500,60:5000    # below 40 °C no later than 3,500 rpm, below 60 °C no later than 5,000
```

Lines that make no sense are skipped and listed in the log.

## Data sheet

| Item | Value |
|:--|:--|
| Shift lights | 6 amber, 2 red |
| Shift point | one for each gear, adjustable from 3,000 to 6,900 rpm |
| Red signal | loaded before it is needed, so it only has to be switched on |
| Prediction | 110 ms ahead, to make up for the delay of the display |
| Measured | red came between 53 ms early and 13 ms late, in the three throttle blips of the clips above |
| Blinking | 5 Hz, from 200 rpm above the shift point |
| Cold oil | the lights come earlier below 80 °C |

## Supported cars

You need the factory head-up display with the 6WA instrument cluster, an NBT Evo head unit with iDrive 6, and the 8-speed automatic. Manual and dual clutch gearboxes are untested.

| Engine and gearbox | Cars |
|:--|:--|
| B58B30M0 with the 8-speed automatic (8HP50) | 340i and 440i of the F3x generation |

The M140i and M240i have the same engine and gearbox, so it should work there too if the car has the HUD. The newer M340i and M440i have other gear ratios and a different display.

So far hudshift has only been tested in one car, an F30 340i. Reports about other cars are welcome, please [open an issue](https://github.com/sabifa/hudshift/issues).

A car is described by a short entry with its limiter, gear ratios, lights per gear and limits for cold oil. The shift points are calculated from BMW's power figures:

```cpp
"B58B30M0, 8HP50", 7000,                                  // engine and gearbox, rev limiter
{0, 5000, 3200, 2143, 1720, 1314, 1000, 822, 640},        // gear ratios
{{4900, 6400}, {4300, 5800}, {4900, 6400}, {4900, 6400}, ...},   // first amber, red
{{40, 4000}, {50, 4500}, {60, 5000}, {70, 5500}, {80, 6000}}   // cold oil: rpm limits
```

If your car is missing, [this guide](docs/add-your-car.md) explains how to add it. You don't need to know C++ for that.

## Status

There is no release yet. The code will be published here after more testing in the car. Watch the repository to be notified of the first release.

| Status | What |
|:--|:--|
| Working in the car | the band and the lights, both signals, blinking, shift point and drive modes in the menu, giving way to BMW's own messages |
| Not tested in the car yet | oil temperature and G meter, earlier lights with cold oil, turn arrows together with the regular NBT-AAD release |
| Planned for the first release | the code, a list to choose your car from, `hudshift.env`, installation instructions |

There will be no installer. The first release comes with [instructions](docs/install.md) that an AI agent such as Claude Code or Codex can follow on a laptop. They can also be followed by hand.

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE.md). You can use, change and share hudshift, but not sell it. If you want to contribute, please read [CONTRIBUTING.md](CONTRIBUTING.md).

The access to the head-up display is based on [NBT-AAD](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto).

<sub>This is a private hobby project and not affiliated with BMW. BMW, M3 and M4 are trademarks of BMW AG. Use it at your own risk.</sub>
