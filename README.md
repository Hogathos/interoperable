Source for [interoperable.md](https://interoperable.md/). Interoperability requires no permission.

## Sign the letter

If you make a tool that supports Interoperable Context, open a pull request and add it to [signers.md](signers.md), in alphabetical order, followed by the open file formats and protocols it supports in lowercase, e.g. 

```md
- [Obsidian](https://obsidian.md/): .md, .canvas, .base
```

List only formats your tool reads and writes as its working data. Your app's export formats are not considered interoperable. While other tools can read the export, they can't edit your app's source.

Use the name of your tool, app, protocol or format, not your company. It will appear on [interoperable.md/signers](https://interoperable.md/signers/).

If you want to be considered for the Featured section, add your logo to `/site/assets` as a monochromatic black SVG. Use the same name as your tool, in lowercase, with a hyphen in place of spaces and punctuation, e.g. "Note App" should be `site/assets/note-app.svg`.

## Translations

Each language is a Markdown file in [letter/](letter/), e.g. `letter/de.md` for [interoperable.md/de/](https://interoperable.md/de/). To preview, run `node scripts/build.mjs` and serve `site/`.

## What doesn't fit our definition

Interoperable means the user can choose where their data is located, and many tools can read and write to it independently. For example, if you list `.sqlite`, its schema should be published separately and the database files should be in a user-definable location. If the user's data can only live within your app's storage, we don't consider this interoperability in our definition.