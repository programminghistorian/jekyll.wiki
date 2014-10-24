This page documents the workflow for adding a *new* lesson to the Programming Historian site, beginning from the draft phase to the publication phase.

## Write the Lesson in Markdown

The **Author** should draft the lesson in a text editor using Markdown syntax, as described in the [Markdown Style Guide](https://github.com/programminghistorian/jekyll/wiki/Markdown-Style-Guide) for our site.

## Name the Lesson File

The **Editor** should suggest a name for the new lesson file that conforms to these guidelines:

- Make the filename short, but descriptive; this filename will eventually become the slug for the lesson's URL when published.
- Do not put spaces in the filename; use hyphens instead.
- The filename extension should be `.md` so that GitHub will generate a preview of the lesson.

## Add the Metadata Block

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

## Create the Lesson File

Once the lesson file has been drafted and named, there are *two options* for adding it to the Programming Historian GitHub repo so that the **Editor**, **Author**, and any reviewers can begin the process of editing it.

### Option A: Have the Author Submit a Pull Request

If the **Author** is familiar with the process of submitting a "pull request" on GitHub, he or she can fork the Jekyll repo, add the lesson file, and submit a pull request that an **Editor** can then accept.

### Option B: Have the Editor Create the Lesson File

Another option, recommended if either author or editor is unfamiliar with "pull requests," is for the **Author** to email the Markdown file to the **Editor**, who can then *copy and paste* the text from that file into a new file in our repo using GitHub's browser functionality.

First, navigate to the [drafts directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/lessons/drafts) in the lessons folder of our repo. Then click on the plus sign to "create a new file here."

![](https://cloud.githubusercontent.com/assets/1126864/4265405/40862476-3c4f-11e4-8daf-d42987c929bf.png)

As long as the lesson is in the `drafts` directory, it will not be published on the Programming Historian site.

## Push Images

If the lesson has any images, they need to be placed in the [images directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/images) at the root of our repository. This can be done by an author pull request, or by an editor who has "push" access to the repo. If you are unsure how to upload images file to the GitHub repository, email a zip file containing all the images to an editor who can "push" them online.

If you want the images to be seen in the GitHub preview, you should use syntax like this:

    ![Description of image](../images/filename.png)

The `../` is important if you are trying to get the images to show up within GitHub's preview of the draft. Ultimately, when the lesson is published, you'll need to use the Figure syntax described in our [Markdown Style Guide](https://github.com/programminghistorian/jekyll/wiki/Markdown-Style-Guide#figures).

## Create Author Bio

If the lesson has been written by a new author, you'll need to add information about the author to the site's [authors directory](https://github.com/programminghistorian/jekyll/blob/gh-pages/_data/authors.yml). Follow the syntax for the examples already included there:

```yaml
- name: Jim Clifford
  bio: |
       Jim Clifford is an assistant professor in the Department of History 
       at the University of Saskatchewan.
```

Whitespace is important, so be sure that the indentation matches the other examples.

## Publish Lesson

When the lesson is ready to be published, the easiest way to do so is to use a `git mv` at the command line to move it out of the drafts directory and into the lessons directory, and then "push" the changes to the repo. This will preserve the commit history.