W# elcome to the portfolio-samples wiki!

convert google doc to markdown.
https://domchristie.github.io/to-markdown/

Edit markdown convenieniently in WHYSIWG

Welcome to StackEdit!
===================


Hey! I'm your first Markdown document in **StackEdit**[^stackedit]. Don't delete me, I'm very helpful! I can be recovered anyway in the **Utils** tab of the <i class="icon-cog"></i> **Settings** dialog.

----------


Documents
-------------

StackEdit stores your documents in your browser, which means all your documents are automatically saved locally and are accessible **offline!**

> **Note:**

> - StackEdit is accessible offline after the application has been loaded for the first time.
> - Your local documents are not shared between different browsers or computers.
> - Clearing your browser's data may **delete all your local documents!** Make sure your documents are synchronized with **Google Drive** or **Dropbox** (check out the [<i class="icon-refresh"></i> Synchronization](#synchronization) section).

#### <i class="icon-file"></i> Create a document

The document panel is accessible using the <i class="icon-folder-open"></i> button in the navigation bar. You can create a new document by clicking <i class="icon-file"></i> **New document** in the document panel.

#### <i class="icon-folder-open"></i> Switch to another document

All your local documents are listed in the document panel. You can switch from one to another by clicking a document in the list or you can toggle documents using <kbd>Ctrl+[</kbd> and <kbd>Ctrl+]</kbd>.

#### <i class="icon-pencil"></i> Rename a document

You can rename the current document by clicking the document title in the navigation bar.

#### <i class="icon-trash"></i> Delete a document

You can delete the current document by clicking <i class="icon-trash"></i> **Delete document** in the document panel.

#### <i class="icon-hdd"></i> Export a document

You can save the current document to a file by clicking <i class="icon-hdd"></i> **Export to disk** from the <i class="icon-provider-stackedit"></i> menu panel.

> **Tip:** Check out the [<i class="icon-upload"></i> Publish a document](#publish-a-document) section for a description of the different output formats.


----------


Synchronization
-------------------

StackEdit can be combined with <i class="icon-provider-gdrive"></i> **Google Drive** and <i class="icon-provider-dropbox"></i> **Dropbox** to have your documents saved in the *Cloud*. The synchronization mechanism takes care of uploading your modifications or downloading the latest version of your documents.

> **Note:**

> - Full access to **Google Drive** or **Dropbox** is required to be able to import any document in StackEdit. Permission restrictions can be configured in the settings.
> - Imported documents are downloaded in your browser and are not transmitted to a server.
> - If you experience problems saving your documents on Google Drive, check and optionally disable browser extensions, such as Disconnect.

#### <i class="icon-refresh"></i> Open a document

You can open a document from <i class="icon-provider-gdrive"></i> **Google Drive** or the <i class="icon-provider-dropbox"></i> **Dropbox** by opening the <i class="icon-refresh"></i> **Synchronize** sub-menu and by clicking **Open from...**. Once opened, any modification in your document will be automatically synchronized with the file in your **Google Drive** / **Dropbox** account.

#### <i class="icon-refresh"></i> Save a document

You can save any document by opening the <i class="icon-refresh"></i> **Synchronize** sub-menu and by clicking **Save on...**. Even if your document is already synchronized with **Google Drive** or **Dropbox**, you can export it to a another location. StackEdit can synchronize one document with multiple locations and accounts.

#### <i class="icon-refresh"></i> Synchronize a document

Once your document is linked to a <i class="icon-provider-gdrive"></i> **Google Drive** or a <i class="icon-provider-dropbox"></i> **Dropbox** file, StackEdit will periodically (every 3 minutes) synchronize it by downloading/uploading any modification. A merge will be performed if necessary and conflicts will be detected.

If you just have modified your document and you want to force the synchronization, click the <i class="icon-refresh"></i> button in the navigation bar.

> **Note:** The <i class="icon-refresh"></i> button is disabled when you have no document to synchronize.

#### <i class="icon-refresh"></i> Manage document synchronization

Since one document can be synchronized with multiple locations, you can list and manage synchronized locations by clicking <i class="icon-refresh"></i> **Manage synchronization** in the <i class="icon-refresh"></i> **Synchronize** sub-menu. This will let you remove synchronization locations that are associated to your document.

> **Note:** If you delete the file from **Google Drive** or from **Dropbox**, the document will no longer be synchronized with that location.

----------


Publication
-------------

Once you are happy with your document, you can publish it on different websites directly from StackEdit. As for now, StackEdit can publish on **Blogger**, **Dropbox**, **Gist**, **GitHub**, **Google Drive**, **Tumblr**, **WordPress** and on any SSH server.

#### <i class="icon-upload"></i> Publish a document

You can publish your document by opening the <i class="icon-upload"></i> **Publish** sub-menu and by choosing a website. In the dialog box, you can choose the publication format:

- Markdown, to publish the Markdown text on a website that can interpret it (**GitHub** for instance),
- HTML, to publish the document converted into HTML (on a blog for example),
- Template, to have a full control of the output.

> **Note:** The default template is a simple webpage wrapping your document in HTML format. You can customize it in the **Advanced** tab of the <i class="icon-cog"></i> **Settings** dialog.

#### <i class="icon-upload"></i> Update a publication

After publishing, StackEdit will keep your document linked to that publication which makes it easy for you to update it. Once you have modified your document and you want to update your publication, click on the <i class="icon-upload"></i> button in the navigation bar.

> **Note:** The <i class="icon-upload"></i> button is disabled when your document has not been published yet.

#### <i class="icon-upload"></i> Manage document publication

Since one document can be published on multiple locations, you can list and manage publish locations by clicking <i class="icon-upload"></i> **Manage publication** in the <i class="icon-provider-stackedit"></i> menu panel. This will let you remove publication locations that are associated to your document.

> **Note:** If the file has been removed from the website or the blog, the document will no longer be published on that location.

----------


Markdown Extra
--------------------

StackEdit supports **Markdown Extra**, which extends **Markdown** syntax with some nice features.

> **Tip:** You can disable any **Markdown Extra** feature in the **Extensions** tab of the <i class="icon-cog"></i> **Settings** dialog.

> **Note:** You can find more information about **Markdown** syntax [here][2] and **Markdown Extra** extension [here][3].


### Tables

**Markdown Extra** has a special syntax for tables:

Item     | Value
-------- | ---
Computer | $1600
Phone    | $12
Pipe     | $1

You can specify column alignment with one or two colons:

| Item     | Value | Qty   |
| :------- | ----: | :---: |
| Computer | $1600 |  5    |
| Phone    | $12   |  12   |
| Pipe     | $1    |  234  |


### Definition Lists

**Markdown Extra** has a special syntax for definition lists too:

Term 1
Term 2
:   Definition A
:   Definition B

Term 3

:   Definition C

:   Definition D

	> part of definition D


### Fenced code blocks

GitHub's fenced code blocks are also supported with **Highlight.js** syntax highlighting:

```
// Foo
var bar = 0;
```

> **Tip:** To use **Prettify** instead of **Highlight.js**, just configure the **Markdown Extra** extension in the <i class="icon-cog"></i> **Settings** dialog.

> **Note:** You can find more information:

> - about **Prettify** syntax highlighting [here][5],
> - about **Highlight.js** syntax highlighting [here][6].


### Footnotes

You can create footnotes like this[^footnote].

  [^footnote]: Here is the *text* of the **footnote**.


### SmartyPants

SmartyPants converts ASCII punctuation characters into "smart" typographic punctuation HTML entities. For example:

|                  | ASCII                        | HTML              |
 ----------------- | ---------------------------- | ------------------
| Single backticks | `'Isn't this fun?'`            | 'Isn't this fun?' |
| Quotes           | `"Isn't this fun?"`            | "Isn't this fun?" |
| Dashes           | `-- is en-dash, --- is em-dash` | -- is en-dash, --- is em-dash |


### Table of contents

You can insert a table of contents using the marker `[TOC]`:

[TOC]


### MathJax

You can render *LaTeX* mathematical expressions using **MathJax**, as on [math.stackexchange.com][1]:

The *Gamma function* satisfying $\Gamma(n) = (n-1)!\quad\forall n\in\mathbb N$ is via the Euler integral

$$
\Gamma(z) = \int_0^\infty t^{z-1}e^{-t}dt\,.
$$

> **Tip:** To make sure mathematical expressions are rendered properly on your website, include **MathJax** into your template:

```
<script type="text/javascript" src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML"></script>
```

> **Note:** You can find more information about **LaTeX** mathematical expressions [here][4].


### UML diagrams

You can also render sequence diagrams like this:

```sequence
Alice->Bob: Hello Bob, how are you?
Note right of Bob: Bob thinks
Bob-->Alice: I am good thanks!
```

And flow charts like this:

```flow
st=>start: Start
e=>end
op=>operation: My Operation
cond=>condition: Yes or No?

st->op->cond
cond(yes)->e
cond(no)->op
```

> **Note:** You can find more information:

> - about **Sequence diagrams** syntax [here][7],
> - about **Flow charts** syntax [here][8].

### Support StackEdit

[![](https://cdn.monetizejs.com/resources/button-32.png)](https://monetizejs.com/authorize?client_id=ESTHdCYOi18iLhhO&summary=true)

  [^stackedit]: [StackEdit](https://stackedit.io/) is a full-featured, open-source Markdown editor based on PageDown, the Markdown library used by Stack Overflow and the other Stack Exchange sites.


  [1]: http://math.stackexchange.com/
  [2]: http://daringfireball.net/projects/markdown/syntax "Markdown"
  [3]: https://github.com/jmcmanus/pagedown-extra "Pagedown Extra"
  [4]: http://meta.math.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference
  [5]: https://code.google.com/p/google-code-prettify/
  [6]: http://highlightjs.org/
  [7]: http://bramp.github.io/js-sequence-diagrams/
  [8]: http://adrai.github.io/flowchart.js/







This is a filled out version of the Code for America product framework template for sponsorship document.

Jean, please edit this. I saw your product framework was empty and I thought I would add ours as a starter template.  Feel free to undo this (I don't know how to undo and was accidently working in your document instead of mind. I need to learn to use Github wiki's better)

Introduction. . .

**What’s the problem you’re solving?** 
There is an unmet demand for maps that promote housing construction advocacy well. Production of maps used for advocating housing construction is currently done infrequently, inefficiently and with limited functionality because different organizations producing and using maps have to make them at great time and expense as an original map project. 
See our problem definition document for more info.

Who's your main use case/user? San Francisco Housing Advocacy Coalition (SFHAC) is our primary organization-user who will be a first adopter to modify the map to suit their needs of the moment. SFHAC users are our primary first adopter end-users. 
See our personas document for more info.

What does your product do specifically? aka features Our product is a map based website and widget that is well designed for advocacy of housing construction. It comes preloaded with housing construction advocacy related data. It’s preconfigured to meet housing construction advocacy related needs. It has methods for organizing and mobilizing housing construction advocacy. It supports crowdsourcing information and delegating ownership of data management to partner organizations. It can be shared and branched so this data and functionality need not be re-invented. See our functional goals document for more info.

How does your product benefit the user? SFHAC as an organization-user benefits from having maps that work for them instead of having to work for their maps. The public as an end-user benefits from more convenient options, social media integration, and more insightful information that they can use to achieve their goals. See our user story document for more info.

What is your elevator pitch? 2-3 sentences Think of any pro-housing construction advocacy related project, task or activity that uses a map. We want to make it easier and more effective with our better map. 
See our mission statement document for more info

Is there a bigger “story”? Yes. There are several “bigger stories” depending on your perspective. 
We’d like to hear from you about what you feel makes a compelling “bigger story”. We invite you to fill out our online form where you can tell us about yourself and the “bigger story” that you want to hear. The only requirement is that your bigger story must support housing construction advocacy and you must include the use of a map in the story somewhere.

 Random thoughts related to this document. . .

Written By TypeYourNameHere: Yadda Yae Shabbi Shab, write something here, it’s up for grabs.

 Credit for work on this document. . .

Steve Whetstone: Created initial document wrote the majority of the unsigned content.

Addyourname_here: one sentence for each contribution so we know who to thank and credit.

 Table of Contents. . . Product Framework Introduction. . . What’s the problem you’re solving? Who's your main use case/user? What does your product do specifically? aka features How does your product benefit the user? What is your elevator pitch? 2-3 sentences Is there a bigger “story”? Random thoughts related to this document. . . Credit for work on this document. . . Table of Contents. . . Related documents. . .

 Related documents. . . see the SFBrigade document titled “Officially Sponsored Projects ABOUT (draft)” for more info. This is one of the documents needed for getting officially sponsored and also a good idea for structuring our document folders or information architecture. We have a copy of the SFBrigade master we’ve marked up and edited for specefic to SF-in-progress matters. 
https://docs.google.com/document/d/1zY5UQLeqklJLJYtEzWdADmFii2oFnh1rFflNUD63W9M/edit

need to format the above for Git and Markdown formatting. Here's a great free markdown editor. try it in the browser at https://stackedit.io/editor
Welcome to StackEdit!
===================


Hey! I'm your first Markdown document in **StackEdit**[^stackedit]. Don't delete me, I'm very helpful! I can be recovered anyway in the **Utils** tab of the <i class="icon-cog"></i> **Settings** dialog.

----------


Documents
-------------

StackEdit stores your documents in your browser, which means all your documents are automatically saved locally and are accessible **offline!**

> **Note:**

> - StackEdit is accessible offline after the application has been loaded for the first time.
> - Your local documents are not shared between different browsers or computers.
> - Clearing your browser's data may **delete all your local documents!** Make sure your documents are synchronized with **Google Drive** or **Dropbox** (check out the [<i class="icon-refresh"></i> Synchronization](#synchronization) section).

#### <i class="icon-file"></i> Create a document

The document panel is accessible using the <i class="icon-folder-open"></i> button in the navigation bar. You can create a new document by clicking <i class="icon-file"></i> **New document** in the document panel.

#### <i class="icon-folder-open"></i> Switch to another document

All your local documents are listed in the document panel. You can switch from one to another by clicking a document in the list or you can toggle documents using <kbd>Ctrl+[</kbd> and <kbd>Ctrl+]</kbd>.

#### <i class="icon-pencil"></i> Rename a document

You can rename the current document by clicking the document title in the navigation bar.

#### <i class="icon-trash"></i> Delete a document

You can delete the current document by clicking <i class="icon-trash"></i> **Delete document** in the document panel.

#### <i class="icon-hdd"></i> Export a document

You can save the current document to a file by clicking <i class="icon-hdd"></i> **Export to disk** from the <i class="icon-provider-stackedit"></i> menu panel.

> **Tip:** Check out the [<i class="icon-upload"></i> Publish a document](#publish-a-document) section for a description of the different output formats.


----------


Synchronization
-------------------

StackEdit can be combined with <i class="icon-provider-gdrive"></i> **Google Drive** and <i class="icon-provider-dropbox"></i> **Dropbox** to have your documents saved in the *Cloud*. The synchronization mechanism takes care of uploading your modifications or downloading the latest version of your documents.

> **Note:**

> - Full access to **Google Drive** or **Dropbox** is required to be able to import any document in StackEdit. Permission restrictions can be configured in the settings.
> - Imported documents are downloaded in your browser and are not transmitted to a server.
> - If you experience problems saving your documents on Google Drive, check and optionally disable browser extensions, such as Disconnect.

#### <i class="icon-refresh"></i> Open a document

You can open a document from <i class="icon-provider-gdrive"></i> **Google Drive** or the <i class="icon-provider-dropbox"></i> **Dropbox** by opening the <i class="icon-refresh"></i> **Synchronize** sub-menu and by clicking **Open from...**. Once opened, any modification in your document will be automatically synchronized with the file in your **Google Drive** / **Dropbox** account.

#### <i class="icon-refresh"></i> Save a document

You can save any document by opening the <i class="icon-refresh"></i> **Synchronize** sub-menu and by clicking **Save on...**. Even if your document is already synchronized with **Google Drive** or **Dropbox**, you can export it to a another location. StackEdit can synchronize one document with multiple locations and accounts.

#### <i class="icon-refresh"></i> Synchronize a document

Once your document is linked to a <i class="icon-provider-gdrive"></i> **Google Drive** or a <i class="icon-provider-dropbox"></i> **Dropbox** file, StackEdit will periodically (every 3 minutes) synchronize it by downloading/uploading any modification. A merge will be performed if necessary and conflicts will be detected.

If you just have modified your document and you want to force the synchronization, click the <i class="icon-refresh"></i> button in the navigation bar.

> **Note:** The <i class="icon-refresh"></i> button is disabled when you have no document to synchronize.

#### <i class="icon-refresh"></i> Manage document synchronization

Since one document can be synchronized with multiple locations, you can list and manage synchronized locations by clicking <i class="icon-refresh"></i> **Manage synchronization** in the <i class="icon-refresh"></i> **Synchronize** sub-menu. This will let you remove synchronization locations that are associated to your document.

> **Note:** If you delete the file from **Google Drive** or from **Dropbox**, the document will no longer be synchronized with that location.

----------


Publication
-------------

Once you are happy with your document, you can publish it on different websites directly from StackEdit. As for now, StackEdit can publish on **Blogger**, **Dropbox**, **Gist**, **GitHub**, **Google Drive**, **Tumblr**, **WordPress** and on any SSH server.

#### <i class="icon-upload"></i> Publish a document

You can publish your document by opening the <i class="icon-upload"></i> **Publish** sub-menu and by choosing a website. In the dialog box, you can choose the publication format:

- Markdown, to publish the Markdown text on a website that can interpret it (**GitHub** for instance),
- HTML, to publish the document converted into HTML (on a blog for example),
- Template, to have a full control of the output.

> **Note:** The default template is a simple webpage wrapping your document in HTML format. You can customize it in the **Advanced** tab of the <i class="icon-cog"></i> **Settings** dialog.

#### <i class="icon-upload"></i> Update a publication

After publishing, StackEdit will keep your document linked to that publication which makes it easy for you to update it. Once you have modified your document and you want to update your publication, click on the <i class="icon-upload"></i> button in the navigation bar.

> **Note:** The <i class="icon-upload"></i> button is disabled when your document has not been published yet.

#### <i class="icon-upload"></i> Manage document publication

Since one document can be published on multiple locations, you can list and manage publish locations by clicking <i class="icon-upload"></i> **Manage publication** in the <i class="icon-provider-stackedit"></i> menu panel. This will let you remove publication locations that are associated to your document.

> **Note:** If the file has been removed from the website or the blog, the document will no longer be published on that location.

----------


Markdown Extra
--------------------

StackEdit supports **Markdown Extra**, which extends **Markdown** syntax with some nice features.

> **Tip:** You can disable any **Markdown Extra** feature in the **Extensions** tab of the <i class="icon-cog"></i> **Settings** dialog.

> **Note:** You can find more information about **Markdown** syntax [here][2] and **Markdown Extra** extension [here][3].


### Tables

**Markdown Extra** has a special syntax for tables:

Item     | Value
-------- | ---
Computer | $1600
Phone    | $12
Pipe     | $1

You can specify column alignment with one or two colons:

| Item     | Value | Qty   |
| :------- | ----: | :---: |
| Computer | $1600 |  5    |
| Phone    | $12   |  12   |
| Pipe     | $1    |  234  |


### Definition Lists

**Markdown Extra** has a special syntax for definition lists too:

Term 1
Term 2
:   Definition A
:   Definition B

Term 3

:   Definition C

:   Definition D

	> part of definition D


### Fenced code blocks

GitHub's fenced code blocks are also supported with **Highlight.js** syntax highlighting:

```
// Foo
var bar = 0;
```

> **Tip:** To use **Prettify** instead of **Highlight.js**, just configure the **Markdown Extra** extension in the <i class="icon-cog"></i> **Settings** dialog.

> **Note:** You can find more information:

> - about **Prettify** syntax highlighting [here][5],
> - about **Highlight.js** syntax highlighting [here][6].


### Footnotes

You can create footnotes like this[^footnote].

  [^footnote]: Here is the *text* of the **footnote**.


### SmartyPants

SmartyPants converts ASCII punctuation characters into "smart" typographic punctuation HTML entities. For example:

|                  | ASCII                        | HTML              |
 ----------------- | ---------------------------- | ------------------
| Single backticks | `'Isn't this fun?'`            | 'Isn't this fun?' |
| Quotes           | `"Isn't this fun?"`            | "Isn't this fun?" |
| Dashes           | `-- is en-dash, --- is em-dash` | -- is en-dash, --- is em-dash |


### Table of contents

You can insert a table of contents using the marker `[TOC]`:

[TOC]


### MathJax

You can render *LaTeX* mathematical expressions using **MathJax**, as on [math.stackexchange.com][1]:

The *Gamma function* satisfying $\Gamma(n) = (n-1)!\quad\forall n\in\mathbb N$ is via the Euler integral

$$
\Gamma(z) = \int_0^\infty t^{z-1}e^{-t}dt\,.
$$

> **Tip:** To make sure mathematical expressions are rendered properly on your website, include **MathJax** into your template:

```
<script type="text/javascript" src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML"></script>
```

> **Note:** You can find more information about **LaTeX** mathematical expressions [here][4].


### UML diagrams

You can also render sequence diagrams like this:

```sequence
Alice->Bob: Hello Bob, how are you?
Note right of Bob: Bob thinks
Bob-->Alice: I am good thanks!
```

And flow charts like this:

```flow
st=>start: Start
e=>end
op=>operation: My Operation
cond=>condition: Yes or No?

st->op->cond
cond(yes)->e
cond(no)->op
```

> **Note:** You can find more information:

> - about **Sequence diagrams** syntax [here][7],
> - about **Flow charts** syntax [here][8].

### Support StackEdit

[![](https://cdn.monetizejs.com/resources/button-32.png)](https://monetizejs.com/authorize?client_id=ESTHdCYOi18iLhhO&summary=true)

  [^stackedit]: [StackEdit](https://stackedit.io/) is a full-featured, open-source Markdown editor based on PageDown, the Markdown library used by Stack Overflow and the other Stack Exchange sites.


  [1]: http://math.stackexchange.com/
  [2]: http://daringfireball.net/projects/markdown/syntax "Markdown"
  [3]: https://github.com/jmcmanus/pagedown-extra "Pagedown Extra"
  [4]: http://meta.math.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference
  [5]: https://code.google.com/p/google-code-prettify/
  [6]: http://highlightjs.org/
  [7]: http://bramp.github.io/js-sequence-diagrams/
  [8]: http://adrai.github.io/flowchart.js/


### ### ###
<div id="header">Product Framework SF-in-progress</div>


[](#)[](#)

<table cellpadding="0" cellspacing="0" class="c33">

<tbody>

<tr class="c3">

<td class="c10" colspan="1" rowspan="2">

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 130.00px; height: 97.33px;">![pub](https://lh4.googleusercontent.com/Z4KTTmSSsBOslpBWHuffTYsRj9bFMW83sDeGJ6AfhXppSPpP_6pp6lyfDUz_sm4i3sdgVxXgDRYNUrZ4di-5sWRojvnBUiPUHpbvlqraLcxqxbZl5qDggvkKx1aBT2Vl4dAlemY)</span>

</td>

<td class="c29" colspan="1" rowspan="1">

<span class="c4">[On-boarding](https://docs.google.com/document/d/1kpHiCtYgGAvCcUv2BatewB3YYiyPM1PvuKrxY3d_EV0/edit)</span><span class="c17"> +</span><span class="c17">[ ](http://www.google.com/url?q=http%3A%2F%2Fsf-in-progress.surge.sh%2F&sa=D&sntz=1&usg=AFQjCNGdAfw_wfBdAw83usdJURC6a6Vh9g)</span><span class="c4">[Public Website](http://www.google.com/url?q=http%3A%2F%2Fsf-in-progress.surge.sh%2F&sa=D&sntz=1&usg=AFQjCNGdAfw_wfBdAw83usdJURC6a6Vh9g)</span><span class="c17"> +</span><span class="c17">[ ](https://www.google.com/url?q=https%3A%2F%2Ftrello.com%2Fb%2FoDtbukCH%2Fsf-in-progress&sa=D&sntz=1&usg=AFQjCNEXvUvcv066hAKAUTAcM4xGewU_nA)</span><span class="c4">[Trello](https://www.google.com/url?q=https%3A%2F%2Ftrello.com%2Fb%2FoDtbukCH%2Fsf-in-progress&sa=D&sntz=1&usg=AFQjCNEXvUvcv066hAKAUTAcM4xGewU_nA)</span><span class="c17"> +</span><span class="c17">[ ](https://groups.google.com/forum/#!forum/sfinprogress)</span><span class="c4">[Slack](https://groups.google.com/forum/#!forum/sfinprogress)</span><span class="c17"> +</span><span class="c17">[ ](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fjmcelroy5%2FSF-in-Progress&sa=D&sntz=1&usg=AFQjCNFWx6_q5IXYV4O0RpEz-KayWgaeiw)</span><span class="c4">[Git](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fjmcelroy5%2FSF-in-Progress&sa=D&sntz=1&usg=AFQjCNFWx6_q5IXYV4O0RpEz-KayWgaeiw)</span><span class="c17"> +</span><span class="c17">[ ](https://groups.google.com/forum/#!forum/sfinprogress)</span><span class="c4">[Google Group](https://groups.google.com/forum/#!forum/sfinprogress)</span><span class="c17"> +</span> <span class="c4">[Google Drive](https://drive.google.com/drive/folders/0B1_f25n12ejNSWc2bmVlcFp4TjA/0B3EtJjXG7BqAM1VVT1NJeHRKODA/0B3XTBxBQSd0hfnhwbEstTUs4a3d2ZUJ2d1NldS01ODg5dWNqQnFuRUt3RTNnYWJ5X2UtWk0/0B11-92BwagiSbnhxbWV5RW9wMmM/0B3EtJjXG7BqAfm1lWEY0ak1SYjdBLWs4RkJnQnNPY0hQSzFHbmc5X2pTSTJJTXlYZEZBcjQ)</span>

</td>

</tr>

<tr class="c3">

<td class="c29 c25" colspan="1" rowspan="1">

# <a name="h.asqr4w6z5my6"></a><span class="c31">Product Framework</span>

<span class="c25">This is a branded version of the Code for America product framework template for sponsorship document</span><span class="c30 c34 c16 c25 c38">.</span>

</td>

</tr>

</tbody>

</table>

<span class="c17"></span>

## <a name="h.xz5io3s9fx7c"></a><span> </span><span class="c18">Introduction. . .</span>

<span></span>

1.  ### <a name="h.nxdj97lu5mxs"></a><span>What’s the problem you’re solving?</span>

1.  <span>There is an unmet demand for maps that promote housing construction advocacy well.  Production of maps used for advocating housing construction is currently done infrequently, inefficiently and with limited functionality because different organizations producing and using maps have to make them at great time and expense as an original map project.  </span>
2.  <span>See our</span> <span class="c8">[problem definition document](https://docs.google.com/document/d/1S6PNEBhbBSRJF797y41WhJgjkwMb7zdMWc9pH4CksWw/edit)</span><span> for more info.</span>

<span></span>

<span></span>

1.  ### <a name="h.1jckxv2j7u95"></a><span>Who's your main use case/user?</span>

1.  <span>San Francisco Housing Advocacy Coalition (SFHAC) is our primary organization-user who will be a first adopter to modify the map to suit their needs of the moment.</span>
2.  <span>SFHAC users are our primary first adopter end-users.  </span>
3.  <span>See our</span> <span class="c8">[personas document](https://docs.google.com/document/d/1a0fFF_st11-LdJu-T3gcy9xYWjTfU27bL8fpjnFgXVU/edit)</span><span> for more info.</span>

<span></span>

<span></span>

1.  ### <a name="h.ferxkzqqcfzg"></a><span>What does your product do specifically? aka features</span>

1.  <span>Our product is a map based website and widget that is well designed for advocacy of housing construction.</span>

1.  <span>It comes preloaded with housing construction advocacy related data.</span>
2.  <span>It’s preconfigured to meet housing construction advocacy related needs.</span>
3.  <span>It has methods for organizing and mobilizing housing construction advocacy.</span>
4.  <span>It supports crowdsourcing information and delegating ownership of data management to partner organizations.</span>
5.  <span>It can be shared and branched so this data and functionality need not be re-invented.</span>

1.  <span>See our</span> <span class="c8">[functional goals document](https://docs.google.com/document/d/1lflY6hfg_hX6L5dKFfTMUt2X4buhvduScoGSQsPzqT0/edit)</span><span> for more info.</span>

<span></span>

<span></span>

1.  ### <a name="h.3kaf0wf5oylm"></a><span>How does your product benefit the user?</span>

1.  <span>SFHAC as an organization-user benefits from having maps that work for them instead of having to work for their maps.</span>
2.  <span>The public as an end-user benefits from more convenient options, social media integration, and more insightful information that they can use to achieve their goals.</span>
3.  <span>See our</span> <span class="c8">[user story document](https://docs.google.com/document/d/1tmrax9wWRgnZHUZau6_VaK8y7DNBJ7ebk9mhQMCeD_s/edit)</span><span> for more info.</span>

<span></span>

<span></span>

1.  ### <a name="h.i6bvwtq14yyz"></a><span>What is your elevator pitch? 2-3 sentences</span>

1.  <span>Think of any pro-housing construction advocacy related project, task or activity that uses a map. We want to make it easier and more effective with our better map.  </span>
2.  <span>See our</span> <span class="c8">[mission statement document](https://docs.google.com/document/d/16bwxzntbViVqiRAKLXejsmG_ojmLyn4Vbos5lM6g1aQ/edit#heading=h.ty9xv5c3omlr)</span><span> for more info</span>

<span></span>

<span></span>

1.  ### <a name="h.92yibl4nmvgb"></a><span>Is there a bigger “story”?</span>

1.  <span>Yes.</span>
2.  <span>There are several “bigger stories” depending on your perspective.  </span>
3.  <span>We’d like to hear from you about what you feel makes a compelling “bigger story”.  We invite you to</span> <span class="c8">[fill out our online form](https://docs.google.com/forms/d/1YqcmP77TuKILTs3nnAo05y3WuyQSqeBRbT4TDPhv0us/viewform)</span><span> where you can tell us about yourself and the “bigger story” that you want to hear.  The only requirement is that your bigger story must support housing construction advocacy and you must include the use of a map in the story somewhere.</span>

<span></span>

<span></span>

## <a name="h.hd8nkwqmn9n6"></a><span> Random thoughts related to this document. . .</span>

* * *

<span class="c13"></span>

<span class="c13"></span>

<span class="c13">Written By __TypeYourNameHere__:</span>

<span>Yadda Yae Shabbi Shab,   
write something here,   
it’s up for grabs.  </span>

<span></span>

<span></span>

## <a name="h.ntickt8lcl1a"></a><span class="c18"> Credit for work on this document. . .</span>

* * *

<span></span>

<span class="c21 c13">Steve Whetstone:</span><span class="c21"> Created initial document wrote the majority of the unsigned content.</span>

* * *

<span></span>

<span class="c13">Add_your_name_here</span><span>:</span><span class="c16"> one sentence for each contribution so we know who to</span> <span>thank and credit</span><span class="c16">.</span>

## <a name="h.9zlwrdxnf1vs"></a>

* * *

## <a name="h.aj5nbhhrapl3"></a>

## <a name="h.m5n5d0r133kz"></a><span class="c18"> Table of Contents. . .</span>

<span class="c8">[Product Framework](#h.asqr4w6z5my6)</span>

<span class="c8">[Introduction. . .](#h.xz5io3s9fx7c)</span>

<span class="c8">[What’s the problem you’re solving?](#h.nxdj97lu5mxs)</span>

<span class="c8">[Who's your main use case/user?](#h.1jckxv2j7u95)</span>

<span class="c8">[What does your product do specifically? aka features](#h.ferxkzqqcfzg)</span>

<span class="c8">[How does your product benefit the user?](#h.3kaf0wf5oylm)</span>

<span class="c8">[What is your elevator pitch? 2-3 sentences](#h.i6bvwtq14yyz)</span>

<span class="c8">[Is there a bigger “story”?](#h.92yibl4nmvgb)</span>

<span class="c8">[Random thoughts related to this document. . .](#h.hd8nkwqmn9n6)</span>

<span class="c8">[Credit for work on this document. . .](#h.ntickt8lcl1a)</span>

<span class="c8">[Table of Contents. . .](#h.m5n5d0r133kz)</span>

<span class="c8">[Related documents. . .](#h.fj75hb99lzeh)</span>

# ## ### `
***
`<span></span>

* * *

<span></span>

## <a name="h.fj75hb99lzeh"></a><span> Related documents. . .</span>

<span>see the SFBrigade document titled “Officially Sponsored Projects ABOUT (draft)” for more info. This is one of the documents needed for getting officially sponsored and also a good idea for structuring our document folders or information architecture. W</span><span>e have a copy of the SFBrigade master we’ve marked up and edited for specefic to SF-in-progress matters.  </span>

<span class="c8">[https://docs.google.com/document/d/1zY5UQLeqklJLJYtEzWdADmFii2oFnh1rFflNUD63W9M/edit](https://docs.google.com/document/d/1zY5UQLeqklJLJYtEzWdADmFii2oFnh1rFflNUD63W9M/edit)</span><span> </span>

</div>> > > > 