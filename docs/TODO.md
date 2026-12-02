# Zensical migration — flagged content gaps

Found while migrating this book to build under Zensical (in addition to
MkDocs). None of these are caused by the migration and none block the
Zensical/GitHub Actions cutover; they're pre-existing content gaps,
documented here rather than fabricated. This file is excluded from the
build (`exclude_docs:` matches `**/TODO.md`).

## Missing story panel images (pre-existing, `mkdocs build --strict` only)

`mkdocs build --strict` is the authoritative link checker and still reports
9 broken image links; `zensical build` does not check referenced-image
existence the same way, so these don't show up there. All are real,
never-generated panel art:

- `docs/stories/fft/index.md` — panel `06.png` was never generated
  (01–05, 07–11, and `cover.jpg` all exist; 06 is the one gap).
- `docs/stories/hedy-lamarr/index.md` — panel `12.png` was never generated.
- `docs/stories/radar-in-ww2/index.md` — panels `panel-01a.png`,
  `panel-12b.png`, `panel-13.png`, `panel-14.png` were never generated.
- `docs/prompts/04-vis-js.md` — references `img/concept-graph-v1.png`,
  which doesn't exist anywhere in the repo.

## Incomplete MicroSim, not in nav

`docs/sims/openai-gpts/` has an `index.md` (LED-circuit prompt transcript)
and two `.svg` files, but no `main.html` and no `metadata.json` — its own
`TODO.md` (now excluded from the build) says the sim was never finished
("Missing main.html file... Delete this TODO.md file after creating proper
metadata.json."). It also links to two more SVGs
(`led_circuit_vertical.svg`, `led_circuit_clean.svg`) that were never
created. Left out of `nav:` since it isn't a working MicroSim yet — not
added mechanically the way a real orphaned-but-complete page would be.

## Dropped third-party plugin feature (cosmetic only)

The `social` plugin is still declared in `plugins:` for the MkDocs build.
Under Zensical, pages with `image:` frontmatter get their real image via
the `overrides/main.html` template override (see `social: {cards: false}`
on those pages); pages *without* `image:` frontmatter get Zensical's own
auto-generated `/assets/images/social/<page>.png` card, same as under
MkDocs — confirmed this still works, so there is no feature loss here.
