Most of the syntax described in [Markdown Basics](https://help.github.com/articles/markdown-basics) and [Github Flavored Markdown](https://help.github.com/articles/github-flavored-markdown) should be rendered on the Programming Historian static site, including Markdown PHP style tables. Github provides a [good beginner's guide to Markdown](https://guides.github.com/features/mastering-markdown/). For an introduction to Jekyll, see the [Jekyll Bootstrap](http://jekyllbootstrap.com/lessons/jekyll-introduction.html) site.

The following kinds of syntax will need special handling, though.

## Metadata

Jekyll (the underlying software that renders Github Pages) uses special [YAML front-matter blocks](http://jekyllrb.com/docs/frontmatter/) to store metadata about a page. Lessons on Programming Historian will need to include, at a minimum, a YAML block with these fields:

``` yaml
---
title: Data Mining the Internet Archive Collection
authors:
- Caleb McDaniel
date: 2014-03-03
reviewers: William J. Turkel
layout: default
---
```

Note that because colons are a special character in YAML, values that contain colons (for example, a title that also has a subtitle) must be handled using YAML's syntax for block literals:

``` yaml
---
title: |
    Getting Started with Topic Models: A MALLET Primer
authors:
- Ian Milligan
- Shawn Graham
- Scott Weingart
date: 2014-03-03
reviewers: William J. Turkel
layout: default
---
```

You must use the "list" format shown above for the authors field, even if there is only one author.

For more information, see the [YAML homepage](http://www.yaml.org).

## Figures

The `figure` and `figcaption` [elements provided by HTML5](http://html5doctor.com/the-figure-figcaption-elements/) provide useful ways to link text with an image, and were used extensively on the old Programming Historian site. To implement figures on the static site, use the following Liquid template line where you want the figure to go:

    {% include figure.html src="../images/filename" caption="Caption to image" %}

When the Markdown is rendered by Jekyll, this line will produce HTML that looks like this:

``` html
<figure>
    <a href="../images/filename">
       <img src="../images/filename" alt="Caption to image">
    </a>
<figcaption>
    Caption to image
</figcaption>
</figure>
```

As currently configured, the [figure include](../_includes/figure.html) will use the `src` parameter both for the image tag and as the `href` attribute for the link, and the `caption` parameter both for the image tag's `alt` attribute and the `figcaption`. (Hat tip to [Stackoverflow](http://stackoverflow.com/questions/19331362/using-an-image-caption-in-markdown-jekyll) for this nifty trick.)

Note that when figure tags are added this way, the image will not show up in the Github repo preview, but will be rendered on the live site by Jekyll. See an [example of the preview with figures here](https://github.com/programminghistorian/jekyll/blob/3c3f97d3f05dd26149a398b9daa19793fe9f7820/lessons/working-with-web-pages.md), and the [live version here](http://programminghistorian.github.io/jekyll/lessons/working-with-web-pages).

The `../images` part of the `src` path presumes that the file you are editing is within a directory that resides at the root of the repository (that is, at the same directory level as the `images` folder). Usually, these figures will appear in `lessons`, which are at the same directory level as `images`, so the `../` part of the path will enable Jekyll to find the image.

## Tables

Rarely, you may need to create HTML tables. To do so, use the [extended table syntax](https://michelf.ca/projects/php-markdown/extra/#table) provided by Markdown PHP Extra, which is enabled by a special option on our Jekyll blog.

The key principle to note is that columns are separated by pipe characters (`|`), and the header row is set off by dashes from the other rows.

Here's an example:

```
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
```

Note that the columns do not have to line up for the table to render correctly. For example, this also would work:

```
| First | Second |
| ------------- | ------------- |
| Content | Content  |
| Content Cell  | Content Cell  | 
```

Adding colons to the dashed line separating the header row from the others can also control column alignment, as explained in the [full instructions for this feature](https://michelf.ca/projects/php-markdown/extra/#table).

## Footnotes

Jekyll does not support footnotes, even though many Markdown parsers (like [pandoc](http://johnmacfarlane.net/pandoc/)) do. To make use of footnote markup, one would need to convert the Markdown to HTML on a local machine using the parser, being careful to preserve other Programming Historian specific syntax, and then push that HTML directly into the `_site` folder.

## Code Blocks

In some cases, code block formatting has been used to indicate the output of a program, rather than source code per se.  Use three backticks to represent output and three backticks followed by the language name (e.g., python) to represent code.

## Quotation Marks

Whenever possible use straight single and double quotation marks for quotes and apostrophes. The Stylesheet that we are using will convert these into so-called smart quotes.

## Emphasis Tagging

Try to use backticks for reserved code words (as in `for` loop) and file names (e.g., `obo.py`). All other emphasis is done with paired asterisks (as in *client*, *protocol*, *The Old Bailey Online*).