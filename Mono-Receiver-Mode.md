# Mono Receiver Mode

With IPS v1.3 I introduced a Mono Receiver Option that allows the system to operate off a single receiver. This page is meant to explain how it works.

## The Problem

Regardless of what positioning system you use, all math requires 4 distances from different transmitter stations. This is a hard requirement when working in 3D space. But when we only have a single receiver, we only have access to a single distance. So the tricky bit is figuring out how to get our 4 distances off a single receiver.

## Receiver Mechanics

Lucky for us, receivers have some mechanics that we can use in a solution. Receivers function on a `channel` and a `message`. At the time of writing this, the 4 transmitter stations we have access to all transmit on channel 1. But each transmitter station transmits 1 of 4 different messages.

The `target message` field on receivers allow us to specifically look for a target message. When we receive the message, we also get a signal strength (which is the distance we need for math). Because of this `target message` mechanic, we are able to take a single receiver and cycle its `target message` between all 4 transmitter stations and thus cycle between different signal strengths.

## Updating the Variables

At first, you may think we could have the code...

1. Set the first `target message`.
2. Get the first signal strength.
3. Set the second `target message`.
4. Get the second signal strength.
5. Set the third `target message`.
6. Get the third signal strength.
7. Set the fourth `target message`.
8. Get the fourth signal strength.
9. Do the math, display the results, and loop back to #1.

But we run into an issue. Just like YOLOL, the receiver itself updates the signal strength on a timer. It's hard to measure, but I believe it is a tick (0.2s). Theoretically this means that you could set the `target message` on one line and then access the new signal strength on the next.

But when you change the `target message` on a receiver the update time is unreliable and sometimes they can update 2 ticks later instead of 1. So we need some breathing room between accessing the signal strength. At a minimum we want to access the new signal strength 2 ticks after the `target message` was set. So if we collected all the signal strengths BEFORE doing the math, there would be an incredible update delay.

Instead, we mix the math in with getting the new signal strengths. Then our logic looks like...

1. Set the first `target message`.
2. Do the math, display the results.
3. Get the first signal strength.
4. Set the second `target message`.
5. Do the math, display the results.
6. Get the second signal strength.
7. Set the third `target message`.
8. Do the math, display the results.
9. Get the third signal strength.
10. Set the fourth `target message`.
11. Do the math, display the results.
12. Get the fourth signal strength, loop back to #1.

This way we loop through our 4 signal strengths and maintain a coordinate update time of 0.6 seconds. The only major downside of this approach is that at any given moment we are doing math with 3 outdated signal strengths. This can result in the resulting coordinates jumping around while the ship is in flight, and then stabilizing after 2.4 seconds of sitting still.

But generally the coordinates are still accurate enough to be usable. And for extremely small ships that can only fit 1 receiver, this is fine.

## The Code

To do this in code, we need to
1. Set the receiver to listen for the `message` we want.
2. Grab the signal strength for math.
3. Do the math.

But this can be tricky because we have 4 different signal strengths, and they MUST be placed in 4 specific variables due to how our Fang's Method math works.

So, we have 4 variables, 4 signal strengths, and 4 `target message`s that we need to cycle through one at a time as the code loops. This translates to 4 lines:

```
IPS v1.3
// Get current signal strength  // Do the needed math             // Set next target message  // Set next line we should goto  // Loop back up
p=m-:a                          u=(p*p-q+g)/h v=(q-r+u*cn+ci)/cj  :AT=nt                      i=15                             goto11
q=m-:a q*=q u=(p*p-q+g)/h v=(q-r+u*cn+ci)/cj :AT=et i=16 goto11
r=m-:a r*=r u=(p*p-q+g)/h v=(q-r+u*cn+ci)/cj :AT=st i=17 goto11
s=m-:a u=(p*p-q+g)/h v=(q-r+u*cn+ci)/cj :AT=wt i=14 goto11
```

When we plug this into the game, we can see how it executes:

<img src="https://i.imgur.com/VfdQpCP.gif" width="50%">

## When should we go Mono Mode?

The last bit is to add some logic that automatically switches to Mono Mode when needed. To do this on 1 line, we manipulate some runtime errors.

When you try to access a global variable `:example` that doesn't exist on the ship's network, the line execution stops right there and throws a runtime error which skips the rest of the line. But, it doesn't runtime error if you try to **set** a variable. Only when you try to **access** one.

So, we can manipulate this to flip to Mono Mode by trying to access the signal strength of receiver B after we set the target messages for Quad mode. The code looks like this:
`mn=1 fm=mm+mx :AT=nt :BT=st :CT=et :DT=wt mn*=:b<=0 fm=qm+mx`

Which is...
```
// Set Mono Mode to 1 (true)          
mn=1     

// Set display to "Mono Mode"
fm=mm+mx

// Set all target messages. Even if BT, CT, or DT don't exist, this doesn't runtime error.
:AT=nt :BT=st :CT=et :DT=wt

// This part is the black magic.
// First it tries to to access :b. If :b does NOT exist on the network the line errors and skips the rest, leaving the system in Mono Mode.
// If there was no error then :b exists and we check if it is less-than-or-equal-to 0. If :b is set up right and working, then it evaluates to 0 which flips mn to zero, aka setting Mono Mode to 0 (false).
mn*=:b<=0

// And then if this part runs then we are meant to be in Quad Mode, so we set display to "Quad Mode".
fm=qm+mx
```

And with that we have Mono Receiver Mode working. Ezpz.
