# Edwin Agnew's website

A one-page site built with [Astro](https://astro.build). Plain HTML and CSS, no JavaScript sent to the browser.

## Changing things

| To change…                         | Edit                                  |
| ---------------------------------- | ------------------------------------- |
| Any words: intro, papers, projects | `content/home.md`                     |
| A description under a paper/project | `content/home.md`: blank line, then an indented paragraph (example below) |
| The name at the top, the tab title | the lines between `---` at the top of `content/home.md` |
| The CV                             | replace `public/cv.pdf`               |
| The flies (which, where, angle)    | the list at the top of `src/pages/index.astro` |
| Colours, fonts, spacing            | `src/styles/site.css`                 |

`content/home.md` is ordinary Markdown:

- `## Research` starts a section. Add or rename sections freely.
- A paper or project is a list item: the link on the first line, details on the next (indented by two spaces).

  ```md
  - [Title of the paper](https://link-to-it)
    with A. Author and B. Author. *Venue, 2025.*
  ```

  Co-authors go after "with", as initials and surname; Edwin's own name is left out.
- To add a short description under any paper or project (optional), leave a blank line after the
  details and write it indented by two spaces. It shows in slightly smaller text below the details;
  items without one look the same as before.

  ```md
  - [Title of the paper](https://link-to-it)
    with A. Author and B. Author. *Venue, 2025.*

    A sentence or two about what the paper does.
  ```

  The blank line and the two spaces both matter: without the blank line the description runs on
  from the details line; without the indent it isn't part of the item.
- `<!-- ... -->` is a comment: it stays in the file but doesn't show on the page. Descriptions marked
  `<!-- placeholder: Edwin to rewrite -->` are first drafts.

- `[words](https://address)` makes a link; `*words*` makes italics.

## Running it

```sh
npm install        # once
npm run dev        # preview at http://localhost:4321, updates as you save
npm run build      # build the finished site into dist/
```

## Files

- `content/home.md`: the words
- `src/pages/index.astro`: the page layout and the flies
- `src/styles/site.css`: the styles
- `public/`: files served as they are (the fly drawings, the CV)
