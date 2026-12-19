LIFE TREE — iPHONE STARTER BUILD

What this is
- A working interactive taxonomy explorer with search, expandable branches, and an import control.
- Includes a small sample dataset so the tree works immediately.
- It is NOT the full Catalogue of Life and does not yet provide complete species coverage.

Files
- index.html: app interface and logic
- taxonomy-sample.json: sample tree data (fallback)
- taxonomy-example.tsv: example of the data format. Rename to taxonomy.tsv to use it.

Using your own TSV data
Put a file named taxonomy.tsv in the same folder as index.html (in the GitHub repo, Add file > Upload files). The app loads it automatically at startup instead of the sample. Tab-separated, first row = headers. Either use taxonID + parentID + scientificName + taxonRank, or scientificName + taxonRank + parentName. Optional: description.

Important iPhone limitation
A ZIP or local HTML file opened from Files cannot be turned directly into a reliable Home Screen web app with offline service-worker support. iPhone Home Screen web apps are installed from a website in Safari. After installation, a service worker can cache the app shell and IndexedDB can hold structured taxonomy data. The first visit/install must be online and served from an HTTPS address.

To add to Home Screen once hosted:
1. Open the HTTPS app address in Safari.
2. Tap Share.
3. Tap Add to Home Screen.
4. Keep Open as Web App enabled, then tap Add.

Full taxonomy
The full Catalogue of Life Extended Release contains millions of names and needs a proper import pipeline and device storage testing. Do not assume this sample build contains it. The current importer is a starter for simple CSV/TSV files, not a production importer for the full Catalogue of Life archive.
