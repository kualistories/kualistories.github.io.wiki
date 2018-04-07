# How to add a new post

### Step 1: Getting started

1. Login to your GitHub account. _(Not a member of the [kualistories](https://github.com/kualistories) organization but think you should be? [Request access](mailto:kualistories@gmail.com)!)_

2. Go to [https://github.com/kualistories/kualistories.github.io](https://github.com/kualistories/kualistories.github.io) and click on the `_posts` folder. You should see a list of posts.

3. Click on the `Create new file` button located on the top right of the posts list. 

4. At the top of the page that comes up, you can fill in the name of your new file. Use the `YYYY-MM-DD-name-of-the-post.markdown` naming convention to keep things organized. 

5. You should see a textbox appear, which you can use to begin typing your post.

### Step 2: Adding front matter

1. At the top of your post, you will need to add something called [front matter](https://jekyllrb.com/docs/frontmatter/) to the post so that we can automatically turn this post into a webpage. To get started, copy this template into your textbox and fill in the relevant fields (leave the `layout` field as `post`, this makes sure that your post gets rendered in the same way as all the other posts). For an example of how to fill this in, have a look at the [example post](https://github.com/kualistories/kualistories.github.io/wiki/Example-Post).

```
---
layout: post
title: 
author: 
date: 
tags: 
silhouette: /img/[CHANGE_THIS].jpg
background: /img/[CHANGE_THIS].jpg
summary: 
chunk-origin:
editors-note: 
---
```

2. Pay special attention to the `silhouette` and `background` fields. This tells the website which silhouette and background images to use on the post's thumbnail picture. Before using a picture, you need to upload it to the `img` folder (go back [here](https://github.com/kualistories/kualistories.github.io) to find the `img` folder, then click on `Upload files`). Now, simply replace the `[CHANGE_THIS]` parts in the template with the names of the images you just uploaded. **If you're not sure, don't hesitate to ask for help!**

3. Other things to note:
- Multiple tags per post is supported; simply separate each tag with a space. For example, `tags: university anecdote`
- Chunk-origin is a path to the original interview that a chunk came from. If the original interview file is `YYYY-MM-DD-interview-title.markdown`, then use `chunk-origin: /YYYY/MM/DD/interview-title`, noting the use of three `/` symbols in this case. If your post is not a chunk, simply leave the field blank.
- Editors-note is an optional field if you wish to add an editor's note at the beginning of the post. If not, you can leave the field blank.

> This convention of using **front matter** comes from the fact that we use a website-building engine called [Jekyll](https://jekyllrb.com/)) to automatically build a website from your post, but this isn't important for the purpose of this tutorial!

### Step 3: Writing the post

1. Create a new post using [Markdown](https://help.github.com/articles/basic-writing-and-formatting-syntax/). If you've never heard of Markdown, don't worry! It's basically a way to write pretty formatted text using a very simple set of rules (called the _Markdown syntax_), but on GitHub, you can simply use the buttons on top of the textbox to help you get the format you want!

2. For an example of a typical Kuali post style, have a look at the [example post](https://github.com/kualistories/kualistories.github.io/wiki/Example-Post).

3. Don't forget to use the `Preview` tab to check if your post is turning out the way you expect it to (the preview will not look exactly like the final rendering, but it is good for identifying simple Markdown errors). 

![markdown-gif](https://help.github.com/assets/images/help/writing/markdown-toolbar.gif)
