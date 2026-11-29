# Lingovato Nederlands 🇳🇱

Dutch speaking practice for Arabic speakers — A1 to C2. Static website with 600 vocabulary items, 600 open speaking tasks and 36 bilingual dialogues. The speaking tasks use reusable task patterns with unique target expressions. The CEFR mapping is indicative, not an official curriculum or accredited assessment.

## Run / التشغيل
Open `index.html` for a preview. For microphone use, serve the site on HTTPS or localhost (e.g. `python -m http.server 8000`). In Chrome allow microphone access. Voice recognition and synthesis depend on browser, internet connection and available Dutch voices (`nl-NL`). Speech recognition may send audio to the browser provider. Progress is stored locally; no account or paid API is required. The pronunciation studio compares recognized words with reference text; it does not measure phonemes, stress or accent. Open speaking tasks use self-assessment.

## GitHub Pages
Create `lingovato-nederlands`, upload extracted files to the root, commit, then Settings → Pages → Deploy from a branch → main → /(root) → Save. Expected URL: https://lingovato.github.io/lingovato-nederlands/ (after successful publishing).

## Photos / الصور
- Amsterdam Canal Houses: Kaci Baum, CC0 1.0, https://commons.wikimedia.org/wiki/File:Amsterdam_Canal_Houses_(Unsplash).jpg
- Rotterdam Erasmusbrug: F. Eveleens, CC BY 3.0, https://commons.wikimedia.org/wiki/File:Rotterdam_erasmusbrug.jpg ; https://creativecommons.org/licenses/by/3.0/
- Conversation photo: Julio Lopez, Unsplash, https://unsplash.com/photos/two-young-women-talking-at-a-cafe-table-d7jgsEdPcpw ; https://unsplash.com/license
Photos displayed with visual cropping and loaded from external sources; no endorsement implied. Photo availability depends on the external host.

## Files
`index.html` contains the complete standalone website and embedded data; `exercise-bank.json` and `dialogues.json` are editable data exports; `.nojekyll` disables Jekyll processing. Editing JSON alone does not update embedded HTML.
