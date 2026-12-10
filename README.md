# Kevin Miguel Perez Cordero — Digital Business Card

**Live:** https://kevinperez2701.github.io/Pagina/

Personal site, shared from an NFC card, with my experience as a software engineer
(payments, e-commerce) and the projects behind it.

Public projects:

- **[NAP Locator with H3](https://github.com/KevinPerez2701/nap-locator-h3)** (Go): nearest fiber access point
  with a free port, using Uber's H3 grid. [Live map](https://nap-locator-h3-1065826013549.us-central1.run.app/).
- **[Exchange Rate App](https://github.com/KevinPerez2701/bcv-exchange-rate)** (Flutter, Python on Cloud Run, Firestore).
- **[NGO Child Nutrition System](https://github.com/KevinPerez2701/MapaniApp)** (C#, SQL Server), my 2022 thesis.

Internal tools I built as a Project Engineer for FTTH networks (shown with screenshots):

- **Nationwide NAP Registry**: geospatial registry of fiber access points, mapped by city and feeder.
- **Feeder Registration Dashboard**: tracks feeder registration progress.
- **NAP Registry Auditor**: catches inconsistent registry records.
- **Splice Matrix Generator**: turns AutoCAD feeder exports into splice matrices
  ([sample input](Feeder-OBTO02.txt)).

## How the page is built

Plain HTML, CSS and JavaScript with no framework and no build step, hosted on GitHub Pages.

- Responsive images in AVIF/WebP at several widths (`assets/optimized/`), with the original PNG/JPG as fallback.
- The network map (Leaflet, anonymized data) loads only when its project is opened.
- Accordions and carousels work with the keyboard and with swipe, and use ARIA state for screen readers.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
