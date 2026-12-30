# Add your car

> [!NOTE]
> The code isn't published yet, so there is no file to edit. If you already have the numbers for your engine, [open an issue](https://github.com/sabifa/hudshift/issues) and they can go into the first release.

An entry describes an engine and its gearbox, not a model. It is a few lines in `cars.hpp`, and all you need are the numbers.

Please check the list first. If your engine and gearbox are already in there, your car should work, and you only have to add its name.

## A complete entry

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
| 1 | Name | Engine code and gearbox. This is what you choose in the menu | Vehicle data or registration |
| 2 | Rev limiter | The highest shift point you can set is 100 rpm below it | Where the engine stops pulling, in rpm |
| 3 | Gear ratios | Written without a decimal point, times 1000: a ratio of 3.2 to 1 becomes `3200`, and 0.64 to 1 becomes `640`. The first number is always `0`. They tell hudshift where the engine speed lands after a shift | Data sheet of the gearbox |
| 4 | Lights | Two numbers for each gear: when the first amber field comes on, and the shift point where everything turns red | See below |
| 5 | Cold oil | `{40, 4000}` means that below 40 °C red comes at 4,000 rpm at the latest. Start with the coldest. Above the last one there is no limit | Owner's manual, or your own judgement |

## Finding the shift points

1. Start with third gear. Look for the engine speed from which the next gear pulls harder than the current one. That is usually a little past peak power. It depends on where the power drops off, not on how much power there is. Subtract 100 to 200 rpm for your reaction time.
2. First gear needs a lower number, because the engine revs up much faster and would hit the limiter. In the entry above it is 600 rpm less, which also leaves room for slower reactions and all-wheel drive.
3. From fourth gear on it can be a little higher, because the engine revs up more slowly. The entry above adds 100 rpm.
4. The first amber field comes on 1,500 rpm before red. The six fields are spread evenly over that range, 250 rpm each.

## The band below the lights

The band shows the engine speed like a rev counter. It has no numbers of its own in the entry, everything is calculated from the shift point of third gear. With 6,400 rpm as above:

| Part of the band | From | To |
|:--|:--|:--|
| Blue | 0 | 5,900 rpm, 500 before the shift point |
| Amber | 5,900 rpm | 6,400 rpm, the shift point |
| Red | 6,400 rpm | 8,400 rpm, 2,000 above the shift point |

It moves in steps of 100 rpm and has a mark every 1,000 rpm. The band stays the same in every gear, only the lights above it change.

## Testing your numbers

You don't have to build anything for this:

1. Put your numbers into `hudshift.env` on the head unit, as described in [the README](../README.md#single-gears).
2. Drive and adjust them until the lights come at the right time.
3. Copy them into `cars.hpp`. The tests report swapped numbers, gaps and shift points above the limiter.

`drive-check.py` reads the log of a drive and checks whether the lights came at the right time. The log itself also helps, especially if a light came too early or too late. It contains date and time, engine speed, gear, road speed and temperatures, but no location and no VIN.

## Sending it in

Open a pull request with your entry and include:

- the engine and gearbox, and other cars that have both
- where the numbers come from, for example a data sheet, a power curve or your own drives. Please use the numbers of a stock engine so they work for everybody
- the output of `drive-check.py`, if you have driven with it

If you are not sure about a number, just say so in the pull request.
