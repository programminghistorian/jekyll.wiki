The following page-in-progress documents the workflow for adding a *new* lesson to the Programming Historian site.

## Create Author Bio

If the lesson has been written by a new author, you'll need to add information about the author to the site's [configuration file](https://github.com/programminghistorian/jekyll/blob/gh-pages/_config.yml). Follow the syntax for the examples already included there:

```yaml
authors:
 Jim-Clifford:
   name: Jim Clifford
   bio: |
        Jim Clifford is an assistant professor in the Department of History 
        at the University of Saskatchewan.
```

Whitespace is important, so be sure that the indentation matches the other examples.