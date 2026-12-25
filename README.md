# Allergy Medication Finder

Find over-the-counter allergy medicines by symptom.

**Live site:** https://allergymedicationfinder.com

## What it does

- Browse by 13 symptoms, such as sneezing, congestion, hives or itchy eyes
- Search by free text, with spelling suggestions
- Filter by age group and non-drowsy options
- Covers 19 options: pills, nasal sprays, eye drops, a cream, lozenges and saline rinse
- Looks up label details from the [openFDA drug label API](https://open.fda.gov/apis/drug/label/) when you open a medicine, and falls back to a saved reference (Aug 2026) if the lookup fails
- Links to the full label on DailyMed
- Shows a separate safety note for food allergy searches

## How it is built

A single `index.html` file with plain HTML, CSS and JavaScript. No build step, hosted on GitHub Pages.

To run it locally, open `index.html` in a browser, or:

```
python3 -m http.server
```

## Disclaimer

This is an informational project, not medical advice. The medicine list and symptom matching are curated by hand. Read the package label and ask a pharmacist or doctor before taking any medicine. For a severe allergic reaction, call emergency services.

## License

[MIT](LICENSE)
