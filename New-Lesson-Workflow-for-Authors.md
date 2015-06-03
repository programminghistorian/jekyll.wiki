This page documents the authorial workflow for adding a *new* lesson to the Programming Historian site, beginning from the draft phase to the publication phase. It is written primarily for lesson authors/

## Contact an editor
If you have an idea for a new lesson, or have already written a tutorial for some reason that you think could be adapted for the Programming Historian, contact an editor about your idea. The editor will post the tentative lesson title, a brief description, and the author will be added to the public Lesson Pipeline wiki page. 

## Name the Lesson File
Name your new new lesson file following these guidelines:

- Make the filename short, but descriptive; this filename will eventually become the slug for the lesson's URL when published.
- Do not put spaces in the filename; use hyphens instead.
- The filename extension should be `.md` so that GitHub will generate a preview of the lesson.


## Lessons must be submitted in Markdown

All new lessons should be submitted as Markdown files (ideally created as such, but at least converted to Markdown if drafted in another language (or file format like Word), as described in the [Markdown Style Guide](https://github.com/programminghistorian/jekyll/wiki/Markdown-Style-Guide) for our site.


## Referencing Images in Lessons

If you use any images in your lesson, please give them consistent, serially numbered filenames that clearly relate to the lesson in which they will appear--ideally using the same hyphenated filename slug as the lesson itself (or an abbreviated version if the lesson title is rather long), followed by numbers to indicate which figure it is (For example, `counting-frequencies-1.png`, `counting-frequencies-2.png`, and so on.) Make sure the images are in web-friendly formats such as PNG or JPEG and sized appropriately (both in terms of pixels and bytes).

When referencing the images in your lesson (ie the Markdown code), use the syntax described in our [Markdown Style Guide](https://github.com/programminghistorian/jekyll/wiki/Markdown-Style-Guide#figures).

## Add the required Metadata Block

Jekyll (the underlying software that renders Github Pages) uses special [YAML front-matter blocks](http://jekyllrb.com/docs/frontmatter/) to store metadata about a page. Lessons on Programming Historian will need to include, at a minimum, a YAML block at the top of the lesson with these fields:

``` yaml
---
title: Data Mining the Internet Archive Collection
authors:
- Caleb McDaniel
date: 2014-03-03
reviewers:
- William J. Turkel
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
reviewers:
- William J. Turkel
layout: default
---
```

You must use the "list" format shown above for the authors and reviewers fields, even if there is only one author or reviewer.

For more information, see the [YAML homepage](http://www.yaml.org).


## Lessons must be submitted via pull requests
Once the lesson file has been drafted and named, the author should fork the Programming Historian repository (or make sure an existing fork is in sync), [following these directions](https://help.github.com/articles/fork-a-repo/), add the new tutorial to the lessons directory in the forked repository, and issue a pull request. An editor will accept the pull request to add your new lesson to the main Programming Historian repository where other people can review it, and where it will eventually be published.


## Pushing Images or other required resources
Just as you added your lesson with a pull request, you'll need to do the same for your images. Images need to be placed in the [images directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/images) at the root of our repository. Similarly, data files linked from the lessons should go in the [assets directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/assets).

When you have placed all of your images in the images directory, you should issue a pull request so that they can be merged into the main PH repository.


## Send the Editor an Author Bio
After submitting a lesson via a pull request. if you haven't done so already, send the editor a short 1-2 sentence bio statement, following the model of other lessons.