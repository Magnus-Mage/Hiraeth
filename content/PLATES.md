# Home page plates

The big framed pictures in the **Volume 1** section of the home page, top to bottom.
Edit this table, then run `python3 tools/build.py` (or just push to GitHub and the Action does it).

- **Add a plate:** add a row. **Remove one:** delete its row. Order of rows = order on the page.
- `Image` is a path from the project root, e.g. `assets/sky-city-ring.jpg`. Put new pictures in `assets/`.
- `Tag` is the small label on the picture (shown as `01 — 03 */* Plate`).
- `Size` and `Crop` are only the little decorative numbers on the frame. Leave them empty to use the defaults.

| Title          | Image                          | Tag   | Size        | Crop        |
|----------------|--------------------------------|-------|-------------|-------------|
| Harrow Point   | assets/the-rue-montorgueil-in-paris.jpg      | Plate | 600 × 848 | 600 × 848  |
| The Last House | assets/art-nouveau-street.jpg  | Plate | 2048 × 1152 | 1780 × 1000 |
| The Lamp       | assets/lantern-balcony-city.jpg | Plate | 3840 × 2160 | 2560 × 1440 |
