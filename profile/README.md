<p align="center">
  <a href="https://novajs-site.vercel.app"><img src="https://raw.githubusercontent.com/novajs-org/novajs-site/main/screenshots/home-desktop.webp" width="100%" alt="The NovaJS website: Change one thing. Update one thing." /></a>
</p>

<h1 align="center">The UI framework that touches only what changed</h1>

<p align="center">
  NovaJS compiles JSX to real DOM and connects each value to the exact spot that shows it.<br />
  Components run once. When state changes, only the code that reads it runs again.
</p>

<p align="center">
  <a href="https://novajs-site.vercel.app"><b>Website</b></a> ·
  <a href="https://novajs-site.vercel.app/docs"><b>Docs</b></a> ·
  <a href="https://stackblitz.com/github/novajs-org/NovaJS/tree/main/packages/create-novajs/templates/basic"><b>Open in StackBlitz</b></a> ·
  <a href="https://gullstone-light.vercel.app"><b>Play the demo game</b></a> ·
  <a href="https://www.npmjs.com/package/@nova_js/core"><b>npm</b></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@nova_js/core"><img src="https://img.shields.io/npm/v/@nova_js/core?style=for-the-badge&label=%40nova_js%2Fcore&labelColor=0D1117&color=D08C05" alt="npm version" /></a>
  <a href="https://github.com/novajs-org/NovaJS"><img src="https://img.shields.io/badge/Source-0D1117?style=for-the-badge&logo=github&logoColor=00FFFF" alt="NovaJS source" /></a>
  <a href="https://gullstone-light.vercel.app"><img src="https://img.shields.io/badge/Play%20the%20demo%20game-0D1117?style=for-the-badge&logo=threedotjs&logoColor=00FFFF" alt="Play Gullstone Light, a game built with NovaJS" /></a>
  <a href="https://github.com/novajs-org/novajs-perf"><img src="https://img.shields.io/badge/Benchmarks-0D1117?style=for-the-badge&logo=speedtest&logoColor=00FFFF" alt="NovaJS benchmarks" /></a>
</p>

```sh
npm create novajs@latest my-app
```

**What's inside:** signals and stores · streaming SSR and hydration · server functions · typed router · native JSX compiler in Rust

## How an update works

<img src="./assets/one-change.svg" width="100%" alt="A signal write passes through a memo to one binding, and only that text node on the page changes" />

## Why build with it

- **It stays fast as the page grows.** An update costs what the change costs, not what the page costs.
- **State can change from anywhere.** A setter is a plain function. Call it from a game loop, a WebSocket handler or a worker message.
- **Async is part of the graph.** Loading, pending and optimistic states come from the same signals as everything else.
- **It's small.** A production counter app is about 12 kB gzipped.

## Results against React 19

<table align="center" width="100%">
  <tr>
    <td align="center" width="33%"><h2>8.3× faster</h2><sub>updating 1 value in a 1,000-value panel</sub></td>
    <td align="center" width="33%"><h2>5.8× smaller</h2><sub>counter app: 11.7 kB vs 67.5 kB, gzipped</sub></td>
    <td align="center" width="33%"><h2>3.3 µs</h2><sub>of CPU per frame inside a live WebGL game</sub></td>
  </tr>
</table>

Median time per frame to update the panel, lower is better:

| Values changed per frame | NovaJS | React 19 | NovaJS is | Vanilla DOM (the floor) |
| :-- | --: | --: | --: | --: |
| 1 | **0.030 ms** | 0.250 ms | **8.3× faster** | 0.010 ms |
| 100 | **0.070 ms** | 0.370 ms | **5.3× faster** | 0.030 ms |
| All 1,000 | **0.340 ms** | 0.825 ms | **2.4× faster** | 0.150 ms |

<sub>Each framework's fastest variant. Apple M3, headless Chromium 161, production builds, React without the React Compiler. JavaScript time only. <a href="https://github.com/novajs-org/novajs-perf">Method, raw data and caveats</a>.</sub>

<details>
<summary><b>See the full benchmark chart</b></summary>
<br />
<p align="center">
  <a href="https://github.com/novajs-org/novajs-perf">
    <img src="https://raw.githubusercontent.com/novajs-org/novajs-perf/main/images/detail-1-update-cost.png" width="620" alt="Bar chart of update cost per frame for NovaJS, React and vanilla DOM at 1, 100 and 1,000 changed values" />
  </a>
</p>
</details>

## See it running

<table>
  <tr>
    <td width="50%"><a href="https://novajs-site.vercel.app"><img src="https://raw.githubusercontent.com/novajs-org/novajs-site/main/screenshots/live-code.webp" alt="Live code demo with the lines that ran highlighted" /></a></td>
    <td width="50%"><a href="https://novajs-site.vercel.app"><img src="https://raw.githubusercontent.com/novajs-org/novajs-site/main/screenshots/compare.webp" alt="The same star field in React and NovaJS, counting how many components run for one change" /></a></td>
  </tr>
  <tr>
    <td valign="top"><b>Watch the code run.</b> The site highlights the lines that ran for each click.</td>
    <td valign="top"><b>The same sky, built twice.</b> Change one star and count the components that run.</td>
  </tr>
  <tr>
    <td><a href="https://novajs-site.vercel.app"><img src="https://raw.githubusercontent.com/novajs-org/novajs-site/main/screenshots/control-room.webp" alt="NovaJS controls over a live 3D observatory scene" /></a></td>
    <td><a href="https://novajs-site.vercel.app"><img src="https://raw.githubusercontent.com/novajs-org/novajs-site/main/screenshots/telescope.webp" alt="A telescope demo showing async loading without flicker" /></a></td>
  </tr>
  <tr>
    <td valign="top"><b>UI over a 3D scene.</b> Three.js draws the world, NovaJS draws the controls.</td>
    <td valign="top"><b>Waiting, without the flicker.</b> The old view stays until the new one is ready.</td>
  </tr>
</table>

## What's in the stack

<img src="./assets/stack.svg" width="100%" alt="The NovaJS stack: a Rust compiler, a signal graph, a DOM runtime and a server layer" />

| Repository | What we're building there |
| :-- | :-- |
| [**NovaJS**](https://github.com/novajs-org/NovaJS) | The framework: signals, DOM runtime, Rust compiler, Vite plugin, router and project generator |
| [**novajs-site**](https://github.com/novajs-org/novajs-site) | The website and docs, where every live demo is a real NovaJS component |
| [**novajs-perf**](https://github.com/novajs-org/novajs-perf) | The benchmarks, with scripts and raw results |

## Build it with us

Start with a [good first issue](https://github.com/novajs-org/NovaJS/labels/good%20first%20issue), read the [contributing guide](https://github.com/novajs-org/NovaJS/blob/main/CONTRIBUTING.md), or ask in [Discussions](https://github.com/novajs-org/NovaJS/discussions).
