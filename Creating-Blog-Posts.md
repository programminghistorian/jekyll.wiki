The core of the Programming Historian website is the lessons directory, but occasionally we have news that is better shared in a blog post. Here's what to do in such cases.

## Naming the Post

First, create a new file in the `_posts` directory. Make the filename conform to this pattern:

     YYYY-MM-DD-title-of-post.md

Substitute the actual date for the abbreviations, of course. A real example filename would look like this:

     2013-08-24-new-navigation.md

Don't forget the `.md` extension at the end.

## Post Front-Matter

The metadata front matter for a post should look like this:

```yaml
---
title: New Navigation
authors:
- Name of the author
layout: post
categories: posts
---
```

You don't need to include a date, because that will be inferred from the filename.
