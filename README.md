# South Australia Energy Bar Chart Race

## What changed

- Added `index.html`, a dark-mode D3.js bar chart race with glass-style controls, play/pause, a scrubber timeline, responsive SVG sizing, and a large year watermark.
- Added a **Load data** button. The CSV is not embedded in the HTML: the page first tries to load `data/Energy Transition South Australia Openem.csv`, and users can also choose a CSV from their computer.
- The page cleans the data at load time, aggregates monthly values by year, excludes date/weather/market/emissions/curtailment metrics and aggregate rows such as `Total` or `World`, then displays the top 10 source columns.

## How to run

For the default CSV loader to work, serve this folder through a local web server. In PowerShell, from this folder run:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000> in a browser. You can also open `index.html` directly and use **Load data** to select the CSV.

## GitHub Pages

Commit and push `index.html`, `README.md`, and the `data` folder to a GitHub repository. Configure GitHub Pages to deploy from the branch and folder containing these files. The D3 library is loaded from jsDelivr, while the CSV remains a separate repository file.
