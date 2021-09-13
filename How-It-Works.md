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

Half the battle is figuring out what the Transmitter Coordinates are relative to each other. Since we have no coordinate system to start with, we need to define the coordinates ourselves.

First, we need to measure the distances between each transmitter station. This is simple to do. Each fancy transmitter station actually has a physical transmitter module about the size of a small receiver on it. You can fly right up to it. So we take a small ship, slap a receiver on it, and fly to each transmitter and record the distance to all the other transmitters.

The mathematical approach used in IPS is begins with a method known as "Fang's Method". You can read about it in [this research paper by Jacek Stefański](https://link.springer.com/content/pdf/10.1007%2F978-3-642-03841-9_21.pdf#%5B%7B%22num%22%3A4%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22FitH%22%7D%2C439%5D)

To start, we need to define a coordinate grid. By measuring the distances between each transmitter and then assembling some triangles, we can deduce that the transmitters do **not** share a common plane. Instead, when you connect the four transmitters together you get an irregular tetrahedron as seen in the below screenshot.

GET SCREENSHOT

Because of this, we can't define a coordinate grid with all 4 transmitters. So, we use 3 transmitters. IPS defines a plane using the West, North, and East transmitters.
- West is assigned the origin point of `[0, 0, 0]`
- North is placed on the X-axis `[A, 0, 0]`, where A is the distance from West->North
- East gets its coordinates from its distance from West and North `[B, C, 0]`. A [Triangle Calculator](https://www.calculator.net/triangle-calculator.html) is very useful for this.

Now South is the problem. Since it doesn't lay on the same plane as the other three transmitters, we need to find its coordinates manually using the same kind of math we will eventually use for the player's position. But for South, we only have 3 transmitter stations.

First we assign our variables.
- Transmitter1 = West
- Transmitter2 = North
- Transmitter3 = East
- Transmitter#X/Y/Z = T#X/Y/Z = Coordinates of the respective transmitters
- Transmitter#D = T#D = Distance to the respective transmitter

Following Fang's Method, we take the following three equations:

GET-IMAGE

And simplify them to this after we plug in the coordinate values to their respective variables:

GET-IMAGE

From here, I did everything manually. Fang's Method was crucial for defining the initial coordinates of the transmitter stations, but the mathematical syntax used in the paper was too frustrating for me to try and understand. I may have ended up doing the same thing, or I may have done something different. Either way I struck off on my own to solve the equations.

After a flipping variables around, setting equations equal to each other, and eliminating a variety of squares and fractions, I ended up with these equations:

GET-IMAGE

But there is an issue with the Z-Coordinate. It involves a square root, which means the resulting value could be positive or negative, which gives us 2 possible coordinates for South. But we can choose between 2 coordinates.

I used an online 3D point plotting utility to get a sense for the orientation of the transmitter stations. I then flew out to dead space in-game, spotted the transmitter stations in the far distance, oriented my player character to match my 3D graph, and then selected one of the two points.

One coordinate was very close to the belt and the second coordinate was very far from the belt. Given South is right next to Origin Station 1, I went with that coordinate.

Then by plugging in the distance measurements from each transmitter to South, I am able to calculate what South's coordinates are relative to the others.
- West = T1 = `[0, 0, 0]`
- North = T2 = `[91923.25, 0, 0]`
- East = T3 = `[74246.31767, 95459.74094, 0]`
- South = T4 = `[4077.9480364368154955356778616944, 65966.252119351342522984219557446, 71109.554578860361694692488730602]`

Now that we have coordinates for each transmitter station, we can move onto setting up the equations for determining the player's coordinates.

## Solving the Equations