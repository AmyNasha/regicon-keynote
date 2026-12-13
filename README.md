# RegICON keynote slides

Generative AI for under-resourced languages: lessons from Malay.

These are web slides made with [Slidev](https://sli.dev). The slides and speaker notes are in `slides.md`, the look is in `style.css`.

## Preview on your laptop

1. Install Node.js (the LTS version) from nodejs.org.
2. Open a terminal in this folder and run:

   ```
   npm install
   ```

3. Start the preview:

   ```
   npm run dev
   ```

   The slides open in your browser. Press the right arrow or space to move on; each click reveals the next point.
   Open the presenter view (with your speaker notes and a timer) from the menu at the bottom left, or add `/presenter` to the address.

## Put it online with GitHub Pages

1. Create a new repository on GitHub and push this folder to it (the `main` branch).
2. In the repository, open **Settings > Pages** and set **Source** to **GitHub Actions**.
3. The workflow in `.github/workflows/deploy.yml` builds and publishes the slides on every push. You can watch it under the **Actions** tab.
4. The slides then appear at `https://your-username.github.io/your-repo-name/`.

Links to single slides look like `.../your-repo-name/#/5`, so they work on GitHub Pages without extra setup.

## Editing

- Each slide in `slides.md` starts after a line with `---`.
- Speaker notes are the `<!-- ... -->` block at the end of each slide.
- `v-click` on an element makes it appear on the next click. Remove it to show the element straight away.
- `class: tint` gives a slide the light grey background used for the cover, opening, section and closing slides.
- Still to fill in: your name and title on the cover and the last slide, and the pilot results on the two template slides.

## Fonts

Headings use Archivo, body text Literata, and the Jawi example Noto Naskh Arabic. They load from Google Fonts, so the slides need an internet connection to show them; without one they fall back to Arial and Georgia.
