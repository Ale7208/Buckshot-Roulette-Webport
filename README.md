# Buckshot Roulette Webport

> A browser-based version of Buckshot Roulette that runs through a modern web browser.

## Play Online

The hosted version will be available here after deployment:

**https://buckshot-roulette-webport.pages.dev**

## About This Repository

This repository contains a webport build based on the project published by [Stratus-Games](https://github.com/Stratus-Games/Buckshot-NEWEST-Port).

The game runs in the browser using HTML, JavaScript and WebAssembly. Its large data files are split into smaller parts and downloaded sequentially. The first load can take a while and requires a stable Internet connection.

## Requirements

- A modern, up-to-date web browser.
- JavaScript and WebAssembly enabled.
- A stable Internet connection for the initial download.
- A device with sufficient memory and graphics performance.

Performance and compatibility depend on the browser, operating system and hardware. Lower-powered devices may experience reduced performance or may not be compatible.

## Project Structure

- `index.html` — page layout and game loader.
- `assets/` — game runtime, icons and split data files.

## Loading and Storage

The loader downloads the WASM and PCK parts sequentially and stores them in the browser's IndexedDB database. This reduces simultaneous downloads and allows previously downloaded parts to be reused on later visits.

The initial load requires an Internet connection. Browser storage limits, private browsing or cleared site data can require files to be downloaded again. Offline availability is not guaranteed.

## Troubleshooting

**The game remains on the loading screen:** Wait for the initial download to finish and check your Internet connection.

**The game does not start:** Update your browser and verify that JavaScript and WebAssembly are enabled.

**The game runs slowly:** Close other applications and try a device with more available memory and graphics performance.

**The loader reports a download error:** Reload the page and check whether your network or browser is blocking the requested files.

**Changes are not appearing:** Force-reload the page with Ctrl + F5 or clear the site's stored data.

## Game Information

| Feature | Details |
|---|---|
| Name | Buckshot Roulette |
| Type | Webport |
| Platform | Web browser |
| Technologies | HTML5, JavaScript, WebAssembly, IndexedDB |

## Credits and Disclaimer

- **Mike Klubnika:** Creator of the original Buckshot Roulette.
- **Stratus-Games:** Publisher of the source webport project.
- **Ale7208:** Maintainer of this repository.

Buckshot Roulette and its related assets belong to their respective rights holders. This is an unofficial webport and is not affiliated with, endorsed by, or supported by the original game's creator.
