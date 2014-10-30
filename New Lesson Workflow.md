This page documents the workflow for adding a *new* lesson to the Programming Historian site, beginning from the draft phase to the publication phase.

## Write the Lesson in Markdown

The **Author** should draft the lesson in a text editor using Markdown syntax, as described in the [Markdown Style Guide](https://github.com/programminghistorian/jekyll/wiki/Markdown-Style-Guide) for our site.

## Name the Lesson File

The **Editor** should suggest a name for the new lesson file that conforms to these guidelines:

- Make the filename short, but descriptive; this filename will eventually become the slug for the lesson's URL when published.
- Do not put spaces in the filename; use hyphens instead.
- The filename extension should be `.md` so that GitHub will generate a preview of the lesson.

## Add the Metadata Block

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

## Set "published" to "false"

GitHub Pages automatically turns any Markdown file in our lessons directory into an HTML page that can be viewed on our live site. But we don't want lessons that are still being drafted to be converted. So the editor or author should be sure to add the following line anywhere in the YAML metadata block (like, for example, after the date line):

``` yaml
published: false
```

That line will make it possible to edit and review the Markdown lesson on GitHub without it being generated as part of our live HTML site.

## Create the Lesson File

Once the lesson file has been drafted and named, there are *two options* for adding it to the Programming Historian GitHub repo so that the **Editor**, **Author**, and any reviewers can begin the process of editing it.

### Option A: The Author Submits a Pull Request

If the **Author** is familiar with the process of submitting a "pull request" on GitHub, he or she can fork the Jekyll repo, add the lesson file to the `lessons` directory, and submit a pull request that an **Editor** can then accept.

### Option B: The Editor Creates the Lesson File

Another option, recommended if either author or editor is unfamiliar with "pull requests," is for the **Author** to email the Markdown file to the **Editor**, who can then *copy and paste* the text from that file into a new file in our repo using GitHub's browser functionality.

First, navigate to the [lessons directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/lessons/) in our repo. Then click on the plus sign to "create a new file here."

![](https://cloud.githubusercontent.com/assets/1126864/4265405/40862476-3c4f-11e4-8daf-d42987c929bf.png)

Enter the hyphenated name of the file in the `Name your file . . .` box, with its `*.md` extension, and then paste the lesson sent by the editor into the editing box.

Finally, at the bottom of the page, click on the `Commit new file` button.

## Push Images

If the lesson has any images, please give them consistent, serial filenames that clearly relate to the lesson in which they will appear. It is preferable to use the same hyphenated filename slug used for the lesson itself, followed by numbers to indicate which figure it is (For example, `counting-frequencies-1.png`, `counting-frequencies-2.png`, and so on.) Make sure the images are in web-friendly formats such as PNG or JPEG.

The appropriately named images then need to be placed in the [images directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/images) at the root of our repository. Data files linked from the lessons should go in the [assets directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/assets).

This can be done by an author pull request, or by an editor who has "push" access to the repo. If you are unsure how to upload images file to the GitHub repository, email a zip file containing all the images to an editor who can "push" them online.

If you want the images to be seen in the GitHub preview, you should use syntax like this when inserting images in the draft lessons:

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

## Review the Lesson for Errors

At this point, the **Editor**, the **Author**, and any reviewers will want to carefully go over the lesson looking for errors. Since the **Editor** will have permission to edit the repo on GitHub, he or she can correct errors simply by following the instructions for [[Editing Lessons on GitHub]].

Authors and reviewers should instead suggest or make changes in **ONE** of the following ways, all of which assume they have created a GitHub account and are logged in:

- Submit pull requests for the lesson (if they are comfortable using GitHub); *OR*
- Follow the instructions for [[Reporting Issues]]; *OR*
- Comment directly on a line that needs changing.

To use this last option, the **Author** or reviewer should first navigate to the  [lessons directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/lessons/) and click on the relevant lesson. Next, click on the history button:

![](https://cloud.githubusercontent.com/assets/1126864/4781623/36c1e29e-5cb2-11e4-9ed8-df952fbd4a0b.png)

Now click on the most recent commit for the lesson:

![](https://cloud.githubusercontent.com/assets/1126864/4781629/901b4330-5cb2-11e4-9bc9-d211daa5e987.png)

Next, to comment on a line, hover over a line number, and a blue plus-sign will appear; clicking on it will open a comment box for that particular line. The line that needs fixing may be hidden; if so, click on the expand icon to show hidden lines.

![](https://cloud.githubusercontent.com/assets/1126864/4781633/27b780b4-5cb3-11e4-81aa-0ed217b94a2f.png)

Editors will be notified of these comments and can then make suggested changes.

## Publish Lesson

When the lesson is ready to be published, an **Editor** should change the metadata line that says:

``` yaml
published: false
```

So that the line instead says:

``` yaml
published: true
```

Within a few minutes, the lesson should be appear on the live site, where it can be checked again for any problems. 

## Add the Lesson to the Directory

The final step is to add a link to the lesson from lessons directory, under an appropriate category.