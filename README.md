<div align="center">

# Araria

<p align=center>
    <sub>A 3D game platform and creation studio that runs in your browser. No account needed.</sub>
    <br />
    <sub>Heavily inspired by Roblox and Roblox Studio.</sub>
</p>

[![Rust](https://img.shields.io/badge/Language-Rust-000000.svg?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![WebAssembly](https://img.shields.io/badge/Target-WebAssembly-654FF0.svg?style=flat-square&logo=webassembly)](https://webassembly.org/)
[![License](https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-yellow.svg?style=flat-square)](Cargo.toml)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)
![Code Size](https://img.shields.io/github/languages/code-size/gurmehar-singh-2009/araria-?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Desktop-lightgrey?style=flat-square)
[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg)](https://stand-with-ukraine.pp.ua)

</div>

---
> [!NOTE]
> **Araria is still a work in progress.** There's more to come.


## What's in it

- A 3D engine built on Bevy
  - Physics, a character controller, rigged and animated characters, audio and particles
  - 42 low-poly models and 33 sound effects, made with the Blender and audio pipelines included in the repo
- Lua scripting with a Roblox-style API
  - It runs on our own Lua 5.4-style virtual machine, written in Rust
  - Events, tweens, on-screen GUI, saved progress and hot reloading
- Araria Studio, where you build games without leaving the app
  - A 3D editor with move, rotate and scale tools, an explorer, a properties inspector and an asset browser
  - A Lua code editor with highlighting, autocomplete and error markers, plus a terminal hooked up to the running game
- Home, Discover, Store, Create, Library and Settings screens, with everything stored on your device


## Live demo

> [!WARNING]
> The live demo isn't a priority, so it may lag behind the repository.
> For the latest version, clone the repo and host it yourself. Then you can play with your friends.

You can [try the demo here](https://gurmehar-singh-2009.github.io/araria-/).


## Performance

A release WebAssembly build (`trunk build --release`) comes out to about 40 MB of `.wasm` before compression, plus 3.4 MB of assets.
If your device is struggling, you can turn down graphics quality, shadows, bloom, anti-aliasing and view distance in Settings.


## Getting started

You'll need:
- Rust (`rust-toolchain.toml` takes care of picking the nightly toolchain and the `wasm32-unknown-unknown` target)
- Trunk

To install Trunk:
```bash
cargo install trunk
```

To play locally, run one of these:
```bash
# in the browser, at http://127.0.0.1:8080
trunk serve

# or as a desktop app
cargo run --release
```

To host it, run `trunk build --release` and serve the `dist` folder.


## On using crates

I try not to pull in crates I don't need, or ones I think I could rebuild and improve on. The Lua VM is an example: I wrote it from scratch instead of binding to C Lua. I will use a crate when:
- I practically can't do without it (Bevy, egui, Rapier)
- Writing it myself would take too much time or effort
- Writing it myself just isn't worth it


## A note on cryptography

Araria doesn't use any cryptography right now. There are no accounts or servers, and your games, projects, settings and saves all stay on your device.
Multiplayer isn't implemented yet. When it is, I'll document here how its connections are secured.


## What makes it different

- Studio is part of the app. Edit a game, press Play to run it right there, then press Stop to get back exactly what you had before.
- Scripts hot reload. Save one while the game is running and only that script reloads. The rest of the game carries on, and each script keeps its `state`.
- It works offline. You can export and import projects as single `.araria` files.


## Contributing

I'm not accepting feature contributions. I will look at refactors of existing code, as long as you clearly list the benefits. I make the final call on what gets merged, at my own discretion.


## AI usage

I used AI extensively on this project. Claude Code (Anthropic's AI coding agent) wrote most of the code, assets, tests and documentation, and I directed and reviewed the work.


# Screenshots
## Home screen
<img width="1440" height="900" alt="The Araria home screen" src="docs/screenshots/home.png" />

## In game
<img width="1890" height="993" alt="Playing the Playground game" src="docs/screenshots/in-game.png" />
