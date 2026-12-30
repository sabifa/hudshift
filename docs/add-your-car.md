# Add your car

> [!NOTE]
> The code is not here yet, so there is no file to edit. This page shows how it will work. Got your numbers ready? [Open an issue](https://github.com/sabifa/hudshift/issues), and they go in with the first release.

An entry stands for **an engine and its gearbox**, not for a model. It is a few lines in one file, `cars.hpp`. You need the numbers, not C++.

**Look there first.** If your engine and gearbox are already in the list, your car is supported. Then a pull request that adds its name is all it takes.

## This is a whole entry

```cpp
{
    "B58B30M0, 8HP50",                                      // 1  name
    7000,                                                   // 2  rev limiter
    {0, 5000, 3200, 2143, 1720, 1314, 1000, 822, 640},      // 3  gear ratios, times 1000
    {{4900, 6400},                                          // 4  no gear known: same as third
     {4300, 5800}, {4900, 6400}, {4900, 6400},              //    first amber and red in 1st, 2nd, 3rd
     {5000, 6500}, {5000, 6500}, {5000, 6500},              //    4th, 5th, 6th
     {5000, 6500}, {5000, 6500}},                           //    7th, 8th
    {{40, 4000}, {50, 4500}, {60, 5000},                    // 5  cold oil
     {70, 5500}, {80, 6000}}
}
```

## What the numbers mean

| | Field | What it does | Where to find it |
|:-:|:--|:--|:--|
| 1 | **Name** | Engine code and gearbox. You choose it in the menu | Vehicle data or your registration |
| 2 | **Rev limiter** | Nobody can set a shift point closer than 100 rpm to it | Where the engine stops pulling, in rpm |
| 3 | **Gear ratios** | Times 1000, so 3.200 becomes `3200`. The first one is always `0`. They tell where the engine speed lands after a shift | Data sheet of the gearbox |
| 4 | **Lights** | Per gear: where the first amber field comes on, and where everything turns red | See below |
| 5 | **Cold oil** | `{40, 4000}` means: below 40 °C, red comes at 4,000 rpm at the latest. Coldest first. Above the last one there is no limit | Your handbook, or be kind to your engine |

## Finding your shift points

1. **Start with third gear.** Take the speed where changing up gives you the most push, usually a little past peak power. What counts is where your engine starts to run out of breath, not how strong it is. Then go back by 100 to 200 rpm, because you need a moment to react.
2. **Go lower in first.** The engine revs much faster there, so the light has to come earlier, or you end up in the limiter. The entry above takes 600 rpm off, which leaves a slow hand and a car with all-wheel drive enough room.
3. **Go up a little from fourth.** The engine climbs more slowly there. The entry above adds 100.
4. **First amber** is 1,500 rpm before red. The six fields share that distance, 250 rpm each.

Everything else follows from these numbers: the scale, the zones and the spacing of the lights.

## Try it before you send it

You do not have to build anything for that:

1. Write your numbers into `hudshift.env` on the head unit. [The README](../README.md#for-tinkerers) shows how.
2. Drive, and change the numbers until the lights come when you want them.
3. Move them into `cars.hpp`. The tests catch swapped numbers, gaps and a shift point past the limiter.

`drive-check.py` reads the log of a drive and tells whether the lights came where they should. Send its report along. The log itself is welcome too: it helps most when a light comes at the wrong moment. It holds date and time, engine speed, gear, road speed and temperatures, but no places and no VIN.

## Send it in

Open a pull request with your entry and add:

- engine and gearbox, and the cars you know to have both
- where the numbers come from: data sheet, power curve or your own runs. Use the numbers of a stock engine, so they fit everybody
- what `drive-check.py` says, if you have driven it, and the log if you like

Not sure about a number? Open the pull request anyway and say so. We'll sort it out there.
