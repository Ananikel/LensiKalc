# LensiKalc

**LensiKalc** is a bilingual (French/English), mobile-first Progressive Web App (PWA) for everyday calculations, proportional revenue sharing, and simplified quotes and invoices.

LensiKalc started from a real request: distribute a shared amount among participants in proportion to what each had contributed. The application evolved from a single-purpose calculator into a small offline-capable toolkit.

## Features

- Proportional distribution based on contributions, including CSV participant import
- Standard calculator, percentages, equal split, profit and margin
- Contribution targets and rule of three
- Individual distribution receipts
- Simplified quotations and invoices, including quotation-to-invoice conversion
- Local history, contextual help, and French/English interface
- PWA support for installation and offline use after initial loading

## Project structure

```text
/
├── index.html                 # Landing redirect to the application
├── application/
│   ├── index.html             # Main application
│   ├── manifest.webmanifest   # PWA manifest
│   ├── service-worker.js      # Offline caching
│   ├── icons/                 # App icons
│   ├── exemple-participants.csv
│   └── README.txt
├── case-study/
│   ├── index.html             # Bilingual project case study
│   └── assets/                # Case-study images
├── README-DEPLOIEMENT.txt     # Deployment notes
└── README.md                  # This document
```

## Run locally

For a basic HTML preview, open `application/index.html` in a browser. For PWA/service-worker testing, use a local HTTP server, for example:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080/application/`.

## Deploy to Vercel

1. Import this repository into Vercel.
2. Choose **Other** as the framework preset if asked.
3. Keep the **Root Directory** at the repository root (`./`).
4. Leave **Build Command** empty / overridden to none and do not specify an output directory for a plain static deployment, unless Vercel requires an explicit output setting.
5. Deploy and verify:
   - `/` redirects to `/application/index.html`
   - `/application/` loads the calculator
   - `/case-study/` loads the case study and its images
   - `/application/manifest.webmanifest`, `/application/service-worker.js`, and the icons return successfully
6. Install the app from HTTPS in Chrome, reopen it offline, and verify CSV import and print/PDF flows.

## Data and privacy

LensiKalc has **no server-side database, backend login, or centralized sync**. The application stores working data in the browser (local storage). Information may be lost if browser site data is cleared or the browser/device changes. Users should export backups of important records.

The invoicing module generates **simplified commercial documents**, not jurisdiction-specific tax-certified invoices. Users are responsible for complying with their local tax and invoicing requirements.

## Limitations

- No cross-device sync or cloud backup
- Offline support depends on a successful initial load and service-worker registration
- Print/PDF headers and footers can also depend on the user's browser print settings
- The app does not process payments

## Case study

Explore [`case-study/index.html`](case-study/index.html) for the original handwritten problem, the evolution of the product, verified calculations, and application screenshots.

## Technology

Static HTML, CSS and JavaScript; browser local storage; Web App Manifest; Service Worker.

## Status

Pre-release: functional flows were tested locally. Final Android installation, offline use, and PDF output should be validated on the deployed HTTPS site before public launch.


## V3.2: heure et partage

- Horloge dynamique suivant l'heure locale de l'appareil.
- Invitation non bloquante à installer la PWA (Chrome décide de l'installation; on ne peut pas la forcer).
- Prévisualisation sociale (Open Graph) pour le domaine public `https://lensikalc.vercel.app`, avec image JPG 1200 × 630.
- Pour actualiser la miniature d'un lien déjà partagé, attendre la mise à jour du cache de la messagerie.
