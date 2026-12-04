# LaTeX Report Template

A LaTeX template for university assignments and technical reports, with English
and Swedish language settings, a configurable title page, mathematical
typesetting, code listings, and an IEEE-style bibliography.

## Requirements

- A LaTeX distribution such as TeX Live or MiKTeX, and the `latexmk` and
  `biber` programs installed.

## Build

From the project directory, run:

```sh
latexmk main.tex
```

This creates `main.pdf` and stores auxiliary build files in `.build/`. To build
with an alternate engine, use one of:

```sh
latexmk -lualatex main.tex
latexmk -xelatex main.tex
```

Remove generated files with:

```sh
latexmk -C
```

## Getting Started

1. Edit the document metadata in `metadata.tex`: the course name, title, date,
   author list, abstract, and title-page image and note.
2. Every metadata field is optional. Comment out a field's `\newcommand` to
   hide it, or uncomment it to show it. The abstract, image, and note are
   commented out by default. The title is also shown in the page header, and
   the header is left blank when the title is removed.
3. Set `\swedishtrue` in `main.tex` to use Swedish, or leave `\swedishfalse`
   for English. Set `\tocfalse` to leave out the table of contents.
4. Replace the example body, equations, figure, and appendix with your content.
5. Replace the sample entries in `references.bib` with your own references.
   Cite entries in the document with `\cite{key}`. The bibliography is printed
   near the end of `main.tex`.

The title-page layout is in `titlepage.tex`. Optional features and formatting
settings are kept in separate files in `options/`. Turn them on or off by
commenting or uncommenting the corresponding `\input` lines in `main.tex`. If
you turn on `options/fonts.tex`, select LuaLaTeX or XeLaTeX and configure the
font in that file.

## Project Layout

| File                      | Purpose                                                           |
|---------------------------|-------------------------------------------------------------------|
| `main.tex`                | Document settings, enabled options, and report content            |
| `metadata.tex`            | Title, course, date, authors, abstract, and title-page image/note |
| `titlepage.tex`           | Title-page layout                                                 |
| `references.bib`          | Bibliography database (contains example references)               |
| `latexmkrc`               | Build settings                                                    |
| `options/code.tex`        | Source-code listing style and verbatim text handling              |
| `options/base.tex`        | Page layout and common packages                                   |
| `options/colors.tex`      | Color definitions                                                 |
| `options/mathematics.tex` | Math and units support                                            |
| `options/figures.tex`     | Figure/table placement and caption formatting                     |
| `options/fancy.tex`       | Headers and footers                                               |
| `options/references.tex`  | Bibliography settings                                             |
| `options/appendix.tex`    | Appendix support                                                  |
| `options/commands.tex`    | Custom document commands                                          |
| `options/fonts.tex`       | Optional font configuration                                       |
| `options/sections.tex`    | Custom heading formatting                                         |
| `options/extras.tex`      | Optional additional settings                                      |
| `options/footnotes.tex`   | Custom footnote layout                                            |
| `options/draft.tex`       | Exclude figures and tables, replaces images with empty frames     |
