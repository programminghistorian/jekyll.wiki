**Preface FOR CURRENT EDITORS**: All changes to the site, from editing core Jekyll files like `_layouts` or `_includes` and making structural edits, to minor typo fixes, need to be done via a Pull Request (PR). This guide walks users through the process. This is essential to both reduce errors, and to ensure that translated pages stay in sync. 

This Wiki has two main components. The first walks users through the process of fixing site content with the GitHub GUI interface. The second walks users through making more in-depth technical contributions.

# Managing Git/GitHub

Both [Atom](https://atom.io/) and [VSCode](https://code.visualstudio.com/) integrate with Git, so it's easy to both edit the files locally as well as branch, commit, push, and pull code.

Visualizing the branch structure can sometimes be useful, and  [GitKraken](https://www.gitkraken.com/) does this ok.

# Liquid Markup

All of the curly-braces in our site code are part of the [Liquid templating system](https://shopify.github.io/liquid/). Jekyll also [provides a few additional Liquid commands](https://jekyllrb.com/docs/liquid/filters/).

# Fixing Content on the Site

In this section, I will walk through a minor change. 

## The Issue

A user opens up an issue, noting a bit of confusion about part of our [Project Scholarship](https://programminghistorian.org/research) page. 

![fig1](https://user-images.githubusercontent.com/3834704/32020691-0acd90be-b99f-11e7-91ea-b7d2d8121ba5.png)

I visit the [issue](https://github.com/programminghistorian/jekyll/issues/637) and the process begins. I'm the editor who is going to fix this! First, I assign myself to the ticket. I do so by clicking on the "gear" icon next to Assignees, and clicking my own name. This is important because as I work on this, I don't want anybody else to do so - otherwise we'll duplicate work, and possibly have to fix conflicts between our edits!

## The Branch

Now that there is an issue that you are working on, I need to open up a new branch. On the [main repository page for the Programming Historian](https://github.com/programminghistorian/jekyll), I open up a new branch. I do so by using the drop-down menu from the current branch and typing in a new name.

An ideal name is the name of the issue. In my case, the issue was #637, so the branch should be called Issue-637.

![fig2](https://user-images.githubusercontent.com/3834704/32020692-0adae1b0-b99f-11e7-8807-5e090318fb72.png)

You will now notice that the drop-down menu reads "Issue-637," not gh-pages. It now currently says that "This branch is even with gh-pages." That's because I haven't made any changes yet.

## The Change

Let's make the change. In this case, I open up the markdown file: `research.md` at <https://github.com/programminghistorian/jekyll/blob/Issue-637/research.md>. Notice that on the page, I am still on the Issue-637 branch.

![fig3](https://user-images.githubusercontent.com/3834704/32020693-0ae7ebe4-b99f-11e7-8592-7b11132b844b.png)

Now I click the "edit" button (the pencil in recent versions of the interface) to make my edits. In this case, I am adding in the coordinates for our managing editor's e-mail address. 

I then scroll down, and I can put information on the changes. Note that my title refers to the Issue #, and my extended description provides further detail.

![fig4](https://user-images.githubusercontent.com/3834704/32020695-0affbd82-b99f-11e7-861c-4558f7821774.png)

Make sure that the "Commit directly to the Issue-637 branch" radio icon is selected.

## The Additional Change

Imagine that we've committed our changes to the Issue-637 branch, we go away from our system, but then suddenly realize later on that we need to add to the Pull Request. Alternatively, during the next stage, changes might be requested.

The first thing we need to do is to go back to the repository on GitHub.com and make sure we are still on issue-637.

In the case below, we see that we are back on gh-pages. We need to manually select Issue-637 again from the drop down menu.

![](https://user-images.githubusercontent.com/3834704/37658541-28cdece2-2c24-11e8-899b-24e9ad8f2db5.png)

I can tell that it is working, because after selecting that I now see "This branch is 1 commit ahead of gh-pages." Now I can go and make my additional change, making sure to also continue pushing it to the Issue-637 branch.

![](https://user-images.githubusercontent.com/3834704/37658618-5a9abb60-2c24-11e8-90f7-2d0532966a65.png)

## The Pull Request

Now I go back to the [main repository page](https://github.com/programminghistorian/jekyll). You can see that Issue-637 was recently pushed, and is now "1 commit ahead of gh-pages." Or more if we've done more than one change. Our next step is to open up a pull request, so we can incorporate these changes into the main repository.

Click on "Pull Request" as seen in the image below.

![fig5](https://user-images.githubusercontent.com/3834704/32020696-0b415ada-b99f-11e7-9746-7487cc43ef14.png)

I then fill out the template. For title, I decide to put: "Updating contact information on research page, closes #637." This both describes the pull request, and will close the issue when it is merged.

In the text, I describe what the change does. I then add a "reviewer" as a Spanish-language editor, so that they are notified and update their version accordingly. If the change is an edit that requires some member of a team, but not a specific person, to review and add a translation, you may do so by setting the reviewer to:

- programminghistorian/spanish-team
- programminghistorian/english-team
- programminghistorian/french-team
- programminghistorian/technical-team

This will send a notification to all members of that team, and any one of them may then sign off on the review.


![fig6](https://user-images.githubusercontent.com/3834704/32020698-0b56055c-b99f-11e7-95c1-46d60e515547.png)

I now click "Create pull request."

## Merging

We now have a pull request! The next steps will be standardized:

* Checks will complete. Travis-CI will build the site, to check for broken links or any other errors that might have happened. 
* A live preview of the website incorporating your pull request will be generated on Netlify.
* Reviews will be carried out. A language-team member will make note of the changes and begin to stage their own changes.
* Other team members might weigh in and ask for further changes.

To look at your changes online, scroll to the bottom of the pull request page and click the "Show all checks" link. In the list of checks, you should see several for Netlify. One of the Netlify options should be called **deploy/netlify**.

![netlify check link](https://user-images.githubusercontent.com/4392604/36358190-c3d15de6-14be-11e8-9485-683d161e0e97.png)

Clicking on the "details" link in this row will open up a temporary version of the _Programming Historian_ site hosted on <netlify.com> based on your pull request. Note that the URL will show the number of the pull request:

![netlify url screenshot](https://user-images.githubusercontent.com/4392604/36358170-726cb126-14be-11e8-992f-45f3a55af27d.png)

### Checking Travis for errors

When you create a pull request, [Travis CI](https://travis-ci.com) will build the code and check for errors in metadata or broken links. If your site passes, you will see the following in the status checks near the bottom of the PR page:

![](https://user-images.githubusercontent.com/4392604/79075411-aa3e5c00-7cc0-11ea-818e-113a9cbeb2ac.png)

However, if there is a problem, this check will show up as Failed. Click on "Details", and then click on "the build" on the following page:

![](https://user-images.githubusercontent.com/4392604/79075415-af031000-7cc0-11ea-8487-ee41417bc0d9.png)

Scroll to the bottom of the Travis report to see the listed errors:

![](https://user-images.githubusercontent.com/4392604/79075418-b2969700-7cc0-11ea-8204-4194ab12f1d8.png)

### Common Travis errors

Most of the checks have self-explanatory error messages, and many of them will refer to a broken link that has gone stale since last uploading files. But there are a few more confusing Jekyll errors that occur when you have errors in your YAML formatting:

`YAML Exception reading ...: could not find expected ':' while scanning a simple key at line 10 column 1 `

You probably forgot to put a colon `:` correctly in one of the lines in your YAML header.

`YAML Exception reading ...: mapping values are not allowed in this context at line...`

You have improperly indented one or more lines in the YAML header.

`YAML Exception reading ...: (<unknown>): did not find expected key while parsing a block mapping at line...`

You have incorrectly nested single and/or double quotes (`"`, `'`) in one of your YAML lines. This most often happens in the `title` or `abstract` sections. To avoid this, use the "pipe" syntax for adding in blocks of text that might contain double or single quotes:

```
abstract: |
  Here's text with "quote marks anywhere we want
```

Also check to see that you are properly escaping quote marks when you use them in figure captions:

```
{% include figure.html caption="This caption contains \"quote\" marks" %}
```

### Adding a PR review

If you're asked to review a PR, you can start the process by scrolling to the bottom of the pull request page and clicking the "Add your review" link. This will open up a page showing all of the changes in the pull request. Clicking the button "Review changes" will open a menu where you can add comments and choose the review type.

![Pull request review page](https://user-images.githubusercontent.com/4392604/36358235-bc043466-14bf-11e8-9d98-8473da2e5f56.png)

If the PR is complete without any additional changes, then select "Approve" and click "Submit Review". If the author needs to make changes, then instead you can select "Request Changes" and explain your choice.

If you want to make changes to the PR yourself, then follow the instructions below on "Responding to a PR review". Don't forget to come back to the review and add your final approval once the PR is ready with your edits.

### Responding to a PR review

Let's imagine a change request comes in:

>Change requested: let's mention Jessica's name in the text, rather than just a nebulous "managing editor."

I agree, so I decide to go back and edit the branch. I go back to the [main repository page](https://github.com/programminghistorian/jekyll), and now have to re-select the branch. I repeat the steps as above: select the branch, find the file, edit the file, and then commit the change on branch Issue-637 again.

![fig7](https://user-images.githubusercontent.com/3834704/32020700-0b7a7ec8-b99f-11e7-8596-a9bc8fba9f02.png)

When I go back to the pull request, it has been automatically updated!

![fig8](https://user-images.githubusercontent.com/3834704/32020778-4653095c-b99f-11e7-92bc-acdf9f387f55.png)

We are now ready for the merge. Once a representative from all the relevant teams has noted the change and the checks have passed, hit the big green button. Once it is merged, the Pull Request will have an option to delete your branch. Please do so.

Your change will now be live.

# Developing this site locally

If you intend to make a technical contribution to the underlying templates for this site, please make sure you follow the best practices outlined here.

(If you are looking to make a contribution or edit to the _content_ of a lesson, [see our contributor guidelines instead](http://programminghistorian.org/contribute).)

This brief guide assumes that you are generally familiar with git, GitHub, and Jekyll. _PH_ has two great introductions to these technologies:

- [GitHub lesson](http://programminghistorian.org/lessons/getting-started-with-github-desktop)
- [Jekyll lesson](http://programminghistorian.org/lessons/building-static-sites-with-jekyll-github-pages)

If you have any questions about this guide, or about a potential technical contribution, create an issue and tag the technical team lead for _PH_, @mdlincoln.

## 1. Forking the repository

We welcome contributions from everyone via Pull Request. To start that process, fork the repository so you can begin coding in your own copy of it.

## 2. Setting up a GitHub pages development environment

This site is built via Jekyll, using GitHub Pages as a hosting service. This means that all code in this GitHub repo is processed by GitHub servers to produce the HTML pages that readers see. If you want to preview what this generated site looks like on your own computer, you need to make sure you are using the same versions of Jekyll and its dependencies that GitHub does.

1. [Set up Jekyll dependencies.](http://programminghistorian.org/lessons/building-static-sites-with-jekyll-github-pages#section2)
2. Fork the programming historian repository, and clone that fork to your local machine.
3. Ensure you have the "bundler" gem installed by running the command:

```
gem install bundler
```

4. `cd` into your clone of the PH repository, and run the command `bundle install`. This will install all the additional necessary gems to keep you up to date with the gem versions being used on GitHub, and by the rest of the team.
5. Run `bundle exec jekyll serve --watch` to generate the site and start a local webserver. You can then preview the local version of the site by going to `http://localhost:4000` in your web browser.

### 3. Push your changes and open a Pull Request

Once you've made your edits, push them back to your fork of the repository and [open a pull request](https://help.github.com/articles/about-pull-requests/).

(Note: if you want to make a live preview of your changes for others to look at, see "Modifying `baseurl` in `_config.yml`" below.)

### 4. Check your PR status

We use [Travis CI](https://travis-ci.org/) and [htmlproofer](https://github.com/gjtorikian/html-proofer) to check that the site builds properly, and that none of the internal or external links on the site are broken. When you make a pull request (and, as a collaborator, when you push any commit), Travis will automatically try to build the site and check for problems. This usually takes a minute or two, and the results will appear as a green check mark, or a red X.

![travis build results screenshot](images/travis_build_error.png)

If your build has an error, you can click on the "Details" button and then "the build" to view the build logs (see above for screenshots). If you scroll to the bottom, you'll see an error report that may list URLs that led to unresponsive pages. If you can see how to fix it, then do! Otherwise, one of the PH editors will help resolve the problem. All build and broken-link errors must be fixed before any changes can be merged in to the site.

### 5. Preview how your PR looks when built into HTML

_The Programming Historian_ repository is currently integrated with the static site building service [Netlify](https://www.netlify.com/). Much like the [Travis CI integration](https://programminghistorian.org/posts/infrastructure-at-ph) tests the internal and external linking structure of our site every time a new commit is pushed to the repository, Netlify offers a live web preview of pull requests and branches.

The site is currently mirrored at the address <http://ph-dev.netlify.com>. Any branches or pull requests are deployed on custom-named subdomains. For example, if you have opened a pull request with the number #123, then the live preview will be published at <http://deploy-preview-123--ph-dev.netlify.com>. 

You don't need to memorize this pattern, however. If you open a new pull request, you will see a panel below the comments section that displays the status of Travis CI and Netlify builds. To open the Netlify build, click on "Show all checks", and then click on the "Details" link for the Netlify check. There might be several options for Netlify, but you want the one that reads "deploy/netlify":

<img width="795" alt="screen shot 2017-08-23 at 1 50 30 pm" src="https://user-images.githubusercontent.com/4392604/29637799-1f69f100-880a-11e7-9def-a13a34e9b15a.png">

## Best practices

### Filenames with special characters

Some files in this repository have non-ASCII characters such as `ñ`. Some earlier versions of Git and OS X get confused by these Unicode characters, and will register that a file has changed when, in fact, none has. These errors can be addressed by running the following command:

```sh
git config --global core.precomposeunicode true
```

When in doubt, do not `git add` files with special characters unless you are certain that you have created or modified them.