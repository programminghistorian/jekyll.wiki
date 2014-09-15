The following page-in-progress documents the workflow for adding a *new* lesson to the Programming Historian site.

## Create Lesson File

Navigate to the [drafts directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/lessons/drafts) in the lessons folder of our repo. Then click on the plus sign to "create a new file here."

![](https://cloud.githubusercontent.com/assets/1126864/4265405/40862476-3c4f-11e4-8daf-d42987c929bf.png)

As long as the lesson is in the `drafts` directory, it will not be published on the Programming Historian site.

## Name the Lesson File

The name for the new lesson file should conform to these guidelines:

- Make the filename short, but descriptive; this filename will eventually become the slug for the lesson's URL when published.
- Do not put spaces in the filename; use hyphens instead.
- The filename extension should be `.md` so that GitHub will generate a preview of the lesson.

## Push Images

If the lesson has any images, they need to be placed in the [images directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/images) at the root of our repository. If you are unsure how to upload images file to the GitHub repository, email a zip file containing all the images to an editor who can "push" them online.

If you want the images to be seen in the GitHub preview, you should use syntax like this:

    ![Description of image](../../images/filename.png)

The `../../` is important if you are trying to get the images to show up within GitHub's preview of the draft. Ultimately, when the lesson is published, you'll need to use the Figure syntax described in our [Markdown Style Guide](https://github.com/programminghistorian/jekyll/wiki/Markdown-Style-Guide#figures).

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