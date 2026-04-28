## Accessibility  

### Descriptive Alt-text

* We have committed to providing alt-text for all figure images, plots and graphs included in our lessons.  
* Alt-text is integrated into the liquid syntax we use to include images. The required format is:   
`{% include figure.html filename="file-name.png" alt="Visual description of figure image" caption="Caption text to display" %}`


----

| [Amy Cesal's guide to Writing Alt Text for Data Visualization](https://medium.com/nightingale/writing-alt-text-for-data-visualization-2a218ef43f81) | [The Graphs section of Diagram Center's guidance](http://diagramcenter.org/specific-guidelines-e.html) | [Harvard's guidance on Alt Text Best Practices](https://accessibility.huit.harvard.edu/describe-content-images) |
|----------|----------|----------|
| * `alt="Chart type of data type where reason for including chart"` <br>* What are your reasons for including the graph or visualisation?<br>* What idea does this visual support?<br>* What can a reader learn or understand from this visual? | * Briefly describe the graph and give a summary if one is immediately apparent <br>* Provide titles and axis labels <br>* It is not necessary to describe the visual attributes of the graph (colour, shading, line-style etc.) unless there is an explicit need <br>* If possible, convert graph data into accessible tables | * Keep it short, 1-2 sentences.<br>* Describe key specifics (names, proper nouns, locations, or action words)<br>* Describe key context<br>* No need to write 'image of' or 'picture of' <br>* Specify the type of visual: photograph, illustration, painting, cartoon, etc. <br>* No need to duplicate text that’s adjacent in the document or website |


### Template comment to guide authors

```
Hello @Author, 

The syntax which we use to embed figures within our lessons includes an 'alt-text': this descriptive element enables screen readers to read the information conveyed in the images for people with visual impairments, different learning abilities, or who cannot otherwise view them, for example due to a slow internet connection. **It's important to say that 'alt-text' should go further than repeating the figure captions.**

We have found [Amy Cesal's guide to Writing Alt Text for Data Visualization](https://medium.com/nightingale/writing-alt-text-for-data-visualization-2a218ef43f81) useful. This guide advises that alt-text for graphs and data visualisations should consist of the following:

`alt="[Chart type] of [data type] where [reason for including chart]"` 

What Amy Cesal's guide achieves is prompting an author to reflect on their _reasons_ for including the graph or visualisation. What idea does this support? What can a reader learn or understand from this visual?

[The Graphs section of Diagram Center's guidance](http://diagramcenter.org/specific-guidelines-e.html) is also useful. Some key points (relevant to all graph types) we can take away from it are:

- Briefly describe the graph and give a summary if one is immediately apparent
- Provide any titles and axis labels 
- It is not necessary to describe the visual attributes of the graph (colour, shading, line-style etc.) unless there is an explicit need
- Often, data shown in a graph can be converted into accessible tables

For general images, [Harvard's guidance](https://accessibility.huit.harvard.edu/describe-content-images) notes some useful ideas. A key point is to keep descriptions simple, and adapt them to the context and purpose for which the image is being included.

Would you feel comfortable making a first draft of the alt-text for each of the figures? This is certainly a bit time-consuming, but we believe it is very worthwhile in terms of making your [LESSON/TRANSLATION] accessible to the broadest possible audience. We would be very grateful for your support with this.


Thank you,

```