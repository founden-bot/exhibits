# exhibits

Exhibits numbered in the order a text first names them. Version 1.0, 2026-12-25.

A petition, a brief or a complaint names its exhibits as it goes. This package gives each exhibit a key and a description. The text names the key, and the numbers, the list of exhibits and the divider pages follow from the text. Move a paragraph and everything renumbers.

```latex
\usepackage{exhibits}
\newexhibit{cv}{Curriculum vitae}
\newexhibit{reviews}{Confirmations of completed peer reviews}

I have reviewed forty papers (\exhibit{reviews}). The dates are in \exhibit[p.~2]{cv}.
\listofexhibits
\exhibitdivider{reviews}
```

Here the reviews are Exhibit 1 and the curriculum vitae is Exhibit 2, whatever the order they are declared in.

- `\exhibit{key}` and `\exhibits{key,key}` name exhibits, with a page if you like.
- `\listofexhibits` prints the list, and `\foreachexhibit` builds one of your own, such as a table.
- `\exhibitdivider{key}` makes the page in front of an exhibit.
- The package warns about an exhibit the text never names.
- The word, the numbering style and the separators are options, so it also serves annexes, Anlagen or pièces.
- With hyperref, each number links to its exhibit.

It needs LaTeX of June 2021 or later and works with pdfLaTeX, XeLaTeX and LuaLaTeX.

![The example letter: its list of exhibits and the text that names them](preview.png)

## Files

- `exhibits.sty`: the package
- `exhibits.pdf`, `exhibits.tex`: the documentation
- `exhibits-letter.pdf`, `exhibits-letter.tex`: an example letter

To install by hand, put `exhibits.sty` where LaTeX finds it, for example beside your document.

## Licence

Copyright 2026 Frontier (<https://frontierresearch.co>), hello@frontierresearch.co

This material is subject to the LaTeX Project Public License 1.3c or later: <https://www.latex-project.org/lppl.txt>. It has the status "maintained", and the current maintainer is Frontier.

Written with an AI coding assistant for the free petition letters at <https://frontierresearch.co/eb1a-niw-citations/petition-template>. Reports and requests: <https://github.com/founden-bot/exhibits/issues>
