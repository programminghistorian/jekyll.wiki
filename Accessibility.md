Collecting a few pieces about technical implementations as they pertained to accessibility. 

### Translating Alt Text for Shared Images

We use the same translation strategy for sharing translated alt text for images that are shared across the site. The top of the "contribute" page, for example, has an image that is shared across the different language publications. To implement this, we first create a section in _date/snippets.yml for a new set of alt text like this:

```yams
write-a-lesson-image-alt:
  en: A woman at a desk writing.
  es:
  fr: 
  pt: 
```


Then, each page can use the same piece of markup to introduce the image with translated alt text:

`<img src="{{site.baseurl}}/images/author-sm.png" class="garnish rounded float-right" alt="{{ site.data.snippets.write-a-lesson-image-alt[page.lang] }}"/>`

The important piece here is alt="{{ site.data.snippets.write-a-lesson-image-alt[page.lang] }}" - this fills in the alt text for the image with translated language.