# SYMBIOSIS — Your Sixth Sense

Intelligence adapts to the device. Not the other way around.

A bilingual static commercial website for SYMBIOSIS, DocuMind Smart Vision, CSV Smart Validator, and FreeCAD/QGIS integration prototypes. The site presents the company’s technology, products, solution areas, SDK evaluation, research evidence and partnership inquiries, distinguishing verified stable local capabilities from research experiments. It does not distribute the private engine, weights, or private test logs.

## Local review

```sh
python3 -m http.server 8000 --directory docs
```

Visit <http://localhost:8000/> (English) or <http://localhost:8000/uk.html> (Ukrainian). The browser utilities run without an AI service; the synthetic receipt illustrates an observed OCR failure.

## Validation

```sh
node --test tests/tools.test.js
npm install --no-save --package-lock=false @playwright/test@1.51.1
npx playwright install chromium
npx playwright test tests/browser.spec.cjs --workers=1
```

The tests cover both languages, product evidence, all three interactive utilities and responsive layouts at 320, 390, 768 and 1440 px.

## GitHub Pages

[English](https://dmitro72-deputat.github.io/portfolio/) · [Українська](https://dmitro72-deputat.github.io/portfolio/uk.html)

The publishing source is `main` and `/docs`. Canonical URLs and reciprocal language alternatives are preserved. A pilot inquiry links to public repository issues; use fictional or anonymized data only and arrange any private channel separately.
