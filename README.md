<p align="center"><img src="docs/icon.png" width="128" alt="UrSim"></p>

<h1 align="center">UrSim</h1>

<p align="center">A <i>FIRST</i> Tech Challenge simulator for the 2026–2027 season, <b>BIOBUZZ</b></p>

<p align="center">Made by <b>Khussein</b> (<a href="https://github.com/AendeGitHub">@AendeGitHub</a>) for FTC team <b>URAN 92</b> #25300, Almaty, Kazakhstan</p>

<p align="center">
  <a href="https://ursim.duckdns.org/"><b>▶ Play in the browser</b></a> ·
  <a href="https://ursim.duckdns.org/site/">Website</a> ·
  <a href="https://ursim.duckdns.org/downloads/">Download</a> ·
  <a href="https://discord.gg/MJ9RXRkXme">Discord</a> ·
  <a href="https://www.instagram.com/ursim_ftc/">Instagram</a>
</p>

![Main menu](docs/menu.jpg)

Drive real FTC robots, built from their teams' CAD, around the BIOBUZZ field. Collect POLLEN, launch it into your HIVE to tip it, and play full **2:30 matches** with live scoring and an automatic referee, or practice without a clock.

- **Split screen**: two gamepads, two players on one computer, each with their own camera.
- **AI opponent**: a neural network trained in the simulator, 1 vs 1 or 2 vs 2, easy, medium or hard.
- **Online**: 1 vs 1 or 2 vs 2 in rooms, open or closed with a password.
- **High scores**: a top 100 table for every robot, shared by the browser and the desktop app.
- English, Russian and Kazakh.

![In game](docs/game.jpg)

## How it works

```mermaid
flowchart LR
  subgraph Client["Browser or desktop app"]
    Input["Gamepads and keyboard"] --> Game["Game loop"]
    Game --> Sim["Simulation"]
    AI["AI driver: neural network"] --> Sim
    Game --> View["three.js renderer"]
  end
  subgraph Server["Node server"]
    Records["High scores"]
    Lobby["Online rooms"]
    Matches["Online matches<br/>in worker threads"]
    Lobby --> Matches
  end
  Game -- "scores" --> Records
  Game -- "room list" --> Lobby
  Game <-. "inputs and world state" .-> Matches
```

**Simulation without graphics.** All game logic (physics, drivetrain, mechanisms, HIVEs, scoring and the referee) runs apart from the graphics, with Rapier physics stepped at 120 Hz. The renderer only draws the state the simulation reports, so robots move evenly at any frame rate.

**From CAD to game.** The field, HIVEs and game elements are converted from the official BIOBUZZ CAD (STEP → GLB). Each robot comes from its team's own CAD: the parts that spin (wheels, intake, flywheel, turret) are marked, then the model is simplified.

**Robot physics.** Mecanum drive as in an FTC TeleOp (robot-centric or field-centric), motor speed limited by a battery model that sags under load. The turret aims by itself, the flywheel speed comes from a ballistic solution for the distance to the HIVE, and a spinning ball curves in the air (the Magnus force).

**Automatic referee.** Rules from the game manual, such as pinning and ramming the HIVE, are judged from physics contacts and match state. Fouls go to the opponent's score, and every call is listed on the results screen.

**Online.** The server runs every match itself, with the same simulation as the game, so a player only sends their inputs and the server decides what happens.

**Rendering.** three.js with ambient occlusion, outlines, spotlights and fog for the arena look, and an adaptive quality ladder that lowers the resolution and effects when the frame rate drops.

![HIVE tips with a light show](docs/hive.jpg)

![Split screen](docs/split-screen.jpg)

| Area | Tools |
|---|---|
| Language | TypeScript |
| 3D graphics | three.js |
| Physics | Rapier (WebAssembly) |
| Build | Vite, esbuild |
| Server | Node.js, WebSocket |
| Desktop | Electron, GitHub Actions |
| Tests | Vitest |

## Source code

The source code is private. UrSim hosts online matches and high score tables, and open code would make it easy to write bots that play for someone. Questions and bug reports: [Discord](https://discord.gg/MJ9RXRkXme) or [Issues](../../issues).

---

Robot models are made from their teams' CAD and belong to those teams; the field and game elements come from *FIRST*'s official BIOBUZZ CAD.

Unofficial fan project, not affiliated with *FIRST*®. *FIRST*®, *FIRST*® Tech Challenge and BIOBUZZ™ are trademarks of *FIRST*.
