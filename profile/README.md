<p align="center">
  <a href="https://novajs-site.vercel.app"><img src="https://raw.githubusercontent.com/novajs-org/NovaJS/main/assets/banner.png" width="600" alt="NovaJS" /></a>
</p>

<p align="center">
  <b>A fine-grained reactive UI framework.</b><br />
  JSX compiles to real DOM, components run once, and only the code that reads changed state runs again.
</p>

<p align="center">
  <a href="https://novajs-site.vercel.app">Website</a> ·
  <a href="https://novajs-site.vercel.app/docs">Docs</a> ·
  <a href="https://stackblitz.com/github/novajs-org/NovaJS/tree/main/packages/create-novajs/templates/basic">Try it in the browser</a> ·
  <a href="https://gullstone-light.vercel.app">Play the demo game</a> ·
  <a href="https://www.npmjs.com/package/@nova_js/core">npm</a>
</p>

```sh
npm create novajs@latest my-app
```

## Why NovaJS

- **No virtual DOM.** When a value changes, NovaJS updates the one text node or attribute that reads it.
- **Components run once.** Nothing re-renders, so there are no dependency arrays to get wrong.
- **State can change from anywhere.** Call a setter from a game loop, a WebSocket handler or an event, and the UI follows.
- **Small.** A production counter app is about 12 kB gzipped.
- **Full stack when you need it.** Streaming SSR, server functions, a typed router and a native compiler written in Rust.

## Repositories

| Repository | What it is |
| :-- | :-- |
| [**NovaJS**](https://github.com/novajs-org/NovaJS) | The framework, compiler, router and project generator |
| [**novajs-site**](https://github.com/novajs-org/novajs-site) | The website and docs |
| [**novajs-perf**](https://github.com/novajs-org/novajs-perf) | Benchmarks you can run yourself, with the raw results |

## Get involved

New here? Pick a [good first issue](https://github.com/novajs-org/NovaJS/labels/good%20first%20issue), read the [contributing guide](https://github.com/novajs-org/NovaJS/blob/main/CONTRIBUTING.md), or ask a question in [Discussions](https://github.com/novajs-org/NovaJS/discussions).
