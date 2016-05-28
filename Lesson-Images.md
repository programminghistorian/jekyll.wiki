#This material has all been moved to http://programminghistorian.org/editor-guidelines

### Selecting an Image
Here are a few places to look for lesson images:
* [British Library](https://www.flickr.com/photos/britishlibrary)
* [Internet Archive Book Images](https://www.flickr.com/photos/internetarchivebookimages)
* [Virtual Manuscript Library of Switzerland](https://www.flickr.com/photos/e-codices)
* [Library of Congress Maps](http://www.loc.gov/maps/collections)

Ensure that the image matches the style of the other images (it should be a book image, not a photograph), is at least 200 pixels in both dimensions, and is not copyright restricted.

### Preparing the Image
Save the original image. The filename should be the same as the corresponding lesson’s URL slug with `-original` at the end, and the filetype should be `.png`. For example, the lesson “Cleaning Data with OpenRefine” has the URL slug `cleaning-data-with-openrefine`, so its original lesson image filename should be `cleaning-data-with-openrefine-original.png`.

Then, create a new copy of the image. Crop it to a square without removing any important features. Change the dimensions to 200x200 pixels. Convert the image to grayscale. Perform any adjustments necessary to make it conform to the other lesson images, such as lightening or darkening it, or altering the contrast. Save this new image as the lesson’s URL slug. In our previous example, the filename would be `cleaning-data-with-openrefine.png`.

### Adding the Image
Upload the original image to the [gallery/originals](https://github.com/programminghistorian/jekyll/tree/gh-pages/gallery/originals) folder, and upload the edited image to the [gallery](https://github.com/programminghistorian/jekyll/tree/gh-pages/gallery) folder.

Add the image to the lessons page by editing the HTML in [lessons/index.md](https://github.com/programminghistorian/jekyll/blob/gh-pages/lessons/index.md) so that the image source matches the new image’s file location. In our previous example, the HTML line would be: `<img src="../gallery/cleaning-data-with-openrefine.png">`. The new image should appear on the [Lessons page]( http://programminghistorian.org/lessons)!