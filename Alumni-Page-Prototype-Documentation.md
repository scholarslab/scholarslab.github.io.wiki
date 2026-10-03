# Documentation for SLab Alumni Page
Where are Scholars' Lab alumni now? The Alumni Job Placement page prototype shares a visualization and brief general description of the employment categories past students now occupy on the Scholars' Lab website.

The page is not yet live. It exists in the `alumni_page` branch on the `scholarslab.github.io` public GitHub repository.

## Access
To view it, access the branch directory through a CLI session and run `bundle exec jekyll serve` once in it. 

Next, open the active local server showing the project in a web browser, and add `/about/alumni-placements` at the end of the server address (e.g. `http://127.0.0.1:4000/about/alumni-placements/)`.  

## Files
The page is generated from the following files: 
- `pages/about/alumni-placements.html` (context content and page structure)
- `_data/alumni-placements.yml` (bubble data content source)
- `assets/css/styles.css` (see lines 1016–1092 for bubble styling details)
- `assets/js/main.js` (see lines 23–58 for bubble behavior details)

## Updating content
Only `_data/alumni-placements.yml` has to be edited to add new job or program content. Each job entry will generate its own bubble to display its data.

To update or edit context content, edit paragraphs inside `<div>` elements with IDs `#jobs-intro`, `#jobs-privacy`, `#jobs-description1`, and `#jobs-description2`.

## Credit
This page and its content were developed by Winnie E. Pérez Martínez in collaboration with Laura Miller over the spring of 2026, as part of Winnie's internship with the Lab. Jeremy Boggs and Ronda Grizzle also provided essential assistance.