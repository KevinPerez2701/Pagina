# Kevin Miguel Perez Cordero — Digital Business Card

**Live:** https://kevinperez2701.github.io/Pagina/

Personal site, shared from an NFC card, that shows my experience and the
internal tools I built as a Project Engineer for FTTH networks:

- **Nationwide NAP Registry**: geospatial registry of fiber access points, mapped by city and feeder.
- **Feeder Registration Dashboard**: tracks feeder registration progress.
- **NAP Registry Auditor**: catches inconsistent registry records.
- **Splice Matrix Generator**: turns AutoCAD feeder exports into splice matrices
  ([sample input](Feeder-OBTO02.txt)).

## How the page is built

Plain HTML, CSS and JavaScript with no framework and no build step, hosted on GitHub Pages.

- Responsive images in AVIF/WebP at several widths (`assets/optimized/`), with the original PNG/JPG as fallback.
- Google Maps embeds load only when their slide becomes visible.
- Accordions and carousels work with the keyboard and with swipe, and use ARIA state for screen readers.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
