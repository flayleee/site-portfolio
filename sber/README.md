# СберРядом — interactive prototype

Published at https://flayle.ru/sber/ from the static GitHub Pages repository.

Based on Figma file HMWspqpBS4cD51iAuJzMI9: current home 5354:1971, services 5354:1803 and СберРядом flows 5308:3422–5309:2603. Plain HTML/CSS/JavaScript with locally stored Figma assets; no runtime dependencies.

Implemented: home and services navigation; call and custom requests; pharmacy product, cart, pickup selection, recipient selection, review and submission; relative's inbox, responses, decline, payment and order; cancellation, invitation simulation, self payment, thank-you, error/retry and request history. The outside-device role switch lets one browser exercise both sides. Unrelated banking services are explicitly marked as demonstration entry screens.

All requests and drafts are browser-local under `sber-ryadom-prototype-v1`. There is no backend, real account access, messaging or payment. Reset clears only this prototype's data. Hash routes support direct opening and refresh on GitHub Pages. Assets are optimized WebP and Cyrillic/Latin WOFF2 subsets.

Local preview: `python3 -m http.server 8765` from the repository root, then open `/sber/`.
