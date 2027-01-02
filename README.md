# Table Racer

A browser racing game for two players on one screen, made to be projected flat onto a table. It also works alone against the computer, or online with an invite link. One HTML file, plus one library file for online play. No build step, no installation.

## Play

Play online: https://krockema.github.io/table-racer/

Or open `index.html` in a browser. The 3D cars are drawn with Three.js from a public CDN, so they need an internet connection. Without it, simpler cars are drawn.

## What's inside

- **Eight one-screen tracks** with cars on invisible rails. Four of them have loops or corkscrews
- **Waterfall Pass:** a short mountain tunnel that ends behind a waterfall, and three jumps over the river. Speed decides how far a car flies. In Easy every car reaches the other side, in Pro a car that is too slow falls into the water
- **Volcano:** a track round a volcano, with two bridges over its lava
- **Computer opponent:** weak, medium or strong
- **Online race:** the same race on two devices, connected with an invite link
- **Easy and Pro:** in Easy the car never flies off, in Pro it can
- **Items on the road:** shield, oil slick and grip tires, with a button to switch them off
- **Track records:** the best lap of every track is kept, separately for Easy and Pro, and separately for races with and without items
- **Two pictures:** flat for the table, or isometric
- **Living landscapes:** trees, houses, grandstands, ponds and lava lakes beside the road, each track with its own weather of leaves, snow, dust or embers
- **Effects:** wheels that roll and steer, headlights on dark tracks, tyre smoke and marks, sparks, flames and flying dirt

## Play online

1. Press **Play online**.
2. Send the link to the other player and keep the page open.
3. When both are connected, the player who sent the link picks the track and starts.

The two browsers connect directly to each other (WebRTC). There is no game server, and nothing about the race is stored. Public [Nostr](https://nostr.com) relays introduce the two browsers, and public STUN servers from Google and Cloudflare tell them their internet addresses. The other player's browser sees your IP address, as with any direct connection.

Some company networks, VPNs and mobile networks block direct connections. The game then says so, and one side needs another network. A TURN relay would solve this, but it needs an account with a provider.

Online play needs the hosted page. It does not work from a local file.

## Controls

| Player | Gas | Change lane |
|---|---|---|
| Player 1 | W | A or D |
| Player 2 | Arrow up | Arrow left or right |

Online and against the computer, both sets of keys drive your own car.

| Other keys | |
|---|---|
| Start, or race again | Enter |
| Restart (not online) | R |
| Flat or isometric picture | V |
| Back to the menu | Escape |
| Sound: loud, quiet, off | M |

Game controllers and touch screens work too.

## Items

Items work the moment you drive over them. After one is taken, another one appears at the same spot two seconds later, often in the other lane.

| Item | What it does |
|---|---|
| Shield (blue) | Saves you once, from oil or from flying off in Pro |
| Oil slick (purple) | Drops behind you. The other car spins and slows down if it drives over it. It dries up after 25 seconds, and your own oil does not harm you |
| Grip tires (green) | Lets you take the next three bends faster, without lifting at the stripe in Easy |

Switch them off with **Items off** in the menu. Online, the player who sent the link decides.

## Good to know

- Records and settings are stored in the browser. Laps driven by the computer or by the other player online do not count as your records.
- The game began as the table race inside [Top-Down Racer](https://github.com/Krockema/top-down-racer) and uses the same storage names. Where both are hosted on the same site, earlier records, settings and the car from its workshop carry over.
- `lib/trystero.min.js` is [Trystero](https://github.com/dmotz/trystero) 0.27.0 (MIT), which connects the two browsers. It is loaded only for online play. To rebuild it, run `npm i trystero@0.27.0 esbuild`, then `echo "export {joinRoom} from 'trystero'" | npx esbuild --bundle --minify --format=esm --target=es2020`.
- To give a track its look, a theme in `THEMES` names a `kit` (plants, ground and particles, see `KITS`); `dark: true` switches the headlights on.
- On slow devices the game drops cloud shadows and drifting particles by itself.
- All sounds and graphics are generated in code.
