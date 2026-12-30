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

```sh
npm create novajs@latest my-app
```

## How an update works

<img src="./assets/one-change.svg" width="100%" alt="A signal write passes through a memo to one binding, and only that text node on the page changes" />

## Why build with it

- **It stays fast as the page grows.** An update costs what the change costs, not what the page costs.
- **State can change from anywhere.** A setter is a plain function. Call it from a game loop, a WebSocket handler or a worker message.
- **Async is part of the graph.** Loading, pending and optimistic states come from the same signals as everything else.
- **It's small.** A production counter app is about 12 kB gzipped.

## The numbers

Updating a panel of 1,000 live values, median time per frame. Lower is better.

| Values changed per frame | NovaJS | React 19 | NovaJS is |
| :-- | --: | --: | --: |
| 1 | **0.030 ms** | 0.250 ms | **8.3× faster** |
| 100 | **0.070 ms** | 0.370 ms | **5.3× faster** |
| All 1,000 | **0.340 ms** | 0.825 ms | **2.4× faster** |

<sub>Each framework's fastest variant, on an Apple M3 in headless Chromium 161, using production builds and no React Compiler. JavaScript time only. <a href="https://github.com/novajs-org/novajs-perf">See the method and run it yourself</a>.</sub>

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
