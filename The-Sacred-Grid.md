# The Sacred Grid

While developing [Atlas](), I needed to take in-game coordinate measurements of the origin and transmitter stations so I could place the needed points in the map. As I began taking measurements I noticed that my numbers were very, very close to being perfect numbers. After three origin stations, my suspicions were confirmed.

These are the in-game coordinate measurements I got for every origin station and transmitter station around Eos:
```js
export const ORIGIN_STATIONS = [
  { name: 'Origin Station 1' position: { x: 30000, y: -5000, z: -60000 } },
  { name: 'Origin Station 2' position: { x: 25000, y: -15000, z: -55000 } },
  { name: 'Origin Station 3' position: { x: 25000, y: -25000, z: -50000 } },
  { name: 'Origin Station 4' position: { x: 20000, y: -35000, z: -40000 } },
  { name: 'Origin Station 5' position: { x: 15000, y: -40000, z: -30000 } },
  { name: 'Origin Station 6' position: { x: 10000, y: -45000, z: -20000 } },
  { name: 'Origin Station 7' position: { x: 10000, y: -50000, z: -10000 } },
  { name: 'Origin Station 8' position: { x: 10000, y: -50100, z: 0 } },
  { name: 'Origin Station 9' position: { x: 10000, y: -50000, z: 10000 } },
  { name: 'Origin Station 10' position: { x: 10000, y: -45000, z: 20000 } },
  { name: 'Origin Station 11' position: { x: 15000, y: -40000, z: 30000 } },
  { name: 'Origin Station 12' position: { x: 20000, y: -35000, z: 40000 } },
  { name: 'Origin Station 13' position: { x: 25000, y: -25000, z: 50000 } },
  { name: 'Origin Station 14' position: { x: 25000, y: -15000, z: 55000 } },
  { name: 'Origin Station 15' position: { x: 30000, y: -5000, z: 60000 } },
  { name: 'Origin Station 16' position: { x: 30000, y: 5000, z: 60000 } },
  { name: 'Origin Station 17' position: { x: 25000, y: 15000, z: 55000 } },
  { name: 'Origin Station 18' position: { x: 25000, y: 25000, z: 50000 } },
  { name: 'Origin Station 19' position: { x: 20000, y: 35000, z: 40000 } },
  { name: 'Origin Station 20' position: { x: 15000, y: 40000, z: 30000 } },
  { name: 'Origin Station 21' position: { x: 10000, y: 45000, z: 20000 } },
  { name: 'Origin Station 22' position: { x: 10000, y: 50000, z: 10000 } },
  { name: 'Origin Station 23' position: { x: 10000, y: 50000, z: 0 } },
  { name: 'Origin Station 24' position: { x: 10000, y: 50000, z: -10000 } },
  { name: 'Origin Station 25' position: { x: 10000, y: 45000, z: -20000 } },
  { name: 'Origin Station 26' position: { x: 15000, y: 40000, z: -30000 } },
  { name: 'Origin Station 27' position: { x: 20000, y: 35000, z: -40000 } },
  { name: 'Origin Station 28' position: { x: 25000, y: 25000, z: -50000 } },
  { name: 'Origin Station 29' position: { x: 25000, y: 15000, z: -55000 } },
  { name: 'Origin Station 30' position: { x: 30000, y: 5000, z: -60000 } },
];

export const TRANSMITTER_STATIONS = [
  { name: 'North', position: { x: 20000, y: 0, z: 65000 } },
  { name: 'South', position: { x: 35000, y: 0, z: -65000 } },
  { name: 'East', position: { x: -20000, y: -60000, z: 0 } },
  { name: 'West', position: { x: -5000, y: 60000, z: 0 } },
];
```

Every single coordinate lined up perfectly. These were taken while treating the Warp Gate as `[0, 0, 0]`.

Given how stupidly pretty these measurements are, I would put forth that the origin and transmitter stations were placed in the world by the developers on a grid such that the Warp Gate rests on an axis defined by game's engine coordinate system. My guess is the Warp Gate is either `[0, 0, 0]`, or sits on the same axis the planet and is offset by a great distance (`[1000000000, 0, 0]` for example).

In addition, the coordinate of every origin station was taken with respect to the floating "Origin Station #" text that appears with your distance to the origin station. So I also put forth that the origin station's floating text marker is also the station's 'object center' point in the code.

Therefore, I firmly believe that using the Warp Gate as the origin point of a coordinate system gives us coordinates that are either 'dev coordinates' or are dev coordinates offset down the axis the planet and Warp Gate share. I have decided to call this coordinate grid configuration the "Sacred Grid".

## Transmitter Station Inconsistencies

While flying from station to station measuring their coordinates, my measurements were slightly off by about ~150 meters from the perfect numbers you see above. It took me a bit, but I realized this ~150m offset was due to the way the transmitter stations are set up.

Given origin stations are placed on a grid have have a defined 'object center', we can assume that transmitter stations are the same way. In addition, each transmitter station has a physical 'transmitter' device that is mounted onto the station.

But because of the ~150m offset I was seeing at the origin stations, I believe the position of the transmitter devices and the transmitter station 'object center' are **not** in line with each other.

I believe the transmitter station 'object center' is the very middle of the transmitter station inside the glowing part. But the transmitter devices are mounted on a corner of the transmitter station. Because of this, the transmitter devices do not perfectly rest on the Sacred Grid, which then results in any calculated coordinates being ~150m offset from the Sacred Grid.

But the tricky part is that the transmitter devices can't be moved and they provide GPS systems with the distances from their position. We can't fix the transmitter device positions. But, we can slightly shift the grid after coordinate calculation has been done so the final coordinate lies on the Sacred Grid.

To find this small offset, I worked with spedione#9006 to position a ship using Mono Mode IPS as close to an origin station's floating text as humanly possible. It was a team effort because the station text is hidden once you are within a minimum of 100m of it. We recorded the coordinate and used it to calculate the offset needed to bring IPS's grid in line with the Sacred Grid.

These are the offset measurements we got:

TODO PASTE OFFSETS

IPS has been configured to shift all points by this small amount so by default it rests on the Sacred Grid, and any further origin point modifications are then based on the Sacred Grid.