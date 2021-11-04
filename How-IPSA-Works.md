# How IPSA Works

The math behind IPSA is identical to that of IPS. If you are curious about that, check out the [How IPS Works](https://github.com/Tmktahu/IPS/wiki/How-IPSA-Works) wiki page.

This page will talk about the asynchronous nature of IPSA and how the code was split into separate chips to run at 0.2 seconds.

## Fang's Method Problem

1-chip IPS updates at a rate of 0.6 seconds. As far as I know, there is no possible way to reduce that on 1 chip. So to achieve faster update times, we need to split IPS onto multiple chips that run parts of the code asynchronously.

But doing this is tricky because we are using Fang's Method to calculate our coordinates. For the most compact math, the calculation for `Y` depends on `X` and the calculation for `Z` depends on both `X` and `Y`.

In addition, we perform post-calculation rotations on the point and then offset it to achieve a custom origin point. All this math needs to be done in order, which means cutting things up to be async is a bit of a juggle.

## Chip Async Behavior

In addition, chips are weird. The execution time for a YOLOL chip is 0.2 seconds _mean_ time. This means that over the course of 1 second, the mean execution time is 0.2 seconds. And that means that the per-line execution is **not** exactly 0.2 seconds. It can vary. And because it can very, chips that are running asynchronously from each other will drift apart. Even if they started at the exact same moment, they will eventually drift.

In addition, the order in which chips are executed in a given tick is random. [Execution Queueing](https://github.com/Tmktahu/IPS/wiki/Chip-Execution-Queueing) can be used to solve this problem, but it's sort of a black-magic solution and is at risk of being patched out of the game. So ideally we want a solution that works with a random execution order.

## Going Async

While some calculations require other calculations to happen first, we can side-step this by making sure that inputs to a set of calculations always contain valid data. If the inputs are always valid, then the calculations can happen at any time.

So we cut up the IPS logic into pieces that take inputs and spit out outputs, and save those ins/outs in global variables stored in memory chips. After doing that, we end up with the following chips:

- `IPSA_1` handles grabbing receiver values and prepares them for the next step of calculation.
- `IPSA_2` calculates the raw `[X, Y, Z]` values. I was lucky that I could fit all three coordinate calculations on 1 line.
- `IPSA_3` performs the bulk of the rotation math on the raw coordinates, but can't finish it.
- `IPSA_4` finishes the rotation math and applies the origin offset.

From there, we step into velocity calculation.

## Velocity and Receiver Update Rate Problems

Adding velocity into the mix isn't hard, but I ran into an annoying 'bug' in the process. Put simply, 0.2 seconds is too fast.

From what I can tell, receivers don't update at 0.2 seconds. They update at about 0.3-0.35 seconds. This means that code running at 0.2 seconds ends up being offset from the receivers, which results in a couple problematic states.

1. The current coordinate value is the same as the previous one because the receivers didn't update fast enough before IPSA grabbed the receiver signal strengths. This causes velocity calculations to 0 out. I call this the `0 error state`.
2. The previous coordinate is actually from 2 updates ago, which means the velocity calculations think you've traveled twice the distance and are thus going twice as fast. I call this the `double error state`.

These two states caused me a world of headache, because there is no simple way to deal with them. My first hope was to try and flat out drop the velocity calculations when either of these states occur, but to this day I've been unable to write reliable error checking code to do it.

So, my current solution is to primarily rely on smoothing. At this time, the velocity calculations are dropping 0 errors and using exponential smoothing to smother the double error states as much as possible. When we calculate speed, we end up needing to multiply the magnitude of the velocity vector by 5 to achieve proper `m/s` units, which also multiplies the error by 5. So we have an additional layer of smoothing on speed to try and handle that as well.

With all that in place, we end up with the following chips:

- `IPSA_5_Velocity1` handles the X component of the velocity vector, outputting both raw and normalized versions.
- `IPSA_6_Velocity2` handles the Y component of the velocity vector, outputting both raw and normalized versions.
- `IPSA_7_Velocity3` handles the Z component of the velocity vector, outputting both raw and normalized versions.
- `IPSA_8_Speed` calculates the speed from the raw velocity vector.

## IPSA Queued

Another attempt to try and handle the error in velocity calculations was to run the entire system on an [execution queue](https://github.com/Tmktahu/IPS/wiki/Chip-Execution-Queueing). The theory was that many zero errors were due to random chip execution order shenanigans.

In practice this was true, but with side effects. Running the code through an execution queue did indeed reduce the number of 0 errors, but it also increased the number of double errors and make them more for frequent and consistent.

Because all the code was running in the correct order, the errors were merely standardized. Almost like clockwork I would get a normal reading, a double error, normal, double, ect.

It was so reliable in fact, that I realized I could use the error itself to correct for it. So the IPSA Queued versions of the velocity and speed chips actually substitute the exponential smoothing for dividing the new coordinate deltas by the ratio of `current/previous`. This way if there is a double error, the resulting value is divided by 2. So the error corrects for itself.

This method turned out to give much more stable velocity calculations. But it requires the execution queue which limits the update rate to 0.4 seconds. Attempting this method with the standard IPSA implementation did not work well.

## Setup, Display, and External vs Internal Networks

At this point, we're doing pretty good. But the number of global variables we are using is very high... we're at like 1.5 memory chips. And most of those global variables are 1-character variables, which can be very annoying for complex ship systems to deal with. Many other systems may need to use 1-character global variables, so we want to try and be respectful of other systems and minimize our footprint on the ship's available global variables.

There are two solutions.

1. Rename our globals to be 2-or-more-character variables as much as possible and hope we don't have any conflicting names with other systems.
2. Isolate our system from the rest of the ship's network.

Thanks to memory relays, option #2 is simple to do. We stick all our logic on the left side of a memory relay and only connect it via the right side of the relay. This way we not only output specific global variables, but they can also be renamed for further customization.

But this poses a new problem. Memory relays **completely** separate networks. And receivers are going to be a part of the external ship network. So our IPSA calculations that are behind the relay can't access the receivers or the display text panel.

So, we move setup and display logic to a dedicated chip that lives outside the isolated IPSA network and remains connected to the external ship network. But we still have a problem. Even though the receivers are being set correctly and we can write to the text panel, the internal IPSA logic still can't access the `a, b, c, d` signal strength values on the receivers.

To solve this, we need to add a second memory relay that is upside-down compared to the first. It acts as our 'input' into the isolated IPSA system. All this guy handles is piping `a, b, c, d` into the isolated IPSA network so they can be used.

With all this, we end up with:

- `IPSA_9_SetupAndDisplay` handles receiver setup and text panel display. Lives on the external ship network.
- Input Memory Relay handles piping `a, b, c, d` into the internal IPS network.
- Output Memory Relay handles piping all output global variables back into the external ship network.

Below is a diagram of the entire setup and where things are positioned in IPSA.

![](https://i.imgur.com/6zciqzF.png)