# How to describe pages

## 1. What pages decide, and the border

`cdsp` decides how a page is framed and structured: sheet size (or continuous flow width), orientation, single pages vs facing spreads, margins, grid, columns, measure, marginalia, openings, running furniture, paragraph breaks, pagination, and print edges. It covers books, reports, technical documents, articles, letters, mails, and structured pages.

- **Looks (`cdsl`)**: colour, typefaces, type scale, spacing tokens, corners, depth (linked via `look`). `cdsp.measure` sets target characters per line; `cdsl` sets `type-base` and `line-height` and leaves `measure` to `cdsp`.
- **Brand (`cdsb`)**: names, logos, marks; `cdsp` owns where the letterhead zone sits on `first-page`.
- **Tone (`cdst`)**: wording, language, voice. **Outlines (`cdso`)**: section sequence.
- **Decks (`cdsd`)**: slides. **UI (`cdsu`)**: interactive app screens. **Web (`cdsw`)**: older-shape web design layouts (new page compositions belong here or in `cdsu`).
- **Graphics (`cdsg`)**: charts, diagrams, icons. **Generators (`cgsp`, `cgsd`, `cgsr`)**: which rendering engine runs.

## 2. Where to start

Every entry begins with `essence` (`character`, `signature`, `never`), which is enough for a usable starting entry. Refine geometry next with five fields from `frame` and `grid`: `format`, `sides`, `margin-inner`, `margin-outer`, and `columns`.

## 3. What makes a page recognisable

Perception research (the squint test, figure-ground grouping) and book-design craft (Tschichold's canons vs asymmetrical modernism) agree that readers recognise a page before reading a word by four structural cues: **sheet frame & look** (`look`, `format`, `orientation`), **grid & marginalia silhouette** (`grid-kind`, `margin-column`, `heading-placement`), **top/bottom furniture anchors** (`header-place`, `footer-place`), and **prose block texture** (`text-alignment`, `paragraph-signal`). Together with `essence` (`character`, `signature`, `never`), those 13 fields carry `identity = true`.

Exact numeric dimensions and variants (`margin-*`, `sides`, `columns`, `opener-sinkage`) stay `identity = false` so sublevels (such as a screen edition or a multi-column appendix) can adjust them while `essence` preserves the page's overall whitespace feel and balance.

## 4. How to describe one well

**What the cited guides say.** Across the opened maker guides:
- *State what is there, not only what is not.* Anthropic (`claude-prompting`), Google (`gemini-image-prompting`), and Black Forest Labs (`flux2-prompting`) all advise describing the desired state affirmatively instead of negative prohibitions, because models struggle with negation and can accidentally render forbidden items. (OpenAI `openai-image-prompting` still permits explicit exclusions such as `"No extra text, no watermarks"`.) Keep `never` as a review and check veto (`cdsq`), and pair it with positive spatial phrasing in `character`, `signature`, and `words.md` (for example, `"generous open margins"` alongside `never = ["cramped edges"]`).
- *Specify concrete structure, not mood words alone.* OpenAI (`openai-image-prompting`) warns against relying on mood words alone and recommends naming the deliverable, layout, spacing, and exact quoted labels; Anthropic (`claude-prompting`), Google (`gemini-image-prompting`), and Black Forest Labs (`flux2-prompting`) likewise favour explicit spatial framing, with Anthropic stressing 3–5 diverse examples.

**Words (`words.md`).** State spatial rules and exceptions that flat fields omit: how verso and recto headers pair, whether the first paragraph after a heading drops its indent, where modular flowlines sit, when page numbers switch from roman to arabic, and any rare widow/orphan exceptions (generators apply sensible pagination defaults unless `words.md` overrides them).

**Examples (`examples/`).** Include 1–3 rendered spreads or pages (PDF/PNG) showing contrasting page types (`opener` beside `body`, or `first-page` beside page 2). In `example.toml`, list the exact `shows` fields, set `like`, and write a `note` saying what to inspect and what to ignore ("Look at the chapter sinkage and outer page number; ignore sample text and font.").

**Sublevels and shared entries.** Sublevels adjust operational parameters without changing core identity: a screen edition (`sides = "single"`, `binding-offset = 0`, `bleed = 0`), or an appendix (`columns = 2`, `measure = [32, 42]`). `shared/` holds cross-cutting modifiers such as print-ready imposition (`bleed = 3`, `binding-offset = 6`) or a review footer (`footer-content = ["date", "reference", "page-number"]`).

## 5. Mixing

Mixing builds a new entry (`from` names each parent and what was taken) rather than linking live to parents.

- **Can lie in between:** continuous dimensions (`margin-*`, `opener-sinkage`, `measure`, `column-gap`, `indent-size`, `paragraph-gap`, `binding-offset`, `bleed`).
- **Can be unioned or cherry-picked:** `choices` lists (`page-types`, `header-content`, `footer-content`), dropping contradictions (keep `page-numbering` unset if `page-number` is removed from both header and footer).
- **Must come whole from one parent:** `look` (a `ref` cannot be averaged; take one parent's `look` or point to a mixed `cdsl` entry) and structural commitments (`format`, `orientation`, `sides`, `grid-kind`, `columns`, `margin-column`, `text-alignment`, `paragraph-signal`, `bottom-edge`, `section-start`, `notes-placement`, `heading-placement`). Half of `facing` or 1.5 columns makes nonsense.
- **What goes wrong:** averaging classical asymmetrical spread margins with symmetric single-page margins ruins both; pairing one parent's `grid`/`measure` with another's `look` breaks line length unless `measure` and `baseline-grid` are re-checked against `cdsl`'s `type-base` and `line-height`; combining `indent` and `space` without intending `both` clutters the block; setting fractional `paragraph-gap` breaks `baseline-grid = "locked"`.
- **How one word moves fields:**
  - *warmer / literary*: widen `margin-outer` and `margin-bottom`, increase `opener-sinkage`, prefer `text-alignment = "justify"` with `paragraph-signal = "indent"`, drop `header-rule`/`footer-rule` to `none`.
  - *airier*: increase all four margins, narrow `measure`, raise `paragraph-gap` (whole lines) or `opener-sinkage`, set `bottom-edge = "ragged"`.
  - *tighter / denser*: shrink margins, raise `columns`, add `column-rule = "hairline"`, allow `hyphenation = "auto"`, cut `opener-sinkage`.
  - *more formal*: set `header-rule`/`footer-rule = "hairline"`, use `page-numbering = "page-of-total"`, choose `grid-kind = "hierarchical"` or `"modular"`.
- **Rewriting `essence`:** Never glue two old `signature` lines together. Write a fresh `character` list (strongest first) and one new `signature` naming the new page's unmistakable gesture.

## 6. Together with others

| Category | Must agree on | May contrast on purpose |
|---|---|---|
| `cdsl` (looks) | `measure` fits `type-base`; `baseline-grid` matches `line-height`; non-white `polarity`/`ground` in print needs `bleed` > 0 | warm paper `ground` with crisp geometric modular grid |
| `cdsb` (brand) | `first-page` letterhead zone accommodates mark clear-space | quiet typography framing a bold brand mark |
| `cdst` (tone) | `sentence-length`, `paragraph-length`, and `language-tag` agree with `measure`, `paragraph-signal`, and `hyphenation` | restrained classical page carrying dry/ironic prose |
| `cdso` (outlines) | `page-types` covers every section kind the outline produces (`opener`, `appendix`) | strict outline inside a loose `ragged` page flow |
| `cdsg` (graphics) | `float-width` and `columns`/`margin-column-width` match chart widths | austere prose layout with dense analytical figures |
| `cdsi` (images) | `float-width` (`full-bleed`, `spread`) matches image framing and `bleed` | calm symmetrical margins framing dramatic photography |
| `cdsj` (journeys) | `page-types` and layout flow support journey `scope` and `ordering` across printed or page-based steps | visual weight between entry opener and arrival page |

## 7. Sample (invented)

*Invented to show the shape. Never create folders under `entries/` or `shared/`; names belong to the project owner.*

```toml
# entries/sample/entry.toml (invented example only)
contract = 1
about = "Invented two-column technical brief on A4 single-sided sheets."
state = "draft"
clear = []

[fields]
character = ["crisp", "structured", "uncluttered"]
signature = "Split hairline-ruled header over two flush-left columns."
never = ["centred body prose", "full-bleed images", "first-line paragraph indents"]
format = "a4"
orientation = "portrait"
sides = "single"
margin-top = 18
margin-bottom = 22
margin-inner = 18
margin-outer = 18
grid-kind = "column"
columns = 2
column-gap = 6
measure = [38, 48]
baseline-grid = "locked"
header-place = "split"
header-content = ["document-title", "reference"]
header-rule = "hairline"
footer-place = "outer"
footer-content = ["page-number"]
page-numbering = "page-of-total"
text-alignment = "left"
paragraph-signal = "space"
paragraph-gap = 1
```

## 8. This form follows ...

This form adopts terms and structure from **W3C CSS Paged Media 3 / Multi-column 1 / Fragmentation 3** (`css-page-3`, `css-multicol-1`, `css-break-3`: `size`, `:left`/`:right`/`:first`/`:blank`, `bleed`, `column-*`, `break-before: recto|verso`), **W3C Latin Text Layout** (`dpub-latinreq`), **W3C XSL 1.1** (`xsl-fo`: page-master regions), **OASIS ODF 1.3** (`odf-1-3`: `style:page-layout-properties`, `mirrored`, `num-format`), **OOXML WordprocessingML** (`ooxml-*`: `pgSz`, `pgMar` + `gutter`, `cols`), **Typst** (`typst-page`, `typst-columns`, `typst-par`: `width`, `height`, `columns`, `numbering`), **LaTeX `geometry` & `titlesec`** (`bindingoffset`, `marginparsep`, `leftmargin`/`rightmargin`, `runin`), **DocLayNet** (`doclaynet`: page region roles), **DIN 5008** (`Form A`/`Form B` fold marks), **Butterick's Practical Typography**, **4 Types of Grids**, **PrintWiki**, **Tufte CSS**, and perception/craft research (`nng-hierarchy`, `figure-ground`, `wiki-whitespace`, `tschichold`, `canons`).

**Where it departs and why:** uses plain reader-facing names (`sides = "facing"`, `margin-inner`/`margin-outer`, `page-numbering`, `binding-offset`) instead of XML or TeX identifiers (`style:page-usage`, `w:pgMar`, `BCOR`, `folio`); adds `essence` (`character`, `signature`, `never`) and `continuous` flow (absent from fixed-sheet office schemas); leaves out colour/type tokens (`cdsl`), prose tone (`cdst`), document order (`cdso`), micro-widow/orphan floors (generator defaults or `words.md`), and prepress marks or engines (`cgsp`, `cgsd`, `cgsr`).
