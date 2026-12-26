<div align="center">

# araria

<p align="center">
    <sub>a 3d game platform and creation studio that runs right in your browser. no account required.</sub>
    <br />
    <sub>inspired by roblox and roblox studio.</sub>
</p>

[![rust](https://img.shields.io/badge/language-rust-000000.svg?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![webassembly](https://img.shields.io/badge/target-webassembly-654FF0.svg?style=flat-square&logo=webassembly)](https://webassembly.org/)
[![license](https://img.shields.io/badge/license-mit%20or%20apache--2.0-yellow.svg?style=flat-square)](Cargo.toml)
![prs welcome](https://img.shields.io/badge/prs-welcome-brightgreen.svg?style=flat-square)
![code size](https://img.shields.io/github/languages/code-size/gurmehar-singh-2009/araria-?style=flat-square)
![platform](https://img.shields.io/badge/platform-web%20%7C%20desktop-lightgrey.svg?style=flat-square)
[![stand with ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg)](https://stand-with-ukraine.pp.ua)

</div>

---

> [!note]
> **araria is a work in progress.** there's still plenty i'd like to add and improve.

## what is araria?

araria is a 3d game platform with a built-in creation studio. you can browse and play games, or make your own without needing to install a separate editor or create an account.

the idea is heavily inspired by roblox. give people a place to make games, share them and play together, with the tools all built into one platform.

## features

- a 3d engine built on bevy
  - physics, a character controller, rigged and animated characters, and audio and particles.
  - 42 low-poly models and 33 sound effects, created using the blender and audio pipelines included in the repository.

- lua scripting with a roblox-style api
  - runs on a custom lua 5.4-style virtual machine written entirely in rust.
  - supports events, tweens, on-screen gui, saved progress and hot reloading.

- araria studio, the built-in game editor
  - a 3d editor with move, rotate and scale tools, an explorer, properties inspector and asset browser.
  - a lua editor with syntax highlighting, autocomplete and error markers.
  - a terminal connected directly to the running game.

- a complete platform interface
  - home, discover, store, create, library and settings screens.
  - projects, settings and saves are all stored locally on your device.

## try it

you can [try the live demo here](https://gurmehar-singh-2009.github.io/araria-/).

## performance

a release webassembly build (`trunk build --release`) is around 40 mb before compression, with another 3.4 mb of assets.

there are a few graphics settings available for devices that struggle to run it. you can adjust quality, shadows, bloom, anti-aliasing and view distance from settings. if your device still can't handle it, then i'm sorry, but i can't do much more :(

## running locally

you'll need:
- rust (the included `rust-toolchain.toml` handles the nightly toolchain and `wasm32-unknown-unknown` target).
- [trunk](https://trunkrs.dev/).

install trunk with cargo:

```bash
cargo install trunk
```

once everything is set up, you can run araria in your browser or as a desktop app:

```bash
# start a local browser build at http://127.0.0.1:8080
trunk serve

# run as a desktop app
cargo run --release
```

to build a version you can host yourself:

```bash
trunk build --release
```

this generates a `dist` directory containing everything you need to serve.

## ai usage

ai played a pretty big role in building araria. i used claude code (anthropic's ai coding agent) extensively. it wrote most of the code, assets, tests and documentation.

i directed the work, reviewed the output and made decisions about how the project should fit together.

# screenshots

## home screen

<img width="1440" height="900" alt="the araria home screen" src="docs/screenshots/home.png" />

## in game

<img width="1890" height="993" alt="playing the playground game" src="docs/screenshots/in-game.png" />
