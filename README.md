<p align="center">
  <a href="https://www.thecitadel.com/"><img src="assets/header.webp" width="100%" alt="Citadel · Sonar Map: a Homeworld 2-style Sensors Manager for the Sonar Ping module. Inside the machine. Into the war. The world hates you."></a>
</p>

<p align="center">
  <a href="https://noname9006.github.io/citadel-sonarmap/live/"><img src="assets/btn-play.png" height="46" alt="Play simulation"></a>
  <a href="https://www.thecitadel.com/"><img src="assets/btn-site.png" height="46" alt="thecitadel.com"></a>
  <a href="https://discord.gg/thecitadel"><img src="assets/btn-discord.png" height="46" alt="Citadel Discord"></a>
</p>

<br>

<p align="center">
  <a href="https://noname9006.github.io/citadel-sonarmap/live/">
    <img src="assets/sonar-ping.webp" width="900" alt="A ping sweeps the shaft, enemies light up red through the walls, then cool down to ghost markers">
  </a>
</p>

---

## Fall 2003. You hit Space.

Remember it? A space battlefield with no ground and no "up". A Mothership
drifting through a starfield painted like a nebula, harvesters stripping asteroids, fighters in
tight formations, frigates and destroyers flanking in true 3D. Slow music, synth swells over
the guns, more like a requiem than a battle march. You'd swing the camera right in to watch a single interceptor dodge flak,
and that close-up view was half the magic. That was **Homeworld 2**.

Then the battle got too big to follow from up close, and you hit Space. The music swells, the camera
pulls all the way back, and your fleet turns into green blips inside a big blue sensor sphere.
Red dots crawl in from the edge of the map. The whole fight is one picture, in 3D, with altitude
stalks. You stop being a pilot and start being an admiral.

That was the **Sensors Manager**. For a lot of us it was the moment space games
started feeling *tactical*. If you want to relive it, the boxed
[Homeworld 2 Gameplay Guide](https://www.moddb.com/games/homeworld-2/downloads/homeworld2-manual-pdf)
covers it on pp. 38–39. And on p. 30 there's an ability called **Sensors Ping**: it lifts the fog
of war for a moment, and the guide says it's "best used in the Sensor Manager". Some things don't change.<br>
<sub>© 2003 Sierra Entertainment. A community mirror, linked for reference.</sub>

Now it's 2026, and we're flying gunships through the shafts of an ancient megastructure in
**Citadel**. The beta already gives us a **Sonar Ping** module: a sensor boost, a wave through
the walls, and enemies glowing red for a few seconds. It's a great ping. It just forgets everything
the moment it ends.

This repo is a fan proposal: **hook a Sensors-Manager-style map onto Sonar Ping.** It adds no new
powers. The map only shows what the ping already heard, and it remembers it for a while.

## What is Citadel?

**[Citadel](https://www.thecitadel.com/)** is a high-stakes gunship sandbox MMO. You fly your ship through
an ancient megastructure that keeps growing, and every Breach run can cost you the ship and the gear you bring.
It's in beta now. Come say hi on **[Discord](https://discord.gg/thecitadel)**.

## The idea in one screen

<p align="center">
  <img src="assets/hero.png" width="900" alt="Sonar map a few seconds after a ping: blueprint walls, squad in green, three enemies in red through walls">
</p>

<p align="center">
  <img src="assets/wave.png" width="32%" alt="The ping wave sketching the shaft, seen from above at an angle">
  <img src="assets/cooling.png" width="32%" alt="Low close-up: an enemy revealed through a wall">
  <img src="assets/flight.png" width="32%" alt="Flight view from above: ALPHA in the shaft">
</p>

<p align="center">
  <a href="https://noname9006.github.io/citadel-sonarmap/live/"><img src="assets/controls.png" width="740" alt="Controls. Sonar: F ping, M sonar map or flight view, Space pause. Flight: Shift thrust, A D yaw, W S pitch. Camera: click to focus, drag to orbit, wheel to zoom."></a>
</p>

Press **F** to ping, then **M** for the map. The camera leaves the cockpit and you see the area
around you as a 3D blueprint:

- **The wave draws the walls.** Every wall the ping reaches gets sketched in. Areas you've
  scanned stay on the map, blurred and grey, after you fly off. Over a sortie you build your own
  blueprint of the shaft.
- **Enemies glow through walls,** red, with callsign, hull, distance, speed and a heading vector.
- **Then they cool down.** When the reveal ends, the contact freezes where it was last seen and
  fades from hot red to cold grey (`LAST SEEN 0:07`). Grey means the info is stale. It also means
  your ping is nearly ready again.
- **Your squad is always on the map,** even through fog. Squadmates off screen get pinned to the
  edge. Each one shows a status: `CALM`, `ENGAGING` (they locked someone) or `TARGETED`
  (someone locked them). You can see who needs help before they ask in voice.
- **Altitude stalks and an ALT scale,** straight out of HW2, so "above" and "below" make sense in
  a vertical shaft.
- **Cloaks still work.** A cloaked ship isn't on the map. When the Skoll fades out, you keep only
  its cooling ghost.

## Ideas: what Sonar Ping could grow into

<a href="https://wiki.thecitadel.com/wiki/Sonar_Ping"><img src="assets/sonar-ping-icon.png" align="right" width="120" alt="Sonar Ping module icon"></a>

The current module, using the timings from its **[Citadel wiki page](https://wiki.thecitadel.com/wiki/Sonar_Ping)**:

| Sonar Ping today | What the map adds |
|---|---|
| Sensor boost 6 s, +67% (Seraph 4.01 → 6.7 km) | The wave draws the walls it reaches |
| Reveal for 6 s after the cycle ends | Enemies glow red through walls |
| Cooldown 20 s after deactivation | Markers cool from red to grey |
| Heat: 20 GJ once + 4 GJ/s | No change. The map itself costs nothing |
| Enemy drops out of sight | A ghost marker stays where it was last seen |
| Cloaked ships are not revealed | Not on the map either |

More ideas, from "easy win" to "dreaming out loud":

1. **Sonar map view (M).** A zoomed-out 3D overview you can orbit, like the HW2 Sensors Manager.
   It's the core of this proposal and the prototype shows it.
2. **Enemy memory.** Contacts that freeze and fade instead of vanishing. You can still see where
   the gank came from, and how old that info is.
3. **Location blueprint.** Each ping maps the walls it touches. Explored space stays on the map
   for the sortie, so every ping is also a scouting pass.
4. **Squad layer.** Squadmates are always visible with their combat state. The board is shared:
   your ping markers go to your squad and nobody else.
5. **ATI-style labels.** Two lines like the in-game HUD, plus a hull strip under the name, like
   the HW2 ATI overlay.
6. **Contacts counter.** `HOT` vs `GHOSTS` in one glance: how many enemies you really see and how
   many are guesses.
7. **Later, maybe:** waypoints on the map you can share with your squad (HW2 move disk, anyone?),
   or a ping "echo" when two squadmates ping at the same time.

The design rule behind all of it: **the map doesn't change the balance.** It turns information the
ping already gives you into something you can still use after the six seconds are over.

## Disclaimer

This is an unofficial fan concept. It isn't made, endorsed or reviewed by the Citadel team.
"Citadel", the Citadel logo, wordmark and site artwork belong to their owners. Homeworld is a trademark of its respective
owners. The ships, timings and locations in the prototype come from the public beta and the wiki,
and they may change.

## License

The code in this repository is under the [MIT License](LICENSE).
The MIT license doesn't cover third-party material: the Citadel logo, wordmark, font and artwork in `assets/header.webp` and `assets/btn-*.png`, the Sonar Ping icon from the Citadel wiki,
the reference images in `ref/`, and anything from Homeworld. Those stay with their owners.

<p align="center"><sub>GLHF, and may your ghosts always be grey.</sub></p>
