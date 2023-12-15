
<!-- This .md file is generated from a .qmd of the same name. Please edit that file -->

This page contains formatting notes for R4Epi authors and contributors.

## Page contents

<!-- If you add new sections, add them to the TOC here -->

- [Textbook versions](#textbook-versions)
- [Emphasizing text](#emphasizing-text)
- [Language](#language)
- [Font Awesome](#font-awesome)
- [Citations](#citations)
- [Headers](#headers)

# Textbook versions

Guidelines for creating book versions on GitHub.

- Major: physical copy editions
- Minor: new chapters, deletion of chapters, chapter reordering.
- 3rd level: significant edits to existing chapters
- Version number doesn’t change with typo (I.e., spelling and grammar)
  corrections.

# Emphasizing text

[Emphasizing
Text](https://github.com/brad-cannell/r4epi/wiki/Emphasizing-Text) has
its own page.

[Top](#top)

# Language

We want to use informal language (we, us, etc.) in the text of R4Epi. We
feel as though it makes the book feel more approachable. Additionally,
we want to convey to readers that we are learning along with them –
because we definitely are!

For example:

- **Do this:** “In that chapter, **we** also discussed a potential
  downside of nesting functions.”
- **Avoid this:**: “In that chapter, readers were introduced to the
  potential downside of nesting functions.”

[Top](#top)

# Font Awesome

[Font Awesome](https://fontawesome.com/) seems like a great tool for
adding an additional visual dimension to the textbook. Here are some
links with useful information about adding Font Awesome graphics to
Quarto documents:

- [Brad’s Test Quarto
  Book](https://brad-cannell.github.io/test_quarto_book/chapters/custom_styling.html)
- How to include fontawesome icons in Quarto documents: basic styling
  AND special effects
  ([YouTube](https://www.youtube.com/watch?v=u8EOVOjX13Y))

Here are the basics:

1.  Install the Font Awesome Quarto Extension by typing
    `quarto install extension quarto-ext/fontawesome` in the terminal.
2.  We will be asked, “Do you trust the authors of this extension?” Type
    “Yes.”
3.  We will be asked, “Would you like to continue?” Type “Yes.”
4.  There should be a new folder called `_extensions`. Inside that
    folder, there should be a folder named `fontawesome`.
5.  We will have to repeat this process any time we create a new Quarto
    project.

Now that the extension is installed, we can use the following syntax to
insert Font Awesome icons: `\{\{< fa name-of-icon >}}` (don’t include
the backslashes. They are just there to prevent GitHub from attempting
to render the code). We can find a list of icons on the [Font Awesome
website](https://fontawesome.com/search).

For example, this code creates a Font Awesome envelope:

    \{\{< fa envelope >}} (don't include the backslashes. They are just there to prevent GitHub from attempting to render the code)

However, the example above doesn’t work on this Wiki page because the
Quarto file used to create it is rendering to GitHub flavored markdown
(`format: gfm`) instead of html (`format: html`).

Here are some links with notes on using Font Awesome with GitHub
flavored markdown:

- Add to markdown:
  https://stackoverflow.com/questions/63913973/how-can-i-put-fontawesome-icons-in-markdown-readme
- GitHub repository: https://github.com/FortAwesome/Font-Awesome
- R font awesome package: https://github.com/rstudio/fontawesome

For example:

``` markdown
<img src="https://raw.githubusercontent.com/FortAwesome/Font-Awesome/6.x/svgs/solid/crown.svg" width="50" height="50">
```

Produces:
<img src="https://raw.githubusercontent.com/FortAwesome/Font-Awesome/6.x/svgs/solid/crown.svg" width="50" height="50">

[Top](#top)

# Citations

- To change the citation style, change the `csl:` argument in
  `_quarto.yml`. For example, use `csl: ama.csl` to change the citation
  style to AMA.
- Here is more information about citations from [Test Quarto
  Book](https://brad-cannell.github.io/test_quarto_book/chapters/cross_references/cross_references.html#fig-default-citation).

[Top](#top)

# Headers

- Always add a single space in between the pound sign (#) and the header
  text.
- Each level one header should have a single, high-level theme, but not
  high-level enough to (currently) warrant its own Chapter. Over time,
  we may find that what we originally thought of as a single, high-level
  theme was really more appropriate to break into multiple themes.
- Level one headers should be written in [title
  case](https://en.wikipedia.org/wiki/Title_case). All other headers
  should be written in [sentence
  case](https://en.wiktionary.org/wiki/sentence_case).

[Top](#top)
