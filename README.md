# Macfolio

**A macOS-inspired portfolio, reimagined as an interactive desktop experience.**

Macfolio turns a traditional portfolio into a browser-based desktop. Visitors can launch apps from a dock, open draggable and resizable windows, browse projects, view a resume, and explore an interactive terminal — all within a familiar macOS-inspired interface.

<p align="center">
  <a href="https://vishwakarmasanket.github.io/Macfolio/"><strong>Explore the live demo →</strong></a>
</p>

<!--
  SHOWCASE MEDIA — add your files under docs/assets/ and uncomment the relevant block.

  Suggested files:
  - docs/assets/macfolio-desktop.png
  - docs/assets/macfolio-projects.png
  - docs/assets/macfolio-terminal.png
  - docs/assets/macfolio-resume.png
  - docs/assets/macfolio-demo-thumbnail.png

  Recommended screenshot size: 1600 × 1000 px (16:10).
-->

<!--
<p align="center">
  <img src="docs/assets/macfolio-desktop.png" alt="Macfolio desktop overview" width="100%">
</p>
-->

## Preview

The screenshots and walkthrough below are reserved for future showcase media. Add screenshots to `docs/assets/`, then uncomment and update the image paths.

| Desktop overview | Project browser |
| --- | --- |
| <!-- Add macfolio-desktop.png here --> | <!-- Add macfolio-projects.png here --> |

### Product walkthrough

<!--
  VIDEO OPTION 1 — YouTube / Loom:
  Replace VIDEO_URL and THUMBNAIL_PATH, then uncomment.

  <p align="center">
    <a href="VIDEO_URL">
      <img src="docs/assets/macfolio-demo-thumbnail.png"
           alt="Watch the Macfolio product walkthrough"
           width="85%">
    </a>
    <br>
    <em>Watch the Macfolio walkthrough</em>
  </p>

  VIDEO OPTION 2 — GitHub-hosted video:
  Upload an MP4 to a GitHub issue or discussion to obtain a hosted video URL,
  then link to it here. A linked thumbnail is the most portable README option.
-->

## What you can explore

Macfolio presents portfolio content through desktop-style applications:

| Application | What it does |
| --- | --- |
| **GitHub** | Displays project cards using data from `src/assets/github.json`. |
| **Notes** | Shows portfolio notes from `public/note.txt`. |
| **Resume** | Displays the PDF resume from `public/MyResume.pdf`. |
| **Spotify** | Embeds a Spotify playlist. |
| **Terminal** | Offers portfolio commands such as `about`, `skills`, `projects`, and `contact`. |
| **Calendar** | Opens Google Calendar in a new browser tab. |
| **Mail** | Opens a pre-addressed email in the visitor’s configured mail client. |
| **LinkedIn** | Opens the portfolio owner’s LinkedIn profile. |

## Highlights

- **Desktop-like interaction:** launch applications from a dock and manage multiple windows.
- **Window controls:** drag, resize, and close internal application windows.
- **macOS-inspired visuals:** translucent surfaces, glass effects, blur, and dark styling.
- **Project showcase:** browse project imagery, descriptions, technology tags, and repository or demo links.
- **Built-in portfolio tools:** view a resume, read notes, open a playlist, and use the interactive terminal.
- **Responsive layout:** window sizing adapts to available screen space.

## Built with

| Technology | Purpose |
| --- | --- |
| React 19 | UI and component architecture |
| Vite 7 | Development server and production build |
| SCSS / Sass | Styling |
| `react-rnd` | Draggable and resizable windows |
| `react-console-emulator` | Interactive terminal |
| `react-syntax-highlighter` | Syntax-highlighted note content |
| `react-markdown` | Markdown rendering support |
| `gh-pages` | GitHub Pages deployment |

## Run locally

### Prerequisites

- Node.js 20.19+ or 22.12+
- npm 9 or newer

### Setup

```bash
git clone https://github.com/VishwakarmaSanket/Macfolio.git
cd Macfolio
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Builds the production app into `dist/`. |
| `npm run preview` | Serves the production build locally. |
| `npm run lint` | Runs ESLint. |
| `npm run deploy` | Builds and publishes the site using `gh-pages`. |

Before deploying, run:

```bash
npm run lint
npm run build
npm run preview
```

## Project structure

```text
.
├── public/
│   ├── doc-icons/              # Dock application icons
│   ├── navbar-icons/           # Top navigation icons
│   ├── MyResume.pdf            # Embedded resume
│   ├── note.txt                # Notes window content
│   └── wallpaper*.jpg          # Desktop wallpapers
├── src/
│   ├── assets/
│   │   └── github.json         # Portfolio project data
│   ├── components/
│   │   ├── Dock.jsx            # Dock and external link actions
│   │   ├── Nav.jsx             # Top navigation bar
│   │   ├── DateTime.jsx        # Live date and time display
│   │   └── windows/
│   │       ├── MacWindow.jsx   # Shared window shell
│   │       ├── Github.jsx      # Project browser
│   │       ├── Note.jsx        # Notes viewer
│   │       ├── Resume.jsx      # Resume viewer
│   │       ├── Spotify.jsx     # Spotify embed
│   │       └── Cli.jsx         # Interactive terminal
│   ├── App.jsx                 # Application state and window composition
│   ├── app.scss                # Global desktop styling
│   └── main.jsx                # Application entry point
├── .github/
│   └── workflows/
│       └── deploy.yml          # Builds and deploys to GitHub Pages
├── docs/
│   └── TECHNICAL_REFERENCE.md  # Detailed developer documentation
├── index.html
└── vite.config.js
```

## How it works

The application state in `App.jsx` tracks which internal windows are open. The dock updates that state when an application is launched, and each window uses the shared close action to dismiss itself.

Internal applications use the shared `MacWindow` component, which provides a consistent title bar, drag handle, resize behavior through `react-rnd`, close control, and scrollable content area.

External actions — such as Calendar, Mail, and LinkedIn — open outside the application rather than creating an internal window.

For a deeper explanation of the architecture, component responsibilities, data contracts, and implementation details, see the [Technical Reference](docs/TECHNICAL_REFERENCE.md).

## Customize the portfolio

### Add or update projects

Edit `src/assets/github.json`. Each project entry should match the fields consumed by `src/components/windows/Github.jsx`.

Example:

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

The demo link is optional. Keep property names consistent with the component’s data mapping because JavaScript property names are case-sensitive.

### Update personal content

- Replace `public/MyResume.pdf` to update the resume.
- Edit `public/note.txt` to update the Notes application.
- Update external links and labels in `src/components/Dock.jsx` and `src/components/Nav.jsx`.
- Update terminal commands and responses in `src/components/windows/Cli.jsx`.

### Customize the appearance

Global styles are in `src/app.scss`. Component styles are colocated with their components, including the dock, navigation, and individual window styles. Desktop wallpaper assets are stored in `public/`.

## Deployment

Macfolio is automatically built and deployed to **GitHub Pages** with GitHub Actions.

### Automatic deployment

The workflow is defined in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). Whenever code is pushed to `main` (or the workflow is started manually), it:

1. Checks out the repository.
2. Sets up Node.js 22.
3. Installs the locked dependencies with `npm ci`.
4. Creates the production build with `npm run build`.
5. Publishes the contents of `dist/` to the `gh-pages` branch.

To enable GitHub Pages for the repository, open **Settings → Pages** and configure:

- **Source:** Deploy from a branch
- **Branch:** `gh-pages`
- **Folder:** `/ (root)`

The Vite base path in `vite.config.js` must match the repository name so that generated asset URLs work on the project site:

```js
base: '/Macfolio/'
```

After pushing changes to `main`, check the [GitHub Actions workflow runs](https://github.com/VishwakarmaSanket/Macfolio/actions/workflows/deploy.yml) for build and deployment status.

### Manual deployment (optional)

The repository also retains the `gh-pages` package and `npm run deploy` script for manual publishing:

```bash
npm run deploy
```

Live site: [https://vishwakarmasanket.github.io/Macfolio/](https://vishwakarmasanket.github.io/Macfolio/)

## Known limitations

- Calendar, Mail, LinkedIn, and some terminal commands rely on external services or the visitor’s browser configuration.
- Spotify’s playback and layout depend on the Spotify embed.
- Window positions start from configured defaults and are not persisted between page loads.
- The Notes application displays text; it is not an editable note-taking application.
- Macfolio is a portfolio presentation experience, not a full operating-system simulation.

## Documentation

- [Technical Reference](docs/TECHNICAL_REFERENCE.md)

## Author

**Sanket Vishwakarma**

## License

No license file is currently included. Add a license if you intend to define permissions for reuse, modification, or redistribution.
