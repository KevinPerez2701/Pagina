# Kevin Miguel Perez Cordero — Digital Business Card

**Live:** https://kevinperez2701.github.io/Pagina/

Personal site, shared from an NFC card, with my experience as a software developer
(payments, e-commerce) and the projects behind it.

Public projects:

- **[Exchange Rate App](https://github.com/KevinPerez2701/bcv-exchange-rate)** (Flutter, Python on Cloud Run, Firestore).
- **[NGO Child Nutrition System](https://github.com/KevinPerez2701/MapaniApp)** (C#, SQL Server), my 2022 thesis.

Planned:

- **Test Project: Develop a NAP Locator with H3** (Go): planned project to practice and understand Uber's ecosystem, starting with its H3 spatial index on anonymized FTTH network data.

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
