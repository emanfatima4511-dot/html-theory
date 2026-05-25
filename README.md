# Theoretical QnA
0.
What is HTML and what is the difference between
HTML and HTML5?

Ans: "HTML" (Hyper text markup language) is a standard language use to create structure of webpage. It uses different tags like <p> for paragraph, <h1>,<h2>... for headings etc to create the structure of webpage.
"HTML5" is the latest version of html it includes some advance concepts like semantic tags, native multimedia support and ease in the code structure.

1.
What are semantic HTML tags? Why are they
important in web development?

Ans: "Semantic tags" are the tags that clearly describe the meaning of itself like why we are using it even a nontech person can understand the use oF it. For example: <nav> tag can clearly describe that the context is about navbar or <figure> tag clearly describe we are using any figure(image).
They are important in web development because:
1. It enhances readability.
2. Good for SEO ranking.
3. Browser compatablity.

2.
What is the difference between <div> and <span>
tags?

Ans: "<div>" tag is a BLOCK level element.
``html``
<div>
  <h2>Title</h2>
  <p>This is a paragraph inside a div.</p>
</div>

1. Takes up the full width of its parent.
2. Always starts on a new line.
3. Used to group large sections of content or layout.
4. Works as a container for other elements.

"<span>" tag is an INLINE element.
``html``
<p>My favorite color is <span style="color: red;">red</span>.</p>

1. Takes up only as much width as its content.
2. Does not start on a new line.
3. Used to style or group a small part of text/content.
4. Works inside a line of text.

3.
Explain the difference between block-level elements
and inline elements.

"Block-level" elements are the elements that always start on a new line, take up the whole width available, used as a container for other tags/elements. "<div>" is the most used block element.
For example:<div>, <p>, <h1>..<h6>, <ul>, <ol>,<header>, <footer>, <nav>, <form>, <table>
"Inline-elements" are the elements that take only the width that is required, does not start ona  new line, use for small piece of content within a line, can be use to style only a small part of text from whole line.
For example:<span>, <a>, <strong>, <em>, <img>, <input>

4.
What is the purpose of the DOCTYPE declaration in
HTML?
"<DOCTYPE>" element use as the first line of html document. The main purpose of DOCTYPE is to tell the browser which version of html to use diffrent version use different DOCTYPE attributes . Currently the latest version of html which is html5 is declaring it as "<!DOCTYPE html> so the browser should know thw html 5 version is in use right now.

5.
What is the difference between id and class
attributes?

Ans: "id" and "class" are the selector of css use to design different elements using their id and class name. The main difference between class and id selector is "id" selctor is used for giving specific name to a specific element it must be unique for every element no more than one element can have same id name like other. On the other hand "class" can be used with same name for different elements.

6.
How do you create a form in HTML? Which input
types are commonly used?

Ans: A form is created using the <form> tag. It wraps all input elements and defines where and how data is sent.
``html ``
<form action="/submit" method="POST">
  <!-- inputs go here -->
  <input type="text"/>
  <button type="submit">Submit</button>
</form>

It is used to get information from the user and save that information in databases for later use i.e for login/sign-up, or a servey form etc.
Common types we can use in a form are: "text"" for string or character data i.e name, ""number" for numerical data i.e Age, marks etc, "email" for getting email id of user, "date" for date of certain event may be date of birth etc, "color" for color input etc their are too many other input types for getting certain data.

7.
What are meta tags in HTML and why are they used?

Ans: Meta tags are HTML tags that provide "metadata"" information about the webpage rather than content on the webpage. They are placed inside the <head> section and are not visible to users on the page, but are read by browsers, search engines, and social media platforms.
``html``
<head>
  <meta charset="UTF-8">
  <meta name="description" content="This is my website">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
They are use for SEO, Browser information, Responsive design etc.

8.
Explain the purpose of the alt attribute in the <img> tag.

Ans: The alt (alternative text) attribute provides a text description of an image. It is placed inside the <img> tag and describes what the image shows.
``html``
<img src="example.jpg" alt="It is an alternative text">
It act as a fallback when image is not able to load.

9.
How do you make an image clickable in HTML?

Ans: To make an image cliackable we can wrap the image tag in an <a>(anchor tag).
For example: 
``html``
<a href="https://www.google.com">
  <img src="logo.png" alt="Click to visit Google">
</a>
That's it! The image now acts as a clickable link.

10.
What is the difference between JPG, PNG, SVG, and
WebP image formats in web development?

JPG: JPG uses lossy compression, meaning some image data is permanently removed to reduce file size. It does not support transparency and quality degrades with repeated editing. It is best used for photographs and background images

PNG: PNG uses lossless compression, meaning no image data is lost. It supports transparency (alpha channel) and preserves sharp edges and text perfectly. It is best used for logos, icons, and screenshots.

SVG: SVG is a vector-based format made of mathematical shapes rather than pixels. It is infinitely scalable without any quality loss, supports transparency and animation, and can be styled with CSS. It is best used for icons, logos, and illustrations.

11.
What are semantic tags introduced in HTML5 such as
<header>, <footer>, <section>, and <article>?

HTML5 introduced a set of semantic tags that give clear meaning to different parts of a webpage. Before HTML5, developers used <div> for everything making code hard to read. Semantic tags describe what the content is, not just how it looks.

12.
What is the difference between <script>, async, and
defer in HTML?

Ans: When the browser sees a <script> tag, how and when it loads the script depends on the attribute used.
1. <script> tag:
Stops HTML parsing, downloads and executes the script immediately, then continues.
It slows down page loading.
2."async"
1. Downloads script in the background while HTML keeps parsing.
2. Executes as soon as it's downloaded — order is not guaranteed.
3. Best for independent scripts like analytics.

13.
How do you embed audio and video in HTML5?

Ans: We can embed audio using <audio> tag:
``html``
<audio controls>
  <source src="song.mp3" type="audio/mpeg">
</audio>
We can embed vedio using <vedio> tag:
``html``
<video controls width="600">
  <source src="video.mp4" type="video/mp4">
</video>

14.
What is the difference between relative paths and
absolute paths in HTML?

Ans: Absolute path is a complete URL that includes the full address that can  works from anywhere.
``html``
<img src="https://www.example.com/images/photo.jpg">
<a href="https://www.google.com">Google</a>
It starts with http, https and always point to the sam elocation regadless of wherever you are.

Relative path is a path relative to the current file's location.
``html``
<img src="images/photo.jpg">
<a href="about.html">About</a>
Used for internal files within our own project.

15.
What are data attributes in HTML (data-*)? Where are
they used?

Ans: Data attributes allow you to store custom data inside any HTML element without using extra variables or hidden inputs. They always start with data- followed by a custom name.
``html``
<div data-user-id="101" data-role="admin">John Doe</div>
data-* attributes store custom data directly on HTML elements, they can be Accessed easily in JavaScript via dataset.

16.
What is the purpose of the viewport meta tag in
responsive web design?

Ans: The viewport meta tag tells the browser how to control the page's dimensions and scaling on different screen sizes  especially mobile devices.
``html``
<meta name="viewport" content="width=device-width, initial-scale=1.0">
Without viewport tag Browser zooms out and shows a tiny desktop version on mobile.

17.
How can you improve SEO using HTML?

Ans: We can improve SEO using different techniques:
1. Use a Descriptive <title> Tag.
``html``
<title>Learn HTML5</title>
Shown in browser tab and search results

2. Use Meta Description.
``html``
<meta name="description" content="Learn HTML5 from scratch with easy examples and tutorials.">
Shown below title in search results

3. Use Semantic Tags.
<header>, <nav>, <main>, <article>, <section>, <footer>
Helps search engines understand page structure

18.
What are accessibility best practices in HTML?

Ans: Accessibility Best Practices in HTML are:
1.  Always Use alt Text on Images
``html``
<img src="logo.png" alt="Company Logo">

2. Use Semantic Tags:
<header>, <nav>, <main>, <article>, <footer>
Screen readers use these to navigate the page

3. Use Proper Heading Hierarchy
``html``
<h1>Page Title</h1>
<h2>Section</h2>
<h3>Subsection</h3>

19.
What is the difference between <strong> vs <b> and
<em> vs <i> tags?

Ans: <strong> vs <b>
Both make text bold visually — but their meaning is different.
``html``
<strong>This is important!</strong>  <!-- Semantic importance -->
<b>This is bold.</b>                 <!-- Just visual bold -->

<em> vs <i>
Both make text italic visually — but their meaning is different.

``html``
<em>This is emphasized!</em>   <!-- Semantic emphasis -->
<i>This is italic.</i>         <!-- Just visual italic -->.






