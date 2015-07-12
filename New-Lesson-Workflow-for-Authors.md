PLEASE NOTE THIS DOCUMENT DOES NOT CONTAIN THE MOST UP TO DATE INFORMATION. THE MOST UP TO DATE INSTRUCTIONS CAN BE FOUND AT http://programminghistorian.org/new-lesson-workflow

This page documents the authorial workflow for adding a *new* lesson to the Programming Historian site, beginning from the draft phase to the publication phase. It is written primarily for lesson authors.

## Contact an editor
If you have an idea for a new lesson, or have already written a tutorial for some reason that you think could be adapted for the Programming Historian, [contact an editor](http://programminghistorian.org/project-team#editorial-board) about your idea. The editor will post the tentative lesson title, a brief description, and the author will be added to the public Lesson Pipeline wiki page. 

## Lessons must be submitted in Markdown

All new lessons should be submitted as Markdown files (ideally created as such, but at least converted to Markdown from another format), as described in the [Markdown Style Guide](https://github.com/programminghistorian/jekyll/wiki/Markdown-Style-Guide) for our site. 

We recommend that you draft your lesson in a plain text editor on your computer, such as the free TextEdit or TextWrangler for Mac, or Notepad or Notepad++ on Windows. If you are unfamiliar with plain text editing and Markdown, you may wish to read the Programming Historian lesson on [Sustainable Authorship in Plain Text](http://programminghistorian.org/lessons/sustainable-authorship-in-plain-text-using-pandoc-and-markdown).

## Name the Lesson File
Name your new new lesson file following these guidelines:

- Make the filename short, but descriptive; this filename will eventually become the slug for the lesson's URL when published.
- Do not put spaces in the filename; use hyphens instead.
- The filename extension should be `.md` so that GitHub will generate a preview of the lesson.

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

## Submit your Lesson with a Pull Request

Once your lesson file has been drafted and named, you should submit it for review by creating a "pull request" on GitHub. While there are various ways to do this, using both command line tools and programs like GitHub for Mac, it is also possible to create a basic pull request using nothing but your web browser---even if you have never used GitHub or git before.

### The Quickest Way to Make a Pull Request

1. Make sure you have created an account on GitHub and are logged in.
2. Navigate to the Programming Historian repository at https://github.com/programminghistorian/jekyll.
3. Click on the "Fork" button in the upper-right-hand corner, just below your profile picture. After a few seconds, you will now be on the page for your "forked" repo; take a look at the URL to see how it differs from the main Programming Historian repo. It will look something like this: https://github.com/YOUR_USERNAME/jekyll.
4. Locate the drop-down "branch" menu, in the upper-left hand corner of the page. It should show "gh-pages" as the branch you are currently on. Click on this drop-down menu, and notice that you can navigate to a different branch or create a new one. You need to create a new branch, and you can do so by beginning to type the name for your branch in the text box. It is easiest to use the same name you used for your lesson file, but without the file extension. Once you've typed in your new branch name, click on "Create branch" or just hit enter. GitHub will automatically switch to this new branch, which you can confirm by looking at the same drop-down menu you found at the beginning of this step.
5. Scroll down and click on the `lessons` folder. 
6. Look for the hyperlinked plus-sign (`+`) at the top of the page. Hovering over it with your mouse, you should see a message that says "Create New File Here." Click on that plus sign.
7. Now you will see the screen where you will enter your lesson. Enter the name of your local file, following the conventions described above and being sure to use the `.md` file extension. Then, copy and paste the text of your lesson from your text editor.
8. Scroll down until you see the green "Commit New File" button. Click on this button, leaving all the default options as they are. On the screen that now appears, you should see a message at the top of the page that reads "This branch is 1 commit ahead of programminghistorian:gh-pages." To the right of this message is a link that reads "Pull Request." Click on that link, and then click on the green "Create Pull Request" button. (If you'd like, you can also add a comment in the provided box before creating your pull request. For example, you might want to mention the name of the editor you've been working with, or ask for feedback about a specific part of your lesson.)

That's it! You've submitted your new lesson via pull request! You should now see your lesson listed with the other [pending pull requests on our repo](https://github.com/programminghistorian/jekyll/pulls). If you click on the Pull Request there, you can make additional comments. Editors or reviewers may also leave comments for you here. 

If someone suggests changes to your Pull Request that you would like to implement in your lesson, navigate back to your "forked" repository (the one that contains your username in the URL). Then, locate the drop-down menu for "branches" near the top of the page, click on it, and select the branch that you created when submitting your pull request. (There should also be a link directly to this branch on the "Pull Request" page.) Now, after confirming you are on your fork and your new branch, find your lesson in the lessons directory, click on it, and click the pencil icon in the upper-right-hand corner, which allows you to edit the file in the browser. Once you make the desired edits, scroll to the bottom, briefly describe your changes in the provided text boxes, and click the green "Commit Changes" button. Your new changes should now automatically be included in your original Pull Request.

Once the Programming Historian's editorial team has decided that your lesson is ready for publication, we will "accept" the pull request and it will be merged into our main repository. When that process is completed, the "Pull Request" will be closed. 

### The Better Way to Submit a Pull Request

If all you intend to do is submit one lesson to Programming Historian and never contribute to the GitHub repo again, the above method should work for you. However, we hope you'll want to continue contributing to the Programming Historian in the future! That's why we encourage you to learn more about GitHub and the git workflow using [GitHub Guides](https://guides.github.com/activities/forking/), official directions for [forking](https://help.github.com/articles/fork-a-repo/) and [pull requesting](https://help.github.com/articles/using-pull-requests/) or [independent tutorials](https://gun.io/blog/how-to-github-fork-branch-and-pull-request/). Richard Zach's [Git for Philosophers](https://github.com/rzach/git4phi) is a helpful introduction to collaborative writing on GitHub aimed at academics in the humanities.

The web-browser-only method described above has several limitations; you'll need to learn some terminal commands or one of GitHub's free graphical programs like GitHub for Mac if you ever want to do either of the following:

- Add image or data files to your pull request.
- Use your forked repository to contribute to the Programming Historian again in the future by "syncing" your fork with our repo, which will probably change by the time you decide to make another submission or suggest a change.

So, while you can begin the process of contributing to the Programming Historian as an author by using only your browser, we encourage you to seek out GitHub and git tutorials online or contact your editor for advice about how to learn more.

## Pushing Images or other required resources
Just as you added your lesson with a pull request, you'll need to do the same for your images. Images need to be placed in the [images directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/images) at the root of our repository. Similarly, data files linked from the lessons should go in the [assets directory](https://github.com/programminghistorian/jekyll/tree/gh-pages/assets).

When you have placed all of your images in the images directory, you should issue a pull request so that they can be merged into the main PH repository.


## Send the Editor an Author Bio
After submitting a lesson via a pull request. if you haven't done so already, send the editor a short 1-2 sentence bio statement, following the model of other lessons.