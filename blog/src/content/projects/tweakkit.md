---
title: 'TweakKit'
description: 'A Swift library for changing values in a running iOS app without rebuilding it. Register a value as a tweak, then adjust it live from a web terminal or let an agent do it through a built-in MCP server.'
category: 'Developer Tool'
technologies: ['Swift', 'Swift Package Manager', 'iOS', 'macOS', 'MCP', 'WebSocket']
image: '/assets/img/tweakkit/icon.png'
github: 'https://github.com/devandanger/TweakKit'
featured: true
status: 'in-progress'
startDate: 2026-01-03
---

## What is TweakKit?

A lot of app work is deciding what a number should be. How fast the missile flies, how long the animation takes, how much padding the card gets. Every guess costs a rebuild, a relaunch, and a walk back through the app to the screen you were looking at. By the time you're there, you've half forgotten what the last value felt like.

TweakKit takes the rebuild out of that loop. You mark a value as a tweak, run the app in a debug build, and change the value while the app is still running. The app stays exactly where it was, so you see the change on the screen you were already looking at.

There are two ways in: a terminal in your browser for when you're doing the tweaking, and an MCP server for when an agent is.

## Define a tweak

A tweak is a typed value with a key, a default, and optional limits. It registers itself the moment it's created.

```swift
import TweakKitCore

let cornerRadius = Tweak<Double>(
    "ui.cornerRadius",
    defaultValue: 12,
    constraints: TweakConstraints(min: 0, max: 40, step: 1)
)

cornerRadius.currentValue // 12 until someone changes it
```

- **Typed values:** `String`, `Int`, `Double`, and `Bool`.
- **Constraints:** a minimum, maximum, and step, checked on every change, so a typo can't push a value somewhere the app can't handle.
- **In memory only:** overrides are never written to disk. Relaunch the app and every tweak is back to its default.
- **Change events:** observers hear about every change, with the old value, the new value, and where it came from.
- **History:** the last change and a short log of recent ones are kept, so you can see how you got to the current state.

## The web terminal

`TweakKitServer` runs a small web server inside the app. Start it and it prints a URL; open that in a browser and you get a terminal connected to the running app over a WebSocket.

```swift
import TweakKitServer

let server = TweakKitServer()
try server.start(port: 8080, networkMode: .localhostOnly)
```

The commands are deliberately few:

| Command | What it does |
| --- | --- |
| `list [filter]` | Show every tweak, or the ones matching a filter |
| `get <key>` | Show one tweak's value, default, and limits |
| `set <key> <value>` | Change a value in the running app |
| `reset <key>` / `reset-all` | Go back to the defaults |
| `last` / `history [n]` | See what changed recently |
| `watch [key]` | Stream changes as they happen |

## The MCP server

`TweakKitMCP` puts an [MCP](https://modelcontextprotocol.io) server in the app as well, so an agent like Claude Code can read and change tweaks directly.

```swift
import TweakKitMCP

let mcp = TweakKitMCPServer()
try mcp.start() // localhost:8090, debug builds only
```

On start it prints a ready-to-paste `claude mcp add` command. After that the agent has six tools: `list_tweaks`, `get_tweak`, `set_tweak`, `reset_tweak`, `reset_all_tweaks`, and `get_tweak_history`. Changes made this way are recorded with the source `mcp`, so the history shows which changes were yours and which were the agent's.

This is the part that suits agentic engineering. An agent can be told "the missiles feel too slow" in general terms and try a few values, or be told exactly which key to set to what. Either way it gets to experiment on the live app instead of editing a constant and waiting on a build to find out whether it was right.

## Built to stay out of release builds

- **Debug only by default.** Both servers refuse to start outside a debug build unless you explicitly allow it, for something like an internal TestFlight build.
- **Token on every request.** Each server generates a token at startup and rejects anything that doesn't carry it.
- **Localhost by default.** That covers the simulator and Mac apps. A LAN mode lets a Mac reach an app running on a physical device over Wi-Fi.

## In practice: Space Robokai

<img src="/assets/img/tweakkit/space-robokai-icon.png" alt="Space Robokai app icon" width="160" height="160" />

Space Robokai is a 2D space game I'm building for iPhone, iPad, and Apple TV, where up to eight nearby players share one world. It's the kind of project TweakKit is for, because how a game feels comes down to its numbers:

- The computer's gunner holds its post 200 units away and fires at most once every 0.7 seconds.
- Homing missiles fly at 240 units a second and burst after 3 seconds.
- A force field holds 3 seconds of energy and recharges in 1.5.
- Each difficulty has its own turn rate, acceleration, and top speed.

None of those can be judged by reading the code. You have to fly against them. And the interesting moments are deep in the game: several levels into a run, mid-dogfight, with the ships you picked. A rebuild throws all of that away and sends you back to the title screen.

With values like these registered as tweaks, the game keeps running while they change. Slow the missiles, fly another pass, nudge them back up. Or hand the tuning to an agent and have it work through a few options while you play. The feedback arrives in seconds, in the exact situation you were testing.

## What's next

- A SwiftUI property wrapper, so a view can read a tweak and redraw itself when the value changes.
- A small example app that shows the whole loop in under a minute.
