# How It Works

IPS tackles the coordinate problem in Starbase. Since players have no access to a free coordinate system, we need to program it ourselves.

## The Foundations

IPS and other positioning systems utilize 4 developer-placed transmission stations located around the Origin stations. Each transmission station broadcasts on the same channel, and a receiver on board a player ship can listen to that channel to receive a signal. The strength of that signal directly correlates to the receiver's distance from the transmitter.

Thus, we can one distance for each of the 4 transmitter stations. Using those 4 distances, we are able to mathematically deduce our coordinates.

## The Equations

The core equations that power IPS positioning system are as follows:
IMAGE FOR EQUATIONS

The idea is that by solving for x, y, and z we are able to get our current coordinates. But actually doing this is tricky. Not only do we need to sort these equations out into something that can be written in YOLOL, but first we need to determine the coordinates of the 4 transmitter stations.

## Determining the Transmitter Coordinates



## Solving the Equations