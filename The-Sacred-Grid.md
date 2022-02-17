# The Sacred Grid

While developing [Atlas](https://github.com/Tmktahu/atlas), I needed to take in-game coordinate measurements of the origin and transmitter stations so I could place the needed points in the map. As I began taking measurements I noticed that my numbers were very, very close to being perfect numbers. After three origin stations, my suspicions were confirmed.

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

I firmly believe that using the Warp Gate as the origin point of a coordinate system gives us coordinates that are either 'dev coordinates' or are dev coordinates offset down the axis the planet and Warp Gate share. I have decided to call this coordinate grid configuration the "Sacred Grid".

## Transmitter Station Inconsistencies

While flying from station to station measuring their coordinates, I was using the floating "Origin #" text as a location for measurements. Each time my measurements were slightly off by about ~150 meters from the perfect numbers you see above. It took me a bit, but I realized this ~150m offset was most likely due to the way the transmitter stations are set up in combination with how the origin stations are rotated.

Given origin stations are placed on a grid and probably have a defined 'object center', we can assume that transmitter stations are the same way. In addition, each transmitter station has a physical 'transmitter' device that is mounted onto the station.

But, chances are the transmitter devices and the transmitter station 'object center's do not align with each other. I'd like to believe the transmitter station 'object center' is the very middle of the transmitter station inside the glowing part, but there is no way to be sure. Though, I did notice some other interesting properties about the transmitter stations while I was taking measurements:

- Every transmitter station is perfectly aligned to the world's coordinate grid.
- Every transmitter device on each station is in the exact same spot (south west corner).

In addition, the distance from the floating "Origin #" text and the station's pretty-coordinate was very consistent. But the direction the text was away from the pretty-coordinate differed from station to station. This leads me to believe that the floating "Origin #" text is NOT the 'object center' of the station, but is offset.

Unfortunately this means that I have no point of reference for an 'object center' for any station. The best I can do is make an educated guess. I experimented with shifting the grid to line up with the transmitter station's glowing piece, but the shift did not reveal any obvious 'object center's for any origin stations.

Unless a method is discovered to determine a point on a station that is known to be on the world coordinate grid, there is no way to shift my grid to match, which means it boils down to personal preference.

Since space on YOLOL chips is priceless, I decided to not shift the grid away from the transmitter devices. While we are probably not 100% matching the world grid, I think we're pretty damn close for now.

These are the offset measurements I got from the transmitter stations:

`Transmitter Device Coordinate = [x, y, z], Transmitter Station Center Coordinate = [x, y - 100, z + 125]`

## The Eos SafeZone

While developing [Atlas](https://github.com/Tmktahu/atlas), I took measurements of the Eos safezone in-game to try and determine what the depth of the area was. I discovered that the edge of the safezone was 60km away from the warp gate into the belt, but only 40km away from the warp gate out towards Eos.

This indicates the depth of the safezone is 100km diameter, or 50km radius. But it also shows that the safezone is not centered on the warp gate.

The center of the Eos safezone is actually 10km away from the warp gate towards the belt. This also happens to be the exact X-offset of the Origin Stations closest to the warp gate. This could possibly mean that the true origin point of the game is actually the center of the safezone, and the warp gate is 10km away from that origin in the direction of Eos.

If this were the case, then all the above X-coordinates of the Origin Stations would be -10km, making them much prettier.

But despite this, I maintain that using the warp gate is the ideal origin point for in-game usability. The warp gate is a defined structure unlikely to ever be moved and the structure's animation can be seen from an incredible distance away. It is also much easier to reference where the origin point is while it is tethered to a structure.