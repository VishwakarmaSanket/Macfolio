# Macfolio — An Interactive macOS-Inspired Portfolio

Macfolio is an interactive portfolio experience that brings the familiarity of a macOS desktop to the browser. Built with React and Vite and styled with SCSS, it presents portfolio content through draggable, resizable application windows, a desktop dock, and an interactive terminal.

**Live demo:** [vishwakarmasanket.github.io/Macfolio](https://vishwakarmasanket.github.io/Macfolio/)

**Technical documentation:** [Technical Reference](docs/TECHNICAL_REFERENCE.md) — architecture, window lifecycle, component flows, data contracts, build and deployment details, and known implementation limitations.

## Overview

Instead of presenting projects and experience on a conventional scrolling page, Macfolio opens as a desktop-style environment. Visitors can launch applications from the dock, move and resize windows, and explore different parts of the portfolio through familiar desktop interactions.

### Desktop applications

| Application | Description |
| --- | --- |
| **GitHub** | Browses project cards populated from `src/assets/github.json`. |
| **Notes** | Displays portfolio notes from `public/note.txt`. |
| **Resume** | Embeds the PDF resume from `public/MyResume.pdf`. |
| **Spotify** | Displays an embedded Spotify playlist. |
| **Terminal** | Provides an interactive portfolio shell with commands such as `about`, `skills`, `projects`, and `contact`. |
| **Calendar** | Opens Google Calendar in a new browser tab. |
| **Mail** | Opens a pre-addressed email in the visitor’s configured mail client. |
| **LinkedIn** | Opens the portfolio owner’s LinkedIn profile. |

## Features

- macOS-inspired desktop layout with a top navigation bar and dock
- Dock icons with application launch actions
- Draggable and resizable application windows powered by `react-rnd`
- macOS-style traffic-light close controls
- Glassmorphism, translucent surfaces, blur effects, and dark styling
- Responsive window sizing
- Project cards with images, descriptions, technology tags, repository links, and optional demo links
- Embedded PDF resume viewer and Spotify playlist
- Interactive terminal with portfolio-specific commands
- GitHub Pages deployment using `gh-pages`

## Technology stack

| Technology | Role |
| --- | --- |
| React 19 | UI and component architecture |
| Vite 7 | Development server and build tooling |
| SCSS / Sass | Styling |
| `react-rnd` | Draggable and resizable windows |
| `react-console-emulator` | Interactive terminal |
| `react-syntax-highlighter` | Syntax-highlighted note content |
| `react-markdown` | Markdown rendering support |
| `gh-pages` | GitHub Pages deployment |

## Project structure

```text
.
├── public/
│   ├── doc-icons/             # Dock application icons
│   ├── navbar-icons/          # Top navigation icons
│   ├── MyResume.pdf           # Embedded resume
│   ├── note.txt               # Notes window content
│   └── wallpaper*.jpg         # Desktop wallpapers
├── src/
│   ├── assets/
│   │   └── github.json        # Portfolio project data
│   ├── components/
│   │   ├── Dock.jsx           # Dock and external link actions
│   │   ├── Nav.jsx            # Top navigation bar
│   │   ├── DateTime.jsx       # Live date and time display
│   │   └── windows/
│   │       ├── MacWindow.jsx  # Shared window shell
│   │       ├── Github.jsx     # Project browser
│   │       ├── Note.jsx       # Notes viewer
│   │       ├── Resume.jsx     # Resume viewer
│   │       ├── Spotify.jsx    # Spotify embed
│   │       └── Cli.jsx        # Interactive terminal
│   ├── App.jsx                # Application state and window composition
│   ├── app.scss               # Global desktop styling
│   └── main.jsx               # Application entry point
├── docs/
│   └── TECHNICAL_REFERENCE.md # Detailed developer documentation
├── index.html
├── package.json
└── vite.config.js
```

## How it works

The application state in `App.jsx` tracks whether each internal application window is open. The dock updates this state when a visitor launches an application; each window uses the shared close action to update its own state when dismissed.

The internal applications share the `MacWindow` component, which provides:

- A consistent macOS-style title bar
- A drag handle through the `.nav` element
- Resize handles supplied by `react-rnd`
- A shared close action
- A scrollable content area

External actions such as Calendar, Mail, and LinkedIn open outside the application rather than creating an internal desktop window.

## Getting started

### Requirements

- Node.js 20.19+ or 22.12+
- npm 9 or newer
- A modern browser with support for CSS backdrop filters and embedded content

### Installation

Clone the repository:

```bash
git clone https://github.com/VishwakarmaSanket/Macfolio.git
cd Macfolio
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL printed by Vite, usually [http://localhost:5173](http://localhost:5173).

Vite provides hot module replacement, so changes to React and SCSS files appear without a full manual refresh.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Creates the production build in `dist/`. |
| `npm run preview` | Serves the production build locally for verification. |
| `npm run lint` | Runs ESLint across the project. |
| `npm run deploy` | Builds and publishes `dist/` using `gh-pages`. |

Before deploying, run the checks:

```bash
npm run lint
npm run build
npm run preview
```

## Customization

### Update projects

Edit `src/assets/github.json` to update the projects shown in the GitHub application. Keep the property names aligned with the fields read by `src/components/windows/Github.jsx`.

A project entry follows this general structure:

```json
{
  "id": 1,
  "image": "https://example.com/project-image.jpg",
  "title": "Project title",
  "description": "A short project description.",
  "tags": ["React", "SCSS"],
  "repolink": "https://github.com/owner/repository",
  "demolink": "https://example.com/demo"
}
```

The demo link is optional. Check the component’s data mapping when changing field names; JavaScript property names are case-sensitive.

### Update personal content and links

- Edit `public/note.txt` to change the Notes application content.
- Replace `public/MyResume.pdf` to update the embedded resume.
- Update external links and labels in `src/components/Dock.jsx` and `src/components/Nav.jsx`.
- Update terminal responses and available commands in `src/components/windows/Cli.jsx`.

### Update the visual theme

Global styles are maintained in `src/app.scss`. Component-specific styles are colocated with their components, including:

- `src/components/dock.scss`
- `src/components/nav.scss`
- `src/components/windows/window.scss`
- `src/components/windows/github.scss`
- `src/components/windows/cli.scss`

Desktop background assets are stored in `public/`. Follow the existing public-asset path conventions so assets work in both development and the GitHub Pages deployment.

### Add an application window

1. Create the application component inside `src/components/windows/`.
2. Wrap its content with `MacWindow`.
3. Add an application state flag in `App.jsx`.
4. Render the window conditionally in `App.jsx`.
5. Add a dock icon and launch handler in `Dock.jsx`.
6. Add a colocated SCSS file for application-specific styling.

## Deployment

Macfolio is deployed to GitHub Pages using the `gh-pages` package.

Run:

```bash
npm run deploy
```

The script builds the application and publishes the generated `dist/` directory. Ensure GitHub Pages is configured to serve the deployment branch.

Because this is a project site, Vite’s `base` setting must match the repository path:

```js
base: '/Macfolio/'
```

If the repository name changes again, update the base path and any hardcoded repository or deployment URLs before building and deploying.

## Troubleshooting

### Spotify appears in compact mode

The Spotify embed adapts to the available window height. Enlarge the Spotify window if the playlist is displayed in its compact layout.

### A window opens off-screen

Default window dimensions and coordinates are configured in `src/components/windows/MacWindow.jsx`. Adjust the initial position and dimensions to suit the target screen size.

### The resume does not display

Confirm that `public/MyResume.pdf` exists and that the browser supports embedded PDF documents. The Resume application uses an HTML `<embed>` element.

### External links do not open

Check browser popup permissions and whether a mail client is configured. Calendar, LinkedIn, GitHub, and email actions intentionally open outside the React application.

### Assets work locally but not after deployment

GitHub Pages serves this project from a repository subpath. Use `import.meta.env.BASE_URL` for internal asset paths where appropriate, and verify that asset filenames and letter casing match exactly.

## Known limitations

- Calendar, Mail, LinkedIn, and some terminal commands depend on external services or the visitor’s browser configuration.
- Spotify playback and display depend on Spotify’s iframe embed behavior.
- Window positions are initialized from defaults and are not persisted between page loads.
- The Notes application displays fetched text; it is not an editable note-taking application.
- Macfolio is a portfolio presentation experience, not a full operating-system simulation.

## Author

**Sanket Vishwakarma**

- GitHub: [@VishwakarmaSanket](https://github.com/VishwakarmaSanket)
- LinkedIn: [Sanket Vishwakarma](https://www.linkedin.com/in/sanket-vishwakarma-361224338/)

## License

No license file is currently included in this repository. Add a license if you intend to define permissions for reuse, modification, or redistribution.
