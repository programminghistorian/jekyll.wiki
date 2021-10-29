<div class="alert alert-secondary" role="alert">
  This represents part of our Contributor Guidelines, written to ensure that each author, editor, reviewer and translator who collaborates with us, understands their role. It’s important to us that the experience of all participants is positive and fair. If you have questions about these Guidelines, or if you think any aspect needs updating or improvement, please <a href="https://programminghistorian.org/en/project-team">email one of our editors</a> or <a href="https://github.com/programminghistorian/jekyll">raise an Issue via GitHub</a>.
</div>

***

### Welcome

Welcome, bienvenido/a, bienvenue, bem-vindo/a, to the _Programming Historian_ project.
Thank you for agreeing to edit a lesson!

Being an editor for _Programming Historian_ means working collaboratively and communicating openly, to support the production of lessons that will empower learning and teaching into the future.

Our editorial workflow moves through six key phases: **Submission**, **Initial Edit**, **Open Peer Review**, **Recommendation**, **Copyedit** and **Publication**. This guidance will help you navigate each phase, step-by-step.

It's important to us that each phase of the workflow is open and transparent, so we use GitHub — both as a platform for peer discussion and as a site for publication. GitHub's capacity for sophisticated version control, supports iterative and collaborative work, while also serving as a shared system for documenting our editorial actions. This guidance includes the essential technical details you will need to work within our GitHub repository.

Our website is written in [Markdown](https://en.wikipedia.org/wiki/Markdown) and we ask our authors submit their work formatted in this markup language. So, an element of background learning which will prove very useful to you is a basic understanding of the Markdown syntax. Working through Sarah Simpkin's lesson [Getting Started with Markdown](https://programminghistorian.org/en/lessons/getting-started-with-markdown) will help you develop a good grounding in this skill.

Your work as an editor with _Programming Historian_ will necessarily involve close collaboration with authors, fellow editors, translators and peer reviewers. We are proud to work within a multi-cultural, multi-lingual, and multi-skilled team. As a participant of this project, we ask you to respect our shared code of ethics:

#### Safe Spaces

The _Programming Historian_ is committed to providing a safe space for the exchange of ideas, where everyone can participate without fear of harassment or abuse. The editor plays a fundamental role in ensuring that space endures. Your job includes enforcing our anti-harassment policy at all times. If you need help, please [email one of our editors](https://programminghistorian.org/en/project-team) or our ombudsperson (Dr Ian Milligan - i2milligan@uwaterloo.ca). You can [read more about our commitment to safe spaces on the project blog](https://programminghistorian.org/posts/PH-commitment-to-diversity).

#### Anti-Harassment Policy

This is a statement of the _Programming Historian_’s principles and sets expectations for the tone and style of all communication between reviewers, authors, editors, and contributors to our public forums.

We are dedicated to providing an open scholarly environment that offers community participants the freedom to thoroughly scrutinise ideas, ask questions, make suggestions, or request clarification, but also provides a harassment-free space for all contributors to the project, regardless of gender, gender identity and expression, sexual orientation, disability, physical appearance, body size, race, age or religion, or technical experience. We do not tolerate harassment or ad hominem attacks of community participants in any form. Participants violating these rules may be expelled from the community at the discretion of the editorial board. If anyone witnesses or feels they have been the victim of the above described activity, please contact our ombudsperson (Dr Ian Milligan - i2milligan@uwaterloo.ca). Thank you for helping us to create a safe space.

#### First Steps: Connections and Set Up

Upon joining the team, you'll have an initial meeting with your Managing Editor. Please provide/set up a Google-enabled email address so that they can arrange to add you to our team Google Group, and a GitHub username so that they can invite you to become a contributor to our Submissions Repository.

Your Managing Editor will connect you with a fellow editor, who will act as your Mentor. That person will shadow and support your first editorial tasks – you can consider them your first point of contact for advice or questions. Your Mentor will introduce you to the primary space where your work will take place, our [Submissions Repository](https://github.com/programminghistorian/ph-submissions). They will also show you the [Project Board](https://github.com/programminghistorian/jekyll/projects/3) we use to track lessons as they move through the editorial process. It is a very simple tool, but moving the 'card' representing the lesson you’re editing across to the next column at each phase of the workflow, will give your Managing Editor an insight into how things are progressing, and allow others from our Project Team to see which lessons are in the pipelines.

At this stage, we'd recommend taking some time to read the [author](https://programminghistorian.org/en/author-guidelines), [reviewer](https://programminghistorian.org/en/reviewer-guidelines) and [translator](https://programminghistorian.org/en/translator-guidelines) guidelines pages of our website in your preferred language, to familiarise yourself with the guidance we provide for other contributors. We also ask that you read the [Privileges and Responsibilities of Membership](https://github.com/programminghistorian/jekyll/wiki/Privileges-and-Responsibilities-of-Membership) page of our Wiki, to familiarise yourself with our expectations of each other.

After meeting your Mentor and completing these reading tasks, re-connect with your Managing Editor who will assign you your first lesson to edit, according to your research interests and experience. They will also introduce you to the author(s) you'll be working with. Managing Editors handle and appraise lesson proposals, which are received either by email or via our [Lesson Proposal Form](https://programminghistorian.org/assets/forms/Lesson.Query.Form.txt). Among other details, proposals include a short abstract and set out 2-3 core learning outcomes, so you will have a general idea of the lesson's objectives and its research context at this early stage.

***

### 1 Submission
#### 1.1. New Issue

Navigate to the [Issues tab of our Submissions Repository](https://github.com/programminghistorian/ph-submissions/issues) and click "New Issue". You will notice that some template text is automatically generated.

You can delete the section headed Proposal Template, but notice the final section, Permission to Publish. Later, at the Recommendation phase, you will ask the author to post a comment which states their permission for us to publish their lesson.

The section of the template you'll need here, is headed Submission Template. There are two pieces of key information to add now: the author's GitHub @username, and the lesson's title. Choose a lesson title that is short but descriptive.

Now, you want to establish that you will be coordinating this Issue, so click on the words "assign yourself". You can co-assign your Mentor by clicking on the word "Assignees" and searching for their GitHub @username. Your Mentor will shadow the workflow from start to finish, and will be happy to contribute if they observe that you need support.

Next, click on the word "Labels" to apply labels to the Issue. Choose one label appropriate to the language the lesson is written in, “English”,  “French”, “Portuguese” or “Spanish”. Choose a second label to indicate the current phase of the editorial workflow, "Submission".

When you're ready, click "Submit New Issue". As the editorial workflow progresses, this Issue or 'ticket' will provide a forum for peer discussion and contain a link to a live preview of the lesson as the draft progresses.

Next, navigate to the [Project Board](https://github.com/programminghistorian/jekyll/projects/3) and identify the 'card' representing this lesson in the "Proposals" column. Drag and drop the card into the next column on the right, headed "Submissions". Add your name to the card, and paste in a link to the Issue you've just created. The URL will have the following structure: https://github.com/programminghistorian/ph-submissions/issues/xxxx

[add guidance on adding new lessons to the Concordance document, see Issue #2141]


#### 1.2. New Materials

You will receive the new lesson directly from the author, by email or file transfer. It is your responsibility to upload the various materials (text, images, data files) to the appropriate file directory locations within our Submissions Repository.

Start with the lesson’s text. It will be a Markdown file, with the extension .md. First, re-name the Markdown file carefully — it needs to correspond directly with the lesson title you’ve chosen. Don’t include spaces in the filename; use hyphens instead, e.g., lesson-file-name-here.md.

Next, navigate to the [Code tab of our Submissions Repository](https://github.com/programminghistorian/ph-submissions), then open the directory /en (English), /es (Spanish), /fr (French), or /pt (Portuguese) according to the lesson’s language. Inside, you will find two sub-directories: “drafts” and “published”. Nested within “drafts”, you’ll find two further folders: “originals” and “translations”. You are going to upload the Markdown file into either “originals” or  “translations”, as appropriate. To upload the file, click "Add File" then select "Upload Files”.

If you have also received images and/or data files as part of the lesson materials, navigate back to the Code tab of our Submissions Repository. Authors should have delivered their image and data files in two separate folders. Make sure that all the lesson’s images are in one folder, and all the lesson’s data files are in another. Then, rename both folders, so that they each share exactly the same name as the lesson file, e.g., lesson-file-name-here. Take a few minutes to check that the files contained within the two folders are named clearly. We ask authors to give their image files consistent, meaningful names that help our editors and technicians understand which images are intended to go where. Remind the author that this naming system can be either semantic or sequential, but must be practical. Remember that the order of images in the lesson may change during Peer Review and, if so, the image file names will need to be updated.

To upload images, navigate to [Images](https://github.com/programminghistorian/ph-submissions/tree/gh-pages/images). To upload data files, navigate to [Assets](https://github.com/programminghistorian/ph-submissions/tree/gh-pages/assets). Neither of these directories have sub-directories – images and assets for all lessons, in all languages, live here. Click "Add File" then select "Upload Files”.


***
#### Support Step
**1.2 New Materials**
Connect with our Technical Editor when you reach this step

It is necessary to add a few key elements of [YAML metadata](https://en.wikipedia.org/wiki/YAML) as a header for the Markdown file, so that the lesson will render correctly as a live preview. _Our Technical Editor will undertake this step. When everything is ready, they’ll add a link to a live preview of the lesson to your initial comment, so that you, the author, and (later) the peer reviewers will be able to view the draft as it progresses_.
***

<div class="alert alert-info" role="alert">
<b>Support Step </b>

Notes for Technical Editor
<b>1.2 New Materials</b>

It is necessary to add a few key elements of YAML metadata as a header for the Markdown file, so that the lesson will render correctly as a live preview. Include as much information as you have available at this stage, completing the fields marked in bold below:

```
title: "Your Title Here"
collection: lessons
layout: lesson
slug: e.g.,  lesson-file-name-here (must match the lesson file name EXACTLY)
date: YYYY-MM-DD
translation_date: YYYY-MM-DD (translations only)
authors:
- Forename Surname
- Forename Surname etc
reviewers:
- Forename Surname
- Forename Surname etc
editor:
- Forename Surname
translator:
- Forename Surname (translations only)
translation-editor:
- Forename Surname (translations only)
translation-reviewer:
- Forename Surname (translations only)
original: slug to original published lesson (translations only, otherwise DELETE)
mathjax: true (lessons including formulas only, otherwise DELETE)
review-ticket: e.g., https://github.com/programminghistorian/ph-submissions/issues/xxxx
difficulty: (see guidance Support Step 4 Recommendation: Notes for Technical Editor)
activity: ONE OF: acquiring, transforming, analyzing, presenting, sustaining (DELETE others)
topics:
 - topic one (see guidance Support Step 4 Recommendation: Notes for Technical Editor)
 - topic two
abstract: |
  (see guidance Support Step 4 Recommendation: Notes for Technical Editor)
avatar_alt: Description of lesson image
doi: Add DOI (see https://github.com/programminghistorian/jekyll/wiki/How-to-Request-a-new-DOI)
```

Only when the correct YAML metadata has been added to the lesson Markdown file, and all images and assets are in the correct directories, will the lesson be available to preview at: http://programminghistorian.github.io/ph-submissions/en/drafts/[orginals or translations]/lesson-file-name-here. Notice that the preview's URL features `http` without `s` and without the `.md` suffix. We always check previews online, rather than via GitHub's built-in preview, because web browsers provide a more accurate rendering of our site. Navigate to the preview to check everything looks correct. If any Markdown is visible, it means that there is a mistake in the syntax. Remember to empty your browser cache when checking updated Markdown previews.

Double check that images/figures are ordered in the correct sequence, and that captions display as they should. If an author has included any special characters in their captions, make sure there is a backslash escape character in front of each one, so that Markdown parses this as ordinary text. For example, quotation marks within captions will need to be written:

```
caption=“a caption containing \”a quotation\” from someone”
```

Take a few minutes, to check that all internal links — directing to pages on _Programming Historian_’s website — are formatted as ‘relative links’. Rather than beginning https://programminghistorian.org/, these links need to begin from the / that specifies their path location, e.g., /en/lessons/another-published-lesson. Later, during the Copyedit phase, our Publishing Assistant will review and archive all external links included in the lesson.

When you’re satisfied the lesson is rendering correctly, you’re ready to add a link to a live preview of the lesson in draft to the editor’s initial comment in the Issue.
</div>

***

### 2 Initial Edit
#### 2.1 First-round Feedback

Your role during this phase is helping the author(s) to shape their lesson so that it is ready for productive peer review – you are not expected to be an expert in the lesson’s content. Read the lesson through, considering it as a whole. Refer back to the lesson's objectives, asking yourself whether and how effectively it meets those aims. Our users; especially those with cognitive disabilities or who use screen-readers, tell us that they want to know what the lesson can teach them in the opening paragraph. Are the objectives explicit? Think about the lesson’s structure: does it progress logically? Do section headings provide clear signposts?

Consider the suitability of the piece as a 'lesson': a means of learning, a tool of teaching. Think about the lesson's intended audience, and how readers might perceive its difficulty level. Notice the lesson's tone: how does the author speak to their reader? Are specialist terms defined? Have pre-requisites of skills and knowledge been explained? Could identifying further resources or existing _Programming Historian_ lessons enable less-experienced readers to gain that knowledge? We want our lessons to empower and inspire people to learn.

Consider the lesson's future usability and sustainability.  Are software versions and technical dependencies clearly established in the introduction? Which computing environments were its methods tested in? Have potential errors and challenges been pre-empted? Are troubleshooting steps included? We ask authors to limit their use of screenshots, which can inadvertently limit the lesson and its instructions to a specific version of a Graphical User Interface. Encourage general methodological overviews instead.

Consider accessibility. Do formatting decisions, graphs and visuals exclude readers with sight impairments? If screenshots are used, they must be concisely captioned and well-described. Phrases that assume vision, such as 'as you can see' or 'it should look like this’, must be avoided. All code must be cut-and-pasteable, rather than shown in screenshots. Choices of data, examples, case studies, and software must involve consideration of access implications. Please refer to the further notes about alt text, contrast and colour choices on the Accessibility page of our Wiki. As an organisation, we are committed to open source values so, where possible, we ask authors to utilise open formats, programming languages and software. Do case studies make use of freely available data sources and examples?

Consider our global audience. As you read, be conscious of multi-lingual inclusivity, and cross-cultural participation. Do the tools and methods taught in the lesson have documentation available in other languages? Are resources and images culturally specific, could they confuse or offend some of our readers?

With these thoughts in mind, prepare your first round of feedback. Try to be clear and specific. Are substantive revisions needed before peer review can proceed? Be constructive. If possible, anchor your comments to particular sections or paragraph numbers (paragraph numbers can be found at the right edge of the text in the lesson's live preview). You might consider writing a summary, followed by a list of 'checkboxes' for each revision. Post your feedback as a comment in the Issue, then agree a timeframe with the author to make the suggested revisions — a month is usually reasonable, depending on the amount of work that is needed and their other commitments. Remember: GitHub is a public platform — if your feedback is negative, then private communication by email will be kinder. We’re committed to supporting all authors whose proposals are accepted, to develop lessons that are strong enough for publication.


#### 2.2. First-round Revisions

Within our Submissions Repository, we don't use the Git Pull Request system. Rather, authors are asked to make direct edits to the files. To enable this, you will need to help the author orientate themselves within the file directory, and show them how to initiate and ‘commit’ their edits. At any time, either of you can review a detailed Commit history, to see previous versions of the draft — just navigate to the file and click "History".

Await the author’s first round of revisions. The depth of editorial work involved at this phase will vary from lesson to lesson, but be prepared to offer generous support and remain patient. Remember that editing is a collaborative process, and will involve dialogue with the author.  Ask them to post a comment in the Issue when their draft is ready for your review.

The right time to identify and invite two external peer reviewers, depends whether the first-round revisions are substantial or minor. If you think the required changes are substantial, you may want to wait until you feel satisfied with the revisions. But if the required changes are minor, you may feel able to begin considering who to approach immediately, with advance notice of when you think the lesson will be ready for review.

#### 2.3. Identifying and Contacting Peer Reviewers

As part of our commitment to diversity, we encourage you to make a sufficient effort to invite reviewers who are distinct from you either by gender, nationality, race, age, or academic background. These two short videos may be useful:

[Finding Peer Reviewers for Technical Tutorials](https://www.youtube.com/watch?v=jp0yCePvX-k) (5:06)
[Approaching Peer Reviewers for Technical Tutorials](https://www.youtube.com/watch?v=lNxuXd12jsA) (9:06)

To coordinate our requests for reviewers, we use a Reviewer Tracking Google Sheet (ask your Mentor for the access link). Before you send a request, check the Tracking Sheet to ensure that the reviewer has not been contacted recently by another editor – we limit requests to once per year. Fill in the date you make initial contact, the reviewer’s name, your name, the lesson’s title, and (when you receive it) their response.

When you have two peer reviewers agreed,  share our [reviewer guidelines](https://programminghistorian.org/en/reviewer-guidelines) with them. This will support their understanding of their role, and make our expectations clear.

Meanwhile, remove the "Submission" label from the Issue and replace it with the label "Under Review" to indicate that the lesson has moved into a new phase of the editorial workflow. Then, navigate to the [Project Board](https://github.com/programminghistorian/jekyll/projects/3).  Drag and drop the card representing your lesson in “Submissions" to the next column on the right, headed "Under Review”.

***

### 3 Open Peer Review

_Programming Historian_ is proud to use an open peer review model. For us, this is an integral part of publishing collaborative, productive, and sustainable lessons.  In the spirit of openness, the peer review discussion happens within the Issue’s conversation thread*.

Your first task is to ask both reviewers to provide/set up their Github @username so they can contribute to the discussion. Then, introduce the reviewers to the author(s) by tagging them in a comment. Now, open up the conversation. You may remember that the text of the Submission Template included an outline of the review process, but it is worth re-iterating some key points here.

Explain that you’ve already provided initial feedback on the lesson, and worked with the author to complete a first revision. Share the URL which directs to the lesson’s live preview, so that the peer reviewers can read it online. Re-share our [reviewer guidelines](https://github.com/programminghistorian/jekyll/projects/3). Mention that members of our wider community are also invited to offer feedback, which they may contribute to the thread. It’s also important to remind participants of our Code of Ethics: feedback must be constructive, and all communication must be respectful, as defined in our Anti-Harassment Policy and guided by our [commitment to Safe Spaces](https://programminghistorian.org/posts/PH-commitment-to-diversity).

Agree a timeframe with the reviewers to return their comments — a month is usually reasonable. Ask them to post their feedback as a comment in the Issue’s conversation thread when it’s ready. Suggest that a general feedback summary, followed by specific comments anchored to particular sections or paragraph numbers can be an effective approach. Remind the reviewers that paragraph numbers can be found at the right edge of the text in the lesson's live preview.

The immediacy of the conversation thread means that author(s) may see the reviewers' feedback before you do. When you see that the first review has been posted, add a comment to acknowledge it and thank them. At this stage, it is useful to remind the author(s) not to make any revisions until both reviews have been posted — the lesson mustn’t change underneath the second reviewer. After the second review has been posted, prepare a further comment which summarises, reconciles and clarifies the two reviews. The author may wish to ask the reviewers questions, and there may be disagreements. Some ideas may be absorbed, others may be rejected — that’s okay. Work with the author to make these decisions. Your role is to mediate and support this dialogue, helping the author to define a clear path forward.

When the revisions are agreed, negotiate a time frame with the author(s) to finalise their draft — a month or two is usually sufficient. Ask them to post a comment in the Issue when their final draft is ready for your review. Re-read the lesson. Be prepared to collaborate with the author through a last round of revisions, supporting them to integrate the agreed feedback. Your shared objective is to publish a useful and sustainable technical resource.

*Unless the author(s) specifically request(s) a closed review. While we believe that open peer review helps maintain civility in the academic community and supports the productive sharing of ideas, authors have the right to request a closed peer review, and we have a requirement to respect that right. There are many reasons why the author(s) may be hesitant to engage in an open review, and we encourage them to pursue the option with which they are most comfortable.

***

### 4 Recommendation

Now the lesson is complete, you are ready to collate some final aspects of metadata, choose an accompanying image, and recommend its publication.

Consider the lesson’s `difficulty` level. We tag each lesson either Beginner , Intermediate or Advanced to help our readers evaluate which lessons will suit their skill level. [add guidance on how to define ‘difficulty’, see Issue #2325]

Think about which of our `topic` groups the lesson would be best defined by. At the moment, we categorise lessons on our website using the following topic headings: APIs, Python, Data Management, Data Manipulation, Distant Reading, Set Up, Linked Open Data, Mapping, Network Analysis, Web Scraping and Digital Publishing. You’ll find [descriptions of each topic](https://github.com/programminghistorian/jekyll/blob/gh-pages/_data/topics.yml) in English, French, Portuguese, and Spanish within our Jekyll Repository. You can choose multiple topics if you need to. If none of the existing topics sound right, you can suggest a new one. A meaningful topic tag will help our readers to find lessons that relate to their learning goals.

There are a few final pieces of key information you’ll need from the author. Ask for an `abstract` of their lesson. This can be very simple, 1-3 sentences. It will form the summary available beneath the lesson title in our [Lesson Index](https://programminghistorian.org/en/lessons/) and will also be included within the lesson’s header.  If it’s useful, you could share [an example](https://programminghistorian.org/en/lessons/crowdsourced-data-normalization-with-pandas).  If this is the first lesson the author has written for _Programming Historian_, you’ll also need to ask them to provide a short bio. This should be brief, 1 sentence, e.g., [Author’s Name] is an assistant professor in the Department of [Subject] at the University of [City].  If they have an [ORCiD](https://orcid.org/), ask them to send this too. You may remember that the Proposal Template included a section headed Permission to Publish. It is at this stage, that you will need to ask the author to post a comment in the Issue giving their permission for us to publish their lesson. Remind them that they can adapt their statement from the template if they wish.

Next, source an image to represent the lesson. We use copyright-free book images, rather than photographs. You’ll need to choose a non-offensive image that is at least 200 pixels width and height. The image collections of the [British Library](https://www.flickr.com/photos/britishlibrary), [Internet Archive Book Images](https://www.flickr.com/photos/internetarchivebookimages), [Library of Congress Maps](https://www.loc.gov/maps/collections) or the [Virtual Manuscript Library of Switzerland](https://www.flickr.com/photos/e-codices) are useful places to search. When you’ve found an image, save it as a .png file. You’ll need two versions of this file, the original and a cropped, greyscale version. First, rename the original image so that it shares its name with the lesson file, with the addition of the word “original”, e.g., lesson-file-name-here-original.png. Next, create a new copy of the image – you’re going to make some small adjustments to this version. Crop it to a square, taking care not to remove any key features. Then, re-size the cropped image to 200x200 pixels. Convert to greyscale, and make any other adjustments you feel are necessary (to the contrast or tonal values). Re-name the edited image so that it shares exactly the same name as the lesson file, and save it as a .png, e.g., lesson-file-name-here.png.  Navigate to the Code tab of our Submissions Repository. You are going to upload the edited image to a directory named “gallery”, and the original image to a sub-directory “originals” which you will find nested within “gallery”.  To upload, click "Add File" then select "Upload Files”.

Collate the lesson’s `difficulty` level, `activity` category, `topic` and `abstract`. Check you have the bio, ORCiD (if available) and the author’s statement of their Permission to Publish.  Note the directory locations of the files related to the lesson: the lesson Markdown file, any associated images or data asset files, as well as the original and gallery image you’ve prepared. Post all the information as a comment in the Issue. This will support our Technical Editor and Managing Editor through their next steps.

***
#### Support Step    
**4 Recommendation**
Connect with our Technical Editor when you reach this step

Before the lesson can be published, it is necessary to complete all remaining YAML metadata fields. _Our Technical Editor will undertake this step. When everything is ready, they’ll post a comment to alert the Managing Editor that the lesson is ready for Copyedit._
***

<div class="alert alert-info" role="alert">
<b>Support Step</b>

<b>4 Recommendation</b> Notes for Technical Editor

Return to the YAML metadata at the header of the lesson Markdown file. You will now have the information needed to complete the fields marked bold and highlighted:

```
title: "Your Title Here"
collection: lessons
layout: lesson
slug: e.g.,  lesson-file-name-here (must match the lesson file name EXACTLY)
date: YYYY-MM-DD
translation_date: YYYY-MM-DD (translations only)
authors:
- Forename Surname
- Forename Surname etc
reviewers:
- Forename Surname
- Forename Surname etc
editor:
- Forename Surname
translator:
- Forename Surname (translations only)
translation-editor:
- Forename Surname (translations only)
translation-reviewer:
- Forename Surname (translations only)
original: slug to original published lesson (translations only, otherwise DELETE)
mathjax: true (lessons including formulas only, otherwise DELETE)
review-ticket: e.g., https://github.com/programminghistorian/ph-submissions/issues/xxxx
difficulty: (see guidance on next card)
activity: ONE OF: acquiring, transforming, analyzing, presenting, sustaining (DELETE others)
topics:
 - topic one (see guidance on next card)
 - topic two
abstract: |
  (see guidance on next card)
avatar_alt: Description of lesson image
doi: Add DOI (see https://github.com/programminghistorian/jekyll/wiki/How-to-Request-a-new-DOI)
```

Enter the lesson’s `difficulty` level, using the numerical codes: 1 (Beginner), 2 (Intermediate), or 3 (Advanced). For example, if the editor has assigned a difficulty level of ‘intermediate’ then this line would read, difficulty: 2

`activity` [AS FAR AS I CAN SEE, THERE IS NO GUIDANCE ABOUT THIS – ARE DESCRIPTIONS AVAILABLE AS WITH TOPICS?]

Define the lesson’s `topic(s)`. For example, if a lesson teaches how to use programming to change, move, clean, or count data, the editor will have proposed the topic Data Manipulation. In this case, you would enter,
```
topics:
 - data-manipulation
 ```
 Note that topics cannot include spaces in the YAML, so use hyphens instead.

 If the editor has suggested a new topic, you will need to this to the list in Jekyll /_data/topics.yml following the existing format:


    - type: python
      displayname:
        en: “Python"
        es: "Python"
        fr: “Python"
        pt: "Python"
      description:
        en: "Lessons teaching or using the Python coding language."
        es: "Lecciones con las que aprenderás a utilizar el lenguaje de programación Python."
        fr: "Leçons enseignant ou utilisant le langage de programmation Python."
        pt: "Lições que ensinam a utilizar ou que utilizam a linguagem de programação Python."```


Next, you will need to make a small edit to the JavaScript which enables readers to filter our lessons by topic. Navigate to /js/lessonfilter.js in Jekyll, Search the file for the ten-line chunk of code beginning with `$('#filter-api')`, copy and paste that chunk of code, and replace the two appearances of `api` with your new topic. [I TRIED SEARCHING FOR THIS CODE, BUT IT IS NOT FOUND]

Paste in the author’s short `abstract`. [IS THE PIPE SEPARATOR NEEDED?]

`avatar alt` [AS FAR AS I CAN SEE, THERE IS NO GUIDANCE ABOUT THIS]

Add the following snippet of code before the lesson’s first subheading, so that a table of contents is generated: {% include toc.html %}

Finally, post a comment in the Issue, mentioning the @editor and @managingeditor, to let them know that the lesson is ready for the next step: Copyedit.
</div>

***

### 5 Copyedit

Remove the "Under Review" label from the Issue and replace it with the  "In Copyedit" label, to indicate that the lesson has moved into the next phase of the editorial workflow. Next, navigate to the Project Board to drag and drop the card representing your lesson from the "Under Review" column, to the next column on the right "In Copyedit”.

Your Managing Editor will assign a copyeditor to the lesson, and introduce them to you and the author via a comment in the Issue. The copyeditor may be an internal member of the team, or an externally commissioned freelancer. The copyeditor will join the conversation thread to support the next phase of the editorial process. Facilitate their work by sharing links to the lesson’s live preview and the lesson .md file in the Submissions Repository.  Be prepared to answer questions, and contribute to points of discussion as the copyedit process develops.

#### Support Step
**5.1 Copyedit**
Notes for Copyeditor

Before you begin copyediting, we'd recommend taking some time to read the [author](https://programminghistorian.org/en/author-guidelines) guidelines on our website in your preferred language, to familiarise yourself with the way we encourage authors to write. [Step 2 of that guidance, which covers Writing and Formatting a New Lesson](https://programminghistorian.org/en/author-guidelines#step-2-writing-and-formatting-a-new-lesson) will be a key source of reference for you as you work.

When you’re ready to start reading and reviewing the lesson, there are several options available to you. One way to read the lesson is in your web browser, via its live preview. You’ll find a link to a live preview of the lesson in the editor’s initial comment. Reading the lesson in the web browser environment, offers you an opportunity to review the text formatted alongside any figure illustrations, graphs and code that are included. You’ll notice that each paragraph in the preview is numbered along its right edge, which will help you to anchor any suggested edits or comments to specific points in the text. Alternatively, you may prefer to copy the Markdown file from our Submissions Repository, and read it locally in your favourite plain-text application. If you are copyediting an English lesson, the .md file will either be located in “/en/drafts/originals” or “en/drafts/translations”. Ask the editor to share a link, if you have any difficulties finding the file within our directory.

Your objective when copyediting is to support the production of a well-written, accessible lesson. Language must be used clearly and correctly. You want to ensure that the text is free from spelling mistakes and grammatical errors. Read the lesson from the point of view of someone learning from it: encourage short sentences, lucid expression and straight-forward instructions. Ask yourself if there are places where including a link to an external resource, or a subject-specific glossary could benefit a reader's comprehension of the lesson.

When it comes to delivering your suggested edits, you also have a choice of how to work.  You could prepare a list of changes for the author to consider and implement. If you choose to work in this way, please try to be clear and specific. If possible, anchor your suggested edits, comments and questions to individual paragraph or line numbers. In the lesson’s live preview, paragraph numbers can be found at the right edge of the text, while in plain-text editors, line/paragraph numbers can usually be found at the left edge of the text. Consider writing a 'checkbox' list of suggested revisions. This will help the author to work through your edits in sequence, and document their decisions about whether to apply or reject each suggestion. Alternatively, you could opt to apply any changes yourself for the author to review — GitHub’s detailed Commit history will allow them to examine any additions or deletions you’ve made to the file. If you opt to apply the changes yourself, you can work directly on the lesson .md file. In our Submissions Repository, we don't use the Git Pull Request system, so you do not need to create a new branch or generate a Pull Request to merge your edits.

Either way, your feedback should be accompanied by a comment in the Issue to confirm that your copyedits are ready for review. Even if you’ve applied the changes directly to the .md file, you may still like to consider making a sequential list of line/paragraph edits, to simplify the author’s task of reviewing your suggestions. Be prepared to liaise with the author and the editor as they discuss and agree revisions.

_Next, our Publishing Assistant will review the Markdown formatting, and archive all external links included in the lesson._

***
#### Support Step
**5.2 Typesetting** and **5.3 Generating sustainable hyperlinks**
Connect with our Publishing Assistant when you reach this step

_Our Publishing Assistant will undertake this step. When everything is ready, they’ll post a comment in the Issue alerting the Managing Editor that the lesson is ready for their final review._
***

#### Support Step
**5.2 Typesetting**
Notes for Publishing Assistant

All lessons submitted to __Programming Historian__ are formatted in Markdown. In an earlier phase of this workflow (1.2 New Materials), our Technical Editor will have performed a general check of the lesson’s text and captions, to ensure that no major Markdown errors have been made. Your task here is to undertake a second review, paying particularly close attention to the lesson’s layout and structure. This phase of the workflow, ensures that each new lesson is structurally and visually consistent with those we’ve published previously.

Whether you are reading the lesson via its live preview, in a plain-text editor, or on GitHub, be alert to the presentation of headings, subheadings, figure captions and lists. Have these been formatted consistently throughout the lesson? Look out for evidence of syntax errors. Take note of any problem points where Markdown is visible in the preview and correct any syntax errors you find. Finally, check the formatting of citations, endnotes and bibliographic references. _Programming Historian_ uses the system set out by [The Chicago Manual of Style, 17th Edition](https://www.chicagomanualofstyle.org/tools_citationguide/citation-guide-1.html).
[AS FAR AS I CAN SEE, THERE IS NO SPECIFIC GUIDANCE ABOUT WHICH HEADER LEVELS (##, ###) WE USE AND WHERE]

**5.3 Generating sustainable hyperlinks**
Notes for Publishing Assistant

_Programming Historian_ is committed to publishing sustainable lessons, and generating archival hyperlinks contributes to that. The first part of your task is to collate a list of all external links included in the lesson. Review each one to ensure that the given link is correct, and the webpage is still available. If you identify any that are broken or present problems, liaise with the author and editor to agree alternatives or omissions.

Next, log-in to our organisational [Perma.cc](https://www.chicagomanualofstyle.org/tools_citationguide/citation-guide-1.html) account. Create a new folder and name it carefully. The folder name should indicate the language the lesson is written in, and mirror the lesson file name, e.g., EN-lesson-file-name-here. You can either paste in a URL and generate Perma links one-by-one, or choose to create multiple links — this option will open a new window. Select the folder to affiliate your Perma links with, then paste in your list of URLs (one URL per line). When the archival links are ready, you’ll be able to review a complete list comprising the original page titles and the original URLs alongside the new Perma links. The new URLs will have the following structure: https://perma.cc/XXXX-XXXX. Return to the lesson .md file, and carefully substitute each original link within the lesson with their archival alternative.

Post a comment in the Issue to let the Managing Editor know when the process is complete. Navigate to the Project Board to drag and drop the card representing your lesson from the "In Copyedit" column, to the next column on the right “Ready to Publish”.

***

### 6 Publication

#### Support Step
**6.1 Managing Editor’s Review**
Notes for Managing Editor

Your first responsibility at Step 6 is to read the lesson through, ensuring that it meets our high standards of usability, sustainability, accessibility and inclusivity. If you do not feel satisfied, you must refer the lesson back to the editor and author for further revision.

Carefully review the live lesson preview, double checking that all formulae, code, section headers, images/figures and captions display correctly. Again, if changes or corrections are needed, please refer the lesson back to the editor or technical editor, as appropriate.

Return to the Issue, where you will find the editor’s comment including the author’s short bio, ORCiD (if available) and their Permission to Publish statement. If this is the first lesson the author has written for _Programming Historian_, you’ll need to add their information to our author directory. Navigate to the [Code tab of our Jekyll repository](https://github.com/programminghistorian/jekyll), and open the directory “_data”. Inside, you will find a sequence of .yml files, one of which is called “ph_authors.yml”. Open the file, click the edit icon, then scroll to the foot of the page. Add the bio, following this syntax:

```
- name: Forename Surname
  team: false
  orcid: 0000-0000-1111-1111
  bio:
      en: |
          Forename Surname is an assistant professor in the Department of Subject
          at the University of City.
```
There are a few final aspects of YAML metadata to add:

```
date: YYYY-MM-DD
translation_date: YYYY-MM-DD (translations only)
doi: XX.XXXX/zzzzXXXX
```


Colleagues at Sussex University support us to assign each new lesson with a unique Digital Object Identifier (DOI). Follow the [step-by-step instructions on our Wiki](https://github.com/programminghistorian/jekyll/wiki/How-to-Request-a-new-DOI) to request the DOI and record it within the YAML. At this stage, you will also need to complete the `date` and `translation_date` field(s), as appropriate, to reflect the date of publication. If the lesson is a translation, add the publication date of the original language version in the `date` field.

Next, find the editor’s comment detailing the directory locations of all the files related to the lesson: the lesson Markdown file, any associated images or data asset files, as well as the original and edited gallery image. Your next key task is to move these files from the Submissions Repository to the corresponding locations in Jekyll. We ask that you generate a Pull Request to do this, either via the GitHub interface or via the command line. To publish the lesson: the .md file will need to be moved to gh-pages/en/lessons, the folders of images and assets will need to be moved to gh-pages/images, and gh-pages/assets. Additionally, the edited lesson image will need to be moved to gh-pages/gallery, and the original lesson image will need to be moved to the sub-directory gh-pages/gallery/originals. [COULD WE TALK THIS THROUGH TO CLARIFY THE STEP-BY-STEP?]

Now, you need to archive the lesson within our Submissions Repository. If you are working with an English lesson, this means moving the .md file from the directory “/en/drafts/originals” or “en/drafts/translations” to “/en/published/originals” or “en/published/translations”, as appropriate.

Navigate to the Project Board to drag and drop the card representing your lesson from the "Ready to Publish" column, to the next column on the right “Published”.

Finally, post a comment to the Issue, mentioning the @author(s) and @editor, to let them know that the lesson has been published.


#### 6.2 Thanks and Promotion

Congratulations! The lesson is now published!

This is the time to say “thank you” to your collaborators. You could do this via a comment in the Issue, or by email. It is particularly important to thank the author(s) and peer reviewers for their contributions.

The next step is to initiate and activate promotion. Investing your energy into promoting a lesson, encourages its use by helping learners and teachers to find it.

We use a Twitter Bot as a tool to regularly remind our followers about old (and new) lessons. To add this lesson to the pipeline, you need to add it as a new row on our [Twitter Bot Google Sheet](https://docs.google.com/spreadsheets/d/1o-C-3WwfcEYWipIFb112tkuM-XOI8pVVpA9_sag9Ph8/edit#gid=1625380994). Everyone in our Google Group should have permission to make edits, but ask your Mentor if you have any difficulty. Scroll to the foot of the page, and enter the following:

 - “message_one” (column A) a short Tweet to be posted early in the week
 - “message_two”  (column B) a short follow-up Tweet to be posted later in the week
 - “link” (column C) a live link to the published lesson

Leave column D blank and untouched. This field is used by the Twitter Bot to log its progress. Our Bot promotes one lesson a week at random, which means it may be months until your lesson is promoted, so this step mustn’t replace your own promotion of the lesson.

Encourage the author to participate in promotion. Remind them to:

Tweet at least 3 times about their lesson, including a link.
Retweet our Tweets about their lesson (‘liking’ does not help spread the word)
Promote their lesson in presentations or publications about their research
Link to it in blog posts when relevant
Add it to lists of resources in relevant repositories (e.g., Wikipedia, community groups)


Finally,
**thank you** for all your hard work. We are enormously grateful for your time and commitment.
