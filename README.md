
# Dodli Nandi: profile page

A single-file portfolio page for Dodli Nandi, product content specialist and technical writer (previous role: Information Developer II at Whatfix). It replaces the long scrolling profile with tabs, and turns the pre-Whatfix career into an interactive knowledge graph.

Original site: https://dod-arch.github.io/Dodli.github.io/

## Files

| File | Purpose |
| --- | --- |
| `dodli-nandi-profile.html` | The whole page: HTML, CSS, and JavaScript in one file |
| `README.md` | This file |

## Run it locally

Open `dodli-nandi-profile.html` in any modern browser. No build step or install is needed.

The page loads one web font (Instrument Sans) from Google Fonts. Without a connection it falls back to the system font, and everything else still works.

## Host it on GitHub Pages

1. Rename `dodli-nandi-profile.html` to `index.html`.
2. Put it in the root of your Pages repository, replacing the old `index.html`.
3. Commit and push. The page updates at your Pages URL.

## Sections

| Tab | Address | What it shows |
| --- | --- | --- |
| Whatfix (previous role) | `#now` | Previous role in five grouped cards |
| Work samples | `#samples` | Four Whatfix samples, with links to the SSO and AI voiceover articles |
| AI-led support insights | `#tickets` | AI-assisted, human-verified mining of 500+ Zendesk tickets, with three worked examples that show the gap, fix, suggested UX copy, and product insight |
| Knowledge model | `#knowledge` | The four SECI stages as a loop |
| Earlier roles and portfolio links | `#before` | Knowledge graph of seven earlier roles |
| Skills, recognition and beyond work | `#more` | Skills, education, certifications, quotes, contact, then an "Outside work" section on writing, reading and photography with proof of the Wingword and India Photo Fest recognition |

Each role in the graph also has its own address, for example `#before-great-learning` or `#before-contactpoint360`. Role ids: `straive`, `idp-connect`, `mps`, `freelance`, `brainvalley`, `great-learning`, `contactpoint360`.

## How the knowledge graph works

Each role is a node. It connects to smaller nodes for its audience, tools, and focus. Work samples appear as link nodes with a title, a one-line description, and the site they open.

Colors: editing (indigo), content marketing (orange), freelance (slate).

## Edit the content

- All tabs except "Earlier roles and portfolio links" are plain HTML inside `<section>` blocks. Edit the text directly.
- The graph lives in the `R` array in the `<script>` at the bottom. Each role has these fields:
  - `id`: used in the address
  - `k`: color group, `ed` (editing), `mk` (marketing), or `fr` (freelance)
  - `co`, `role`, `loc`, `sum`: company, title, location, summary
  - `e`: connected nodes, each as `[relation, title, note]`
  - `l`: work samples, each created with `D(title, description, url)`
- To add a role, add one object to `R`. The script lists roles oldest first and reverses them, so the page shows newest first.

## Accessibility and theming

- Works in light and dark mode, following the device setting.
- Tabs and role buttons are keyboard accessible with visible focus.
- Layout adapts to phones: the role list becomes a horizontal swipe row.

## Content notes

- Facts come from the original portfolio, the support-ticket strategy document, the Wingword certificate, and the COG India Art profile. The old site gives no dates for the pre-Whatfix roles, so none are shown.
- Version numbers and the "career changelog" wording were removed on purpose.
- Spelling follows US English, and lists use the serial comma throughout. Abbreviations such as SSO, UAT, DAP, and L1 are spelled out at first use.
- The "AI-led support insights" tab leaves out ticket numbers, customer names, and internal spreadsheet links on purpose. Its three examples live in the `TOP` array in the script.
- The $374K+ figure is account size: accounts of that size adopted the feature or showed interest after reading the release note.
- The contact card includes the email, LinkedIn, and phone number from the original site. Delete the phone line in the `#more` section if you do not want it public.
