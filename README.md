# CVs

One folder per CV version, named `YYYY-MM-<target>`. `my_photo.png` is shared
at the repo root; each `cv.tex` references it as `../my_photo.png`.

| Folder | What it is |
| --- | --- |
| `2026-05-general/` | General-purpose CV — English (`cv.tex`/`cv.pdf`) + Ukrainian PDF |
| `2026-11-triple-a-backend/` | Tailored for Triple-A, Senior/Staff Backend Engineer — Payments Infrastructure (Rust). `job-description.md` kept alongside |
| `2026-12-neros-embedded/` | Tailored for NEROS, Senior Embedded Engineer (primary) and UAV Systems Engineer (partial). `job-description.md` holds both postings plus coverage notes |

## Build

Run from inside the version's folder:

```sh
pdflatex -interaction=nonstopmode cv.tex 2>&1
```
