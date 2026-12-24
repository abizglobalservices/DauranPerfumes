# AUBADE (archival copy)

Static archival copy of the AUBADE perfume website, extracted from the Framer-published reference site for preservation and review. This appears to be a Framer template; see the licence note below.

- Source URL: https://aubadee.framer.website/
- Live copy: https://abizglobalservices.github.io/DauranPerfumes/?v=3
- Pages: 19 (Home, Collection, Story, Journal, Stockists, Contact, FAQ, Privacy, Terms, 6 collection detail pages, 4 journal articles) plus a 404 page

## Legal note

This site appears to be a Framer template. This archival copy does not include or bypass any template licence. Use of the extracted copy, including publishing it or building a client site from it, depends on holding a valid licence from the template creator under the Framer Marketplace terms. All branding, text, images and other content belong to their respective owners; do not present the content as your own. See LICENSES.md.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ . To simulate the GitHub Pages sub-path, serve the parent folder and open http://localhost:8000/DauranPerfumes/ .

## Notes

- Analytics/trackers from the reference (Framer events) and Framer editor chrome were removed.
- Forms are visually preserved but real submission is disabled; connect them to a form backend before real use.
- Backend features (form processing, search indexing, accounts, payments) do not run on static hosting.
