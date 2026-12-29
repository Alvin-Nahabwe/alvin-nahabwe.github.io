# alvin-nahabwe.github.io

Source of my portfolio site: plain HTML and one stylesheet, with nothing to build or install.

## Add a publication

1. Open `index.html` and find the "Publications" section.
2. Copy one block, from `<li class="entry">` to its closing `</li>`.
3. Paste it at the top of the list, then change the year, link, title, authors and venue.
4. Change the "Last updated" date at the bottom of every page, as "Change the date" below explains.

Talks work the same way.

## Add a project

1. In the "Projects" section of `index.html`, copy one project from `<li class="project"` to its closing `</li>` and paste it into the group it belongs to. Change the text and give it its own `id`.
2. On its last line, write the dates of the role it was part of and link them to that role. Put the full role in `aria-label`, for screen readers. In that role, under "Experience", add a link back to the project.

## Add a role

1. In the "Experience" section, copy one role from `<li class="entry"` to its closing `</li>`. Put it at the top of the list, change the text and give it its own `id`. Link it to its projects as described above.
2. Above the list is the chart. Copy one line that starts with `<li class="bar`, then change its label and its two numbers.

The numbers count months from July 2021, which is 0. `--from` is the month the role began, and `--to` is the month after it ended. A role from February 2025 to April 2025 is `--from: 43; --to: 46`. `early` puts the label on the right for roles near the left edge.

## Change the date

When you change "Last updated" to a later month, add the same number of months to `--span` in the chart, and to `--to` of any role you still hold. December 2026 is 66 and January 2027 is 67. In a new year, also add the year to the line of years: 2027 is `--at: 66`.

## Change the menu or footer

The header and footer are repeated in `index.html`, `404.html` and the four files in `projects/`. Make the same change in all six.

If your email address changes, search every file for the old one. The printed version of the pages takes it from `css/site.css`.

## Preview the site before publishing

Run `python3 -m http.server` in this folder and open `http://localhost:8000`.

## Pictures

The pictures in `img/signals/` were drawn by a program. Each strip repeats sideways. The platform picture is a screenshot from the platform's public repository. The photo has had its background removed. If you replace a picture, keep the same file name and size.

## Fonts

`fonts/` holds the Latin letters of Mona Sans, renamed Portfolio Grotesk because its licence reserves the name. The licence is in `fonts/OFL.txt`.
