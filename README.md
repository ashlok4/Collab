# Collab

Collab is a lightweight static web app, a clean starting point for a collaborative project. It has no build step and no dependencies, so you can open it in a browser and start working.

## Features

- Simple, dependency-free setup (plain HTML and JavaScript)
- A welcome page that greets visitors with "Hello, world!"
- A custom SVG favicon
- A console log from `index.js` that confirms the script loaded

## Project Structure

| File          | Description                                              |
| ------------- | -------------------------------------------------------- |
| `index.html`  | Main page: layout, title, and welcome message            |
| `index.js`    | Client-side script loaded by the page                    |
| `favicon.svg` | Icon shown in the browser tab                            |
| `.github/`    | GitHub Actions workflows (Claude Code assistance/review) |

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/ashlok4/Collab.git
   cd Collab
   ```
2. Open `index.html` in your browser, or serve the folder locally:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit <http://localhost:8000>.

## Contributing

1. Create a branch for your change.
2. Make your edits and test them in the browser.
3. Open a pull request describing what you changed and why.

Issues and suggestions are welcome.
