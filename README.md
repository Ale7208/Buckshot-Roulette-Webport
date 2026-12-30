# Buckshot Roulette Webport

> A browser-based port of **Buckshot Roulette**, the indie horror strategy game created by Mike Klubnika.

## About This Repository

This repository contains a web build of Buckshot Roulette that runs directly in a modern browser. The game is built with the Godot engine and uses JavaScript and WebAssembly to run the client.

The project is based on the webport published by [Stratus-Games](https://github.com/Stratus-Games/Buckshot-NEWEST-Port), with this repository maintained by [Ale7208](https://github.com/Ale7208).

## How It Works

The browser loader prepares the game files before starting the Godot runtime.

To reduce peak memory use during the initial download, the large runtime files are split into smaller chunks:

- The WebAssembly binary is downloaded in 2 parts.
- The game data package is downloaded in 37 parts.
- The loader downloads missing chunks sequentially and stores them in the browser's IndexedDB.
- Once the chunks are available, the loader streams them to the Godot runtime.

There are 39 chunks in total. Previously cached chunks can be reused on later visits, so a repeat visit may not need to download everything again.

## Requirements

- A recent desktop browser.
- JavaScript and WebAssembly enabled.
- IndexedDB enabled in the browser.
- Enough available storage for the game's downloaded data.
- A stable Internet connection for the initial download.

The game data package is large, so the first load can take time and use substantial browser storage. Performance depends on your CPU, GPU, available memory, browser and operating system.

## Browser Compatibility

The webport is intended for modern desktop browsers with WebAssembly and IndexedDB support.

| Browser | Compatibility |
|---|---|
| Google Chrome | Recommended |
| Microsoft Edge | Recommended |
| Mozilla Firefox | Expected to work |
| Other modern browsers | Not guaranteed |

Actual performance and compatibility may vary by device and browser version.

## Game Information

| Feature | Details |
|---|---|
| Game | Buckshot Roulette |
| Creator | Mike Klubnika |
| Project type | Browser webport |
| Engine | Godot |
| Platform | Web browser |
| Runtime | JavaScript and WebAssembly |
| Local cache | IndexedDB |

## Project Structure

- `index.html` — page layout, loading screen and chunked asset loader.
- `assets/BR-MPsupport.js` — Godot JavaScript runtime.
- `assets/BR-MPsupport.wasm.part1` and `part2` — split WebAssembly binary.
- `assets/BR-MPsupport.pck.part01` through `part37` — split game data package.
- `assets/BR-MPsupport.png` — loading screen artwork.
- `assets/BR-MPsupport.icon.png` — browser icon.
- `assets/BR-MPsupport.apple-touch-icon.png` — touch icon.
- `assets/GitHub-logo.svg` — GitHub logo asset.

Keep the asset filenames and directory structure unchanged. The loader expects these exact paths and names.

## Updating and Browser Storage

The webport files are updated when changes are committed to the repository and published by its hosting platform.

The browser stores downloaded chunks in IndexedDB. If you clear the site's stored data, use private browsing, or switch to another browser profile, the game may need to download its files again.

A downloaded copy or fork does not update automatically. Use the latest repository files when updating a local copy.

## Troubleshooting

**The game remains on the loading screen:** The initial download may still be running. Wait for it to finish and check your Internet connection.

**A chunk download fails:** Reload the page and check whether your network or browser is blocking requests to the repository's asset files.

**The game does not start:** Update your browser and verify that JavaScript, WebAssembly and IndexedDB are enabled.

**The browser reports a storage error:** Make sure the browser has enough available site storage. Private browsing modes may restrict persistent storage.

**The game runs slowly:** Close other demanding applications and browser tabs. Performance depends on the device's processor, graphics hardware and available memory.

**The loader starts downloading everything again:** The browser may have cleared or restricted IndexedDB storage. Allow site data for the webport to be stored.

**Changes are not appearing:** Force-refresh the page with `Ctrl + F5`.

## Reporting Bugs

If you encounter a webport issue, open an issue in this repository. Include:

- Your browser and version.
- Your operating system and device.
- What happened and what you expected to happen.
- Any relevant browser-console errors.
- A screenshot, when it helps explain the problem.

Please report webport-specific problems here. Issues with the original game should be distinguished from problems introduced by the browser port.

## Credits and Disclaimer

- **Mike Klubnika:** Creator of the original Buckshot Roulette.
- **Stratus-Games:** Publisher of the source webport project.
- **Ale7208:** Maintainer of this repository and its browser build.

Buckshot Roulette, its name, artwork and other original game assets belong to their respective rights holders. This is an unofficial community webport and is not affiliated with, endorsed by, or supported by Mike Klubnika.
