# Personal sites on flayle.ru

- `/pixel-post/`: static Pixel Post editor; shared cards retain their data in the URL fragment.
- `/pocketpets/`: PocketPets landing page and app archive chunks. `download.json` controls archive assembly.
- `/achievements/`: prerendered landing page with an interactive React demo. Downloads and the owner report link to the existing Achievements Sites backend, preserving counting and authentication. No report data, server code, or credentials are deployed here.
- `/travel-map/`: Expo Web build with `expo.experiments.baseUrl` set to `/travel-map`. Root `404.html` redirects deep links through the app entry; the entry restores the route before loading Expo. `.nojekyll` preserves `_expo` assets. Stored trips remain browser-local; data on the old Sites origin is not automatically transferred.

The portfolio's Pixel Post and Achievements links now use these paths. The “ТвояКарта” portfolio card was removed. T-Bank sites were not changed.

Local sources are in `pixel-post/dist`, `PocketPets/landing/dist`, `achievements-site`, and `travel-map` in the owner's development workspace. Migration build inputs and browser checks are retained in the sibling `pet-sites-build` directory. Only production assets are included in these four published directories. Rebuilding Travel Map must retain the base path and the small route-restoration script in its HTML. Achievements' static build must retain the original server download/report links and prefix local images with `/achievements/`.

Validated before publication: card creation and opening, selecting among 17 pets, downloaded ZIP SHA-256 matching the original archive, Achievements demo tab interaction, creating a trip and refreshing its deep URL, and no browser JavaScript errors or missing page assets.
