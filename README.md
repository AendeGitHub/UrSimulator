<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-white.svg">
    <img src="docs/logo-dark.svg" width="260" alt="UrSim">
  </picture>
</p>

<p align="center"><b>A <i>FIRST</i> Tech Challenge simulator for the 2026–2027 season, BIOBUZZ.</b><br>Real robots, real rules, full matches: in the browser, on the desktop and online.</p>

<p align="center">
  <a href="https://ursim.duckdns.org/"><img src="https://img.shields.io/badge/Play-in%20the%20browser-018d59?style=for-the-badge" alt="Play in the browser"></a>
  <a href="https://ursim.duckdns.org/downloads/"><img src="https://img.shields.io/badge/Download-Windows%20%7C%20macOS%20%7C%20Linux-0b0e12?style=for-the-badge" alt="Download"></a>
</p>

<p align="center">
  <a href="https://ursim.duckdns.org/site/"><img src="https://img.shields.io/badge/website-ursim-018d59" alt="Website"></a>
  <a href="https://discord.gg/MJ9RXRkXme"><img src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://www.instagram.com/ursim_ftc/"><img src="https://img.shields.io/badge/Instagram-@ursim__ftc-E4405F?logo=instagram&logoColor=white" alt="Instagram"></a>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/three.js-000000?logo=threedotjs&logoColor=white" alt="three.js">
  <img src="https://img.shields.io/badge/source-private-555" alt="Source: private">
</p>

<p align="center"><img src="docs/hero.gif" width="100%" alt="The HIVE in UrSim"></p>

<p align="center"><b>749 players · 15,900+ games · 308 accounts</b><br><sub>from the live server, December 2026</sub></p>

## About

UrSim is a driving simulator for the BIOBUZZ game. Drive robots made from their teams' own CAD, collect POLLEN, launch it into your HIVE to tip it, and play full **2:30 matches** with live scoring and an automatic referee, or practise without a clock.

Made by **Khussein** ([@AendeGitHub](https://github.com/AendeGitHub)) for FTC team **URAN 92** #25300, Almaty, Kazakhstan.

## Features

<table>
  <tr>
    <td width="50%"><img src="docs/match.jpg" alt="A match"></td>
    <td width="50%"><img src="docs/split-screen.jpg" alt="Split screen"></td>
  </tr>
  <tr>
    <td><b>Full matches.</b> 2:30 with live scoring, an automatic referee and a battery that drains as you drive.</td>
    <td><b>Split screen.</b> Two gamepads, two players on one computer, each with their own camera.</td>
  </tr>
  <tr>
    <td><img src="docs/robots.jpg" alt="Robots"></td>
    <td><img src="docs/arena.jpg" alt="The arena"></td>
  </tr>
  <tr>
    <td><b>Real robots.</b> Built from their teams' CAD: wheels, intake, flywheel and turret all move.</td>
    <td><b>Online and AI.</b> 1 vs 1 or 2 vs 2 in online rooms, or against a neural-network AI at three levels.</td>
  </tr>
</table>

- **High scores**: a top 100 table for every robot, shared by the browser and the desktop app.
- **Accounts**: sign in to keep your statistics and records.
- **Languages**: English, Russian and Kazakh.

## How it works

```mermaid
flowchart LR
  subgraph Client["Browser or desktop app"]
    Input["Gamepads and keyboard"] --> Game["Game loop"]
    Game --> Sim["Simulation<br/>physics at 120 Hz"]
    AI["AI driver<br/>neural network"] --> Sim
    Game --> View["three.js renderer"]
  end
  subgraph Server["Node.js server"]
    Records["High scores<br/>and accounts"]
    Lobby["Online rooms"]
    Matches["Online matches<br/>in worker threads"]
    Lobby --> Matches
  end
  Game -- "scores" --> Records
  Game -- "room list" --> Lobby
  Game <-. "inputs and world state" .-> Matches
```

| Part | How |
|---|---|
| **Simulation** | All game logic (drivetrain, mechanisms, HIVEs, scoring, referee) runs apart from the graphics, with Rapier physics at 120 Hz. The renderer only draws the state the simulation reports, so robots move evenly at any frame rate. |
| **CAD to game** | The field, HIVEs and game elements come from the official BIOBUZZ CAD (STEP → GLB). Each robot comes from its team's CAD: the parts that spin are marked, then the model is simplified to run in a browser. |
| **Robot physics** | Drive as in an FTC TeleOp (robot-centric or field-centric), motor speed limited by a battery model that sags under load. The turret aims by itself, the flywheel speed comes from a ballistic solution, and a spinning ball curves in the air (the Magnus force). |
| **Referee** | Rules from the game manual, such as pinning and ramming the HIVE, are judged from physics contacts and match state. Fouls go to the opponent, and every call is listed on the results screen. |
| **AI** | A neural network trained in the simulator itself, with easy, medium and hard levels. |
| **Online** | The server runs every match with the same simulation as the game. A player only sends inputs, and the server decides what happens. |
| **Rendering** | three.js with ambient occlusion, outlines, spotlights and fog, and an adaptive quality ladder that lowers resolution and effects when the frame rate drops. |

### Built with

| Area | Tools |
|---|---|
| Language | TypeScript |
| 3D graphics | three.js |
| Physics | Rapier (WebAssembly) |
| Build | Vite, esbuild |
| Server | Node.js, WebSocket |
| Desktop | Electron, GitHub Actions |
| Tests | Vitest |

## Play

| Where | How |
|---|---|
| Browser | **[ursim.duckdns.org](https://ursim.duckdns.org/)**: Chrome, Edge, Firefox or Safari, nothing to install |
| Windows, macOS, Linux | **[Downloads](https://ursim.duckdns.org/downloads/)** or [Releases](../../releases) |

Any gamepad (Xbox, PlayStation, Switch, Logitech, 8BitDo and others) or the keyboard.

## Source code

The source code is private. UrSim runs online matches and high score tables, and open code would make it easy to write bots that play for someone. Questions and bug reports: [Discord](https://discord.gg/MJ9RXRkXme) or [Issues](../../issues).

---

<sub>Robot models are made from their teams' CAD and belong to those teams; the field and game elements come from <i>FIRST</i>'s official BIOBUZZ CAD. Unofficial fan project, not affiliated with <i>FIRST</i>®. <i>FIRST</i>®, <i>FIRST</i>® Tech Challenge and BIOBUZZ™ are trademarks of <i>FIRST</i>.</sub>
