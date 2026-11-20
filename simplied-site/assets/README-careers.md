# Careers page - how to manage open roles

The careers page (`careers.html`, served as `/careers`) reads its open roles from **`careers.json`** in the site root. You never need to edit the HTML to add, change or close a role.

## Add a role
1. Open `careers.json`.
2. Copy the object under `_template`, paste it inside the `roles` list and fill it in.
3. Keep `"open": true`. Save the file and reload the page.

```json
"roles": [
  {
    "title": "Flutter Engineer",
    "area": "Engineering",
    "type": "Full-time",
    "location": "On-site",
    "summary": "Build and polish the SimpliEd parent and teacher apps.",
    "responsibilities": ["Ship app features end to end", "Keep the apps fast on low-end phones"],
    "requirements": ["2+ years with Flutter", "Care for detail and for teachers' time"],
    "open": true
  }
]
```

Separate roles with a comma. Only `title` is required; `summary`, `responsibilities` and `requirements` are optional (empty lists are fine). `responsibilities` and `requirements` appear under a "View details" link on the role card.

## Close a role
Set `"open": false` or delete the object. The page shows a "No open roles right now" card while the list is empty.

## Areas
The `areas` list fills the "Area of interest" dropdown in the application form. Keep each role's `area` equal to one of those entries so the Apply button pre-selects it.

## Where to look
Roles only load when the page is served by a web server: the live site, or locally at http://127.0.0.1:3000/careers after starting the site server (`cd simplied-server && npm start`). Opening `careers.html` by double-clicking it shows the page from disk, and browsers do not let a page on disk read `careers.json`, so the roles list stays empty there (the page says so in a yellow note).

## Checks
- The file must stay valid JSON: double quotes around keys and text, commas between items, no comma after the last item, no comments. Paste it into https://jsonlint.com if the roles do not show up.
- Applications arrive by email at the address in the form (no backend is involved).
