<h1 align="center">Spikeout: Final Edition for Dreamcast</h1>

<p align="center"><b>An unofficial, work-in-progress port of SEGA's 1999 Model 3 arcade brawler to the Dreamcast.<br>
The arcade's own program, converted to run on the console.</b></p>

<p align="center">
  <a href="https://buymeacoffee.com/donfy"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black"></a>
</p>

<p align="center">
  <a href="https://youtu.be/4gi6n9CHgpA">Video</a> ·
  <a href="#where-it-is-now">Status</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#whats-next">What's next</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="https://github.com/tastyrepublic/spikeout-recomp">PC version</a> ·
  <a href="https://buymeacoffee.com/donfy">Buy me a coffee</a>
</p>

<p align="center">
  <a href="https://youtu.be/4gi6n9CHgpA"><img src="docs/images/video.jpg" alt="Watch the intro video on YouTube" width="800"></a><br>
  <a href="https://youtu.be/4gi6n9CHgpA"><b>▶ Watch the intro video on YouTube</b></a>
</p>

> [!IMPORTANT]
> This page is for news about the port. There is **no source code, no disc image and no game data here**, and there is
> nothing to download yet. An unofficial fan project, not made, approved or supported by SEGA, and not affiliated
> with it.

## Same frame, arcade and Dreamcast

![The same frame of the second intro film: arcade program on the left, Dreamcast port on the right](docs/images/side-by-side.jpg)

Left: the arcade program running on a PC. Right: the Dreamcast port, running in the Flycast emulator.

## Where it is now

| | |
|---|---|
| Intro films, title screen, control demo, score tables | Running, drawn live by the port |
| Start and Options screen (difficulty and region, free play) | Working |
| Character select | Working on screen; the game itself plays White whoever you pick |
| The Astro Mall, a later stage | First area playable, with the arcade's enemies, hits, camera, music and voices |
| Stage 1, Spiker's Camp | Not ported yet; it comes next. The intro video calls the mall "Stage 1", which is wrong: the arcade only reaches it after Stage 2 |
| Speed | Aiming for a steady 60 frames per second. Mostly there in Flycast; the busiest scene still falls to about 44 |
| Real Dreamcast | **Not tested yet.** Everything shown here was recorded in Flycast, which does not prove the speed of a real console |

| | |
|---|---|
| ![Title screen](docs/images/title.jpg) | ![Character select](docs/images/select.jpg) |
| ![Options screen: difficulty and region](docs/images/options.jpg) | ![White fighting a gang in the Astro Mall](docs/images/fight.jpg) |
| ![The Astro Mall](docs/images/mall.jpg) | ![The docks, from the game's own demo](docs/images/docks.jpg) |

## How it works

The arcade board has a PowerPC processor and its own 3D hardware. The Dreamcast has a much smaller Hitachi SH-4 and a
PowerVR chip. The port converts the arcade's program to C and compiles it for the SH-4, so the moves, enemies, camera
and hit rules are the arcade's rather than a copy made by eye. Drawing is rewritten for the PowerVR, then compared
with the arcade's picture frame by frame.

It grew out of [Spikeout: Final Edition Recomp](https://github.com/tastyrepublic/spikeout-recomp), which does the same
job for PCs.

## What's next

1. The arcade's own route after character select (the doors and the map screen), then the real Stage 1, Spiker's Camp
2. The other three fighters: Spike, Linda and Tenshin
3. More areas, stages, bosses and the continue screen
4. A test on a real Dreamcast
5. Last of all, link play

## FAQ

**Can I download it?** Not yet.

**Where is the source code?** It is not published here.

**Will it have link play?** That is the goal, and it is the last step.

**Does it run on a real Dreamcast?** It has not been tried on one yet.

**Can I play the game today?** On a PC, yes, with your own dump of the game:
[Spikeout: Final Edition Recomp](https://github.com/tastyrepublic/spikeout-recomp).

## Support the project

This port is made in spare time by one person (with an AI helper), and it has a long road ahead: three more fighters,
more stages and bosses, a test on a real Dreamcast, and link play. If you'd like to see it get there, a coffee helps it
keep going.

<p align="center">
  <a href="https://buymeacoffee.com/donfy"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-donfy-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black"></a>
</p>

Not in a position to donate? Starring the repository helps too, so more Spikeout players find it.

---

Spikeout, SEGA and Dreamcast belong to SEGA. The pictures are screenshots of the port, shown to report on its progress.
