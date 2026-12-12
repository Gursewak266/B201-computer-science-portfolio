# Gursewak Singh — Computer Science Portfolio

A simple, responsive portfolio for a working student application and the B201 assessment. Built with HTML, CSS and vanilla JavaScript, with eight academic project links and an existing LaTeX CV.

**Intended website:** https://gursewak266.github.io/B201-computer-science-portfolio/  
**Intended repository:** https://github.com/Gursewak266/B201-computer-science-portfolio

These are the addresses specified in the CV. Deployment is not yet verified; follow the publishing steps below before submitting the assessment.

## Website sections

| Section | Content |
| --- | --- |
| Home | Introduction and working student objective |
| About | Academic background at GISMA |
| Skills | Programming, computer science and development tools |
| Projects | Eight repositories linked from the supplied CV |
| CV | View/download the PDF and download the main LaTeX source |
| Contact | University email and GitHub profile |
| Footer | Copyright and back-to-top navigation |

## Repository structure

```text
B201-computer-science-portfolio/
├── index.html                # All portfolio content and semantic page structure
├── README.md                 # Setup, design and maintenance documentation
├── .gitignore                # Editor files and LaTeX build output exclusions
├── .nojekyll                 # Serve the static files without Jekyll processing
├── css/
│   └── style.css             # Colours, typography, layout and responsive styles
├── js/
│   └── script.js             # Mobile menu and automatic copyright year
├── assets/images/
│   └── favicon.svg           # Original initials favicon
├── cv/
│   ├── cv.tex
│   ├── education.tex
│   ├── misc.tex
│   ├── project.tex
│   ├── OpenCV.cls
│   └── Gursewak_Singh_CV.pdf
└── report/
    └── report.tex            # Assessment report source
```

## Run locally

Open `index.html` in a browser, or run a local server from this folder:

```sh
python -m http.server 8000
```

Visit http://localhost:8000. No package installation or build step is needed. An internet connection loads Google Fonts and Font Awesome; system fonts and visible text labels remain available without them.

## Publish on GitHub Pages

1. Sign in to the GitHub account `Gursewak266` and create a public repository named `B201-computer-science-portfolio` if it does not already exist. If it exists, preserve its existing files and history when adding these files.
2. Upload the contents of this folder, including `cv/` and `report/`, with `index.html` at the repository root. Commit the upload to `main`. Alternatively, use Git to commit and push the project.
3. In the repository, open **Settings → Pages**. Select **Deploy from a branch**, choose **main** and **/(root)**, and save.
4. Wait for GitHub's Pages deployment to finish and open the website address above. Check all sections, the project links and the CV view/download actions.
5. Verify both URLs in `report/report.tex`, update its deployment-status paragraph and compile the final report PDF before submission.

See [GitHub's publishing-source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Compile the LaTeX documents

For the **report**, upload `report/report.tex` to Overleaf and select pdfLaTeX, or use a local TeX installation:

```sh
cd report
pdflatex -interaction=nonstopmode -halt-on-error report.tex
pdflatex -interaction=nonstopmode -halt-on-error report.tex
```

The second pass resolves the table of contents and internal references. Submit the resulting `report.pdf` after reviewing its content and checking the live links.

For the **CV**, upload every file in `cv/` together to Overleaf, with `cv.tex` as the main document. The custom `OpenCV.cls` and the three included `.tex` files are required; the main source download alone is not a complete CV project. The supplied PDF is linked directly and has not been regenerated.

## Design and implementation

- A single page keeps the introduction, evidence and contact details easy to find.
- A dark green, white and light green palette creates a consistent visual identity. Manrope headings and DM Sans body text come from Google Fonts.
- CSS Grid and Flexbox adapt the layout to smaller screens; projects change from two columns to one.
- Semantic sections, a skip link, visible keyboard focus, descriptive links and reduced-motion support improve accessibility.
- JavaScript only enhances navigation. The content, CV links and mobile navigation remain usable with JavaScript disabled.
- Font Awesome icons supplement text; no action relies on an icon alone.
- Contact uses an email link, so there is no backend, contact database or form submission service.
- Relative asset paths support GitHub Pages project URLs.

## Update the portfolio

Edit personal details, project descriptions and links in `index.html`. Edit colours in the `:root` variables in `css/style.css`. Replace the CV PDF using the existing filename, or update every PDF link if you rename it. Keep project descriptions and the report aligned with future changes.

Project summaries are based on the supplied CV. They do not claim specific results, performance measurements or individual contributions that have not been documented. The project repositories hold the technical exercises; their source code is not duplicated here.

## Before submission

Local validation passed for JavaScript syntax, eight project cards, unique section IDs, internal section links, referenced local files, the CV PDF header and an HTTP 200 response from the preview server. Browser visual/interaction checks and report compilation were not available in this session. No public deployment has been performed.

- Confirm the repository and Pages site are publicly accessible.
- Test mobile navigation, keyboard navigation and the CV links in a browser.
- Review the report in your own words, check module-specific rules and add any required student identifier or declaration.
- Compile and review `report.pdf`; check the links inside the PDF.
- Add real project screenshots, outcomes and your individual contributions in future revisions.
