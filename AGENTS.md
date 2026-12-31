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
