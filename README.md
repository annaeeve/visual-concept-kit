# visual-concept-kit

A tiny, dependency-free JavaScript kit for the first step of visual concept planning: one click generates a harmonious **color palette** and a set of **mood keywords** to spark a direction for editorial, fashion, and brand visuals.

## Features
- Random 5-color palettes built from color-harmony schemes (analogous, complementary, triadic, monochrome, split complementary)
- 4 random mood keywords with every generation (for example: `dreamy`, `editorial`, `nostalgic`, `bold`)
- Click any swatch to copy its hex code
- **Copy palette** button to copy all five hex codes at once
- Press the spacebar to generate a new concept
- Single `index.html` file — no build step, no dependencies

## Usage
1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Press **Generate new concept** (or the spacebar) until a palette and keyword set fits the mood you are exploring.
4. Click a swatch to copy its hex code, or use **Copy palette** to take the whole palette into Photoshop, Figma, or your concept document.

## How it works
The generator picks a random base hue and a harmony scheme, then derives five colors with stepped lightness so the palette always contains a usable range from deep to light. Mood keywords are drawn from a curated list in the script.

## Customizing
Open `index.html` and edit the `KEYWORDS` array to use your own mood vocabulary, or adjust the `SCHEMES` offsets to add new harmony rules. The UI updates automatically.

## Author
Hyeyeon Lee — AI Content Creator · Visual Creator
- Portfolio: https://linktohye.myportfolio.com
- Instagram (AI works): [@isi.mag](https://www.instagram.com/isi.mag)

## License
MIT — see [LICENSE](LICENSE).
