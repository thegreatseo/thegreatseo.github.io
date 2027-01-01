# Publication entries

Edit public paper metadata in `_data/publications.yml`. Keep `journal` as a quoted
Markdown string. Italicize the full journal name and bold only the volume.
Set the issue in regular type directly after the volume when needed. Use an
en dash for page ranges and place the year last in parentheses. Omit the
trailing period. For EJC, keep “The”, include the issue and use the article
number without a leading `#`.

```yaml
journal: "*Random Structures & Algorithms* **64**, 460–489 (2024)"
```

```yaml
journal: "*The Electronic Journal of Combinatorics* **29**(1), P1.51 (2022)"
```

Run `bundle exec jekyll build` and check the journal lines in `_site/index.html`.
The generated HTML should wrap the journal in `<em>` and only the volume in
`<strong>`. Keep this file excluded from the generated website.

# Talks

Maintain talks only in `_data/talks.yml`, under `main`, newest first. Use the
event name in `event` and the presentation title in `title`.

Use `venue` for the preferred display name shared by the website and the CV.
Prefer established names such as Caltech, UC San Diego and KAIST. The website
always displays `venue`. Add `venue-short` only when the CV needs a distinct
short form, e.g. `SCMS, Fudan University` or `UIC`. Omit redundant short forms.
Check spelling and invitation status against the institution or event program.

Keep the host's `city` and optional `country` in the data. For an online talk,
set `online: true` and leave the venue name free of delivery details.
Display the venue followed by `(online)` and omit the physical location on
the website. The CV uses `Online` in the location column.

Use a full English month and day in `date` (e.g. `August 19`) and a four-digit
integer in `year`. The event date takes precedence over dates in slide filenames.
Set `invited: true` for confirmed invited talks. Omit it otherwise. Keep this
boolean separate from `type` (e.g. `Poster` or `Lightning talk`). The website
displays the type and retains invitation status as metadata.

After building, check the entries, dates and locations in `_site/talks/index.html`.

# Public CV

Keep `cv_link` pointing to `/assets/files/CV-Jaehyeon-Seo.pdf`. Prepare a
reviewed public CV from the separate CV checkout with `make publish` or
`ruby build.rb publish` on Windows. Run it with this checkout on `main` and
review any local changes to the two destination files first.

The publishing script derives the PDF's Last updated and the quoted ISO
`cv_last_update` in `_config.yml` from the same date. Show only the English
month and year in the PDF (e.g. `January 2027`). Keep the full `YYYY-MM-DD`
in the configuration. Never edit the date independently. Keep the version query in the CV link. Run
`bundle exec jekyll build`, verify the rendered `?v=YYYY-MM-DD` and check that
the PDF under `_site/assets/files/` matches the reviewed PDF.

Commit the public PDF and any date change together. Keep source files, private
records, submission copies, standalone lists and build logs out of this repo.
Publishing prepares local changes only. Push only when explicitly requested.
