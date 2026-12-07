# Data Analysis in Mammography

Interactive page presenting the study "Data Analysis in Mammography" by Erjona Cenkollari, Imaging Technician at the Polyclinic of Specialties No. 3, Tirana. Presented at the 1st International Congress of Imaging Technicians, Tirana, 26–27 September 2024.

163 women, CC and MLO projections, IMS GIOTTO unit, analysis in R (Pearson chi-squared tests, linear regression).

## Structure

- `index.html` – the whole page (HTML, CSS and JavaScript, no build step)
- `img/` – anonymised mammograms (Fig. 1–4) and figures from the presentation
- `og-image.png` – preview image for LinkedIn and other social networks

## Hosting

Static site: no build command, no framework. On Vercel choose the "Other" preset and leave the build settings empty.

After the first deploy, replace `VENDOS-DOMAININ-KETU.vercel.app` in `index.html` (the `og:image` line) with the real domain, so LinkedIn shows the preview image.
