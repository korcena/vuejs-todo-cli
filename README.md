# Vue.js To-Do List

A small to-do list app built with Vue 2 and Vue CLI.

## Features

- Add a to-do by typing it and pressing **Enter**
- Tick a to-do's checkbox to mark it done (it shows crossed out)
- Remove a to-do with the red **X**
- See how many to-dos are still unfinished
- Your list survives a page reload. It's saved in the browser's `sessionStorage`, so closing the tab clears it.

## Requirements

- [Node.js](https://nodejs.org/) and npm

This project uses Vue CLI 4 (webpack 4). On **Node.js 17 or newer**, `serve` and `build` fail with `error:0308010C:digital envelope routines::unsupported` unless you enable OpenSSL's legacy provider first:

```bash
export NODE_OPTIONS=--openssl-legacy-provider
```

On Windows PowerShell, use `$env:NODE_OPTIONS="--openssl-legacy-provider"` instead.

## Getting started

Install the dependencies:

```bash
npm install
```

Start the development server, which reloads the page as you edit:

```bash
npm run serve
```

Then open the URL it prints (usually http://localhost:8080).

## Scripts

| Command | What it does |
|---|---|
| `npm run serve` | Starts the development server with hot reload |
| `npm run build` | Builds a minified production version into `dist/` |
| `npm run lint` | Checks the code with ESLint and fixes what it can |

To deploy, run `npm run build` and upload the contents of `dist/` to any static file host.

## Project structure

```
public/
  index.html             HTML page the app is mounted into
src/
  main.js                Creates the Vue app
  App.vue                Holds the list, the unfinished count and saving to sessionStorage
  components/
    EntryInput.vue       Text box for adding a new to-do
    EntryItem.vue        Shows each to-do with its checkbox and remove button
```

## Configuration

See the [Vue CLI configuration reference](https://cli.vuejs.org/config/) to change build or dev server settings.
