# X (Twitter) UI Clone 
### Recreating Twitter, because apparently buying the bird wasn't enough.

A responsive front-end clone of the X (formerly Twitter) homepage, built using HTML and Tailwind CSS.

Same dark theme, familiar timeline, trending topics, and the iconic blue-button energy. Just without the billionaire drama.

Live Demo: https://x-clonee-mu.vercel.app/

## Features

- **Responsive Sidebar:** Navigation that adapts to your screen size.
- **Timeline Feed:** Posts, images, videos, and familiar X-style layouts.
- **Post Composer:** A place to express thoughts nobody asked for.
- **Sticky Navigation:** Headers and sidebars that refuse to leave.
- **Post Actions:** Like, comment, share, and other familiar controls.
- **Follow Buttons:** Make new internet friends.
- **Trending Topics:** Discover what the internet is arguing about today.
- **Account Suggestions:** Because apparently you need more people to follow.
- **Mobile Navigation:** Bottom navigation and a floating post button.
- **Dark UI:** For people whose screens are permanently allergic to light.

## Tech Stack

- **HTML5** – The skeleton of the entire operation.
- **Tailwind CSS 4** – Making things look good without writing a thousand CSS rules.
- **Vanilla CSS** – For those moments when Tailwind isn't enough.
- **Vite** – Fast development server and build tooling.
- **Google Fonts & Material Symbols** – Because typography and icons matter.

## Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

### 2. Install dependencies

```bash
npm install
```

Let npm bring all the necessary packages to the party.

### 3. Start the development server

```bash
npm run dev
```

Vite will provide a local URL, usually:

```text
http://localhost:5173
```

Open it in your browser and enjoy your very own X experience.

### 4. Build Tailwind CSS

```bash
npm run build
```

Because even CSS needs a production phase.

## Responsive Design

The layout adapts to different screen sizes:

| Screen Size | Behaviour |
|---|---|
| Below 501px | Mobile navigation and floating post button |
| 501px+ | Icon sidebar and desktop-style feed |
| 1080px+ | Right sidebar appears |
| 1265px+ | Expanded sidebar with labels and profile area |

One interface. Multiple screen sizes. No unnecessary drama.

## Project Structure

```text
.
├── index.html          # Main page. The star of the show.
├── css/
│   ├── input.css       # Tailwind source styles.
│   └── output.css      # Generated CSS.
├── img/                # Images doing all the visual heavy lifting.
├── mp4/                # Video assets.
├── package.json        # Project dependencies and scripts.
└── README.md           # You're reading it. Congratulations.
```

## Development Notes

- Internet access may be required for external images and fonts.
- The interface is primarily a static UI recreation.
- Buttons and navigation currently use placeholder links.
- Tailwind CSS is loaded through the CDN in `index.html`, with local CSS files also available for a CLI workflow.

## License

ISC License.

---

## The Goal

Recreate the familiar X homepage experience using modern front-end technologies.

**No algorithms. No arguments. No breaking news. Just pixels pretending to be a social network.**

*Post responsibly. Or don't. It's just a clone.*
