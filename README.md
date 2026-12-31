# cdsp: design, pages

**How pages are laid out.**

| | |
|---|---|
| Family | design (`cds`, content design system): what is made to last and what generators draw from |
| Letter | `p`, pages |
| Belongs here | page designs for books, reports, documents, articles, letters, mails, and structured pages: essence, frame, margins, grid, columns, pagination, running furniture, page types, print edges |
| Serves | print (`cgsp`), document (`cgsd`) and report (`cgsr`) generators |
| Does not belong here | looks — colour, type, spacing tokens (`cdsl`); brand names and marks (`cdsb`); tone (`cdst`); outlines (`cdso`); slide decks (`cdsd`); app UI (`cdsu`); web design layouts (`cdsw`); exact graphics (`cdsg`); making a page per request (`cgs`) |

## Layout

| Path | Holds |
|---|---|
| [form.toml](form.toml) | what can be decided for a page |
| [guide.md](guide.md) | how to describe a page well, and where the form comes from |
| [entries/](entries/) | one folder per entry (`entry.toml`, `words.md`, `examples/`); sub-folders are sublevels |
| [shared/](shared/) | descriptions that combine with any entry (`entry + shared`) |

The layout and feedback loop are shared across all categories in `cds/docs/` (`CONCEPT.md`, `LAYOUT.md`, `LOOP.md`).

`cds check .` checks this repository; `cds` comes from <https://git.corbet.ch/corbet-design/cln-cds>.
