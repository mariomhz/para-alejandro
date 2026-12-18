# Para Alejandro

A one-page anonymous digital letter to a new colleague, Alejandro. A crumpled paper ball opens into the letter when tapped. He opens it on his phone by scanning a QR code.

## Files
- `index.html`: the letter text, styles, shaders and animation
- `ball.js`: the crumpled shape of the paper (generated data, do not edit by hand)
- `crease.js`: the crease textures (generated data, do not edit by hand)
- `wall-tall.jpg`, `wall-wide.jpg`: background for phones and for wide screens
- `*.woff2`: fonts

## Rules
- Plain HTML, CSS and JavaScript. No framework, no build step, no dependencies.
- Keep every path relative: the site is served from `/para-alejandro/`, not from the root.
- The letter is in Spanish. Do not change its words unless asked.
- To edit the letter, change only the text inside `<article id="sheet">`. Keep each paragraph as plain text with no tags inside, because the script copies it onto the 3D paper line by line.
- Keep it minimal. Do not add sections, buttons or a footer.

## Run locally
`python -m http.server 8000`, then open http://localhost:8000

## Anonymous: read before deploying
- Alejandro must not find out who wrote this. Never put the author's name, username, email or job in the page, the URL, a public repo or public commits.
- Do NOT deploy to a personal GitHub Pages address: the username is part of the URL, and the repo and commits show the account.
- If it has to be hosted elsewhere, use a neutral project name on a host whose URL has no username, deploy straight from this folder without a public repo, and ask before publishing.
