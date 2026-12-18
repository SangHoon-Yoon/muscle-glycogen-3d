# Notes for Claude

This repository is an interactive 3D teaching and research model of subcellular glycogen in human skeletal muscle. It is published with GitHub Pages from the root of `main`. Two exercise physiologists edit it.

## How it is built

- Everything is in `index.html`: HTML, CSS and one script. There is no build step and no package manager.
- three.js r128 and its OrbitControls load from public content delivery networks. Keep that version unless a change needs a newer one.
- Scene units are micrometres. The fibre axis is x, outward towards the sarcolemma is y, and the cut face looks along +z.
- The random number generator is seeded, so the model looks the same on every load. Changing the order of `rnd()` calls moves particles and organelles.
- Key data in the script:
  - `REF`: the papers. Each has a short key, a DOI and a full citation.
  - `PARTS`: every structure and glycogen pool, its colour and the text shown when it is clicked. `{key}` in text becomes a citation in parentheses, `[key]` an inline citation.
  - `DATA`: glycogen content by study, time point and fibre type, in the order intermyofibrillar, intramyofibrillar, subsarcolemmal. `d` holds measured particle diameters, `ns` marks changes that were not statistically significant.
  - `TYPE`: mitochondrial volume and Z-disc width for type 1, type 2 and the generic fibre (index 2).
- The 3D block always shows a generic fibre (`S.ty = 2`): glycogen, particle size, mitochondria and Z-disc width are the mean of type 1 and type 2, computed at load time from `DATA`. The charts show both fibre types as measured. There is no fibre type switch, by the authors' choice.
- Significance: a time point is a significant change from the first time point unless `ns` marks it. Charts use * for type 1 and † for type 2 (change with exercise), and § for a type 1 versus type 2 difference at one time point (`tt`, with its note `ttn`). `fx` holds the main and interaction effects text for each pool, and `mix` marks a study that did not separate fibre types.
- The number of glycogen particles drawn is the measured glycogen volume divided by the mean particle volume, so content and particle size must both come from data.

## Scientific rules

- Every number and claim shown on the page must cite a paper in `REF`. Add new papers to `REF` with their DOI.
- Say when a value was read from a figure rather than a table or text.
- Keep the panel "What is measured and what is drawn" true. If something is drawn by eye or simplified, it must say so there.
- Human data are the default. Say so plainly when a finding comes from animals.
- Do not commit paper PDFs. The repository is public, so posting them could breach copyright. Link by DOI instead.

## Writing style

- Plain, full sentences for students. Avoid abbreviations in on-page text (write "sarcoplasmic reticulum", not "SR").
- Keep README.md's source list in step with `REF`.

## Checking a change

- Open `index.html` in a browser, or serve the folder (`python3 -m http.server`) and open it.
- Check every study and time point in "Glycogen content", each view button, and the structure opacity slider across its whole range (it must fade smoothly, with no sudden jump).
- Check the side panel controls: dragging the grip on the panel's left edge (double-click toggles a wide panel; below 300 pixels it sticks, and dragged past that it hides, with "Show panel" at the right edge bringing it back), and that every panel section opens and closes from its shaded heading (plus "Figure caption" under the charts); clicking a part reopens "Selected part". On a narrow screen the panel sits below the model and the grip is hidden.
- For a headless check, save a screenshot with Chrome (`--headless=new --use-angle=swiftshader --enable-unsafe-swiftshader --screenshot`) and look at it.

## Working together

- Changes go on a branch and through a pull request. The other author reviews the science before merging.
- In the pull request, list what changed on the page and which paper supports each new number.
