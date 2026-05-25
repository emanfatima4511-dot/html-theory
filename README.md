# Theoretical QnA — HTML

---

## Q0. What is HTML and what is the difference between HTML and HTML5?

Ans: "HTML" (Hyper Text Markup Language) is a standard language used to create the structure of a webpage. It uses different tags like `<p>` for paragraph, `<h1>`, `<h2>` for headings etc to create the structure of webpage.

"HTML5" is the latest version of HTML. It includes some advanced concepts like semantic tags, native multimedia support and ease in the code structure.

---

## Q1. What are semantic HTML tags? Why are they important in web development?

Ans: "Semantic tags" are the tags that clearly describe the meaning of itself like why we are using it, even a non-tech person can understand the use of it.

For example: `<nav>` tag can clearly describe that the context is about navbar or `<figure>` tag clearly describes we are using any figure (image).

They are important in web development because:
1. It enhances readability.
2. Good for SEO ranking.
3. Better browser compatibility.

---

## Q2. What is the difference between `<div>` and `<span>` tags?

Ans: `<div>` tag is a BLOCK level element.

```html
<div>
  <h2>Title</h2>
  <p>This is a paragraph inside a div.</p>
</div>
```

1. Takes up the full width of its parent.
2. Always starts on a new line.
3. Used to group large sections of content or layout.
4. Works as a container for other elements.

`<span>` tag is an INLINE element.

```html
<p>My favorite color is <span style="color: red;">red</span>.</p>
```

1. Takes up only as much width as its content.
2. Does not start on a new line.
3. Used to style or group a small part of text/content.
4. Works inside a line of text.

---

## Q3. Explain the difference between block-level elements and inline elements.

Ans: "Block-level" elements are the elements that always start on a new line, take up the whole width available, and are used as a container for other tags/elements. `<div>` is the most used block element.

For example: `<div>`, `<p>`, `<h1>`..`<h6>`, `<ul>`, `<ol>`, `<header>`, `<footer>`, `<nav>`, `<form>`, `<table>`

"Inline elements" are the elements that take only the width that is required, do not start on a new line, and are used for small pieces of content within a line.

For example: `<span>`, `<a>`, `<strong>`, `<em>`, `<img>`, `<input>`

---

## Q4. What is the purpose of the DOCTYPE declaration in HTML?

Ans: `<!DOCTYPE html>` is used as the first line of an HTML document. The main purpose of DOCTYPE is to tell the browser which version of HTML to use. Different versions use different DOCTYPE attributes. Currently the latest version of HTML which is HTML5 is declaring it as:

```html
<!DOCTYPE html>
```

So the browser knows that HTML5 is in use right now.

---

## Q5. What is the difference between id and class attributes?

Ans: "id" and "class" are the selectors of CSS used to design different elements using their id and class name.

The main difference is that "id" selector is used for giving a specific name to a specific element, it must be unique — no more than one element can have the same id. On the other hand "class" can be used with the same name for different elements.

```html
<p id="intro">This is unique.</p>
<p class="highlight">These share</p>
<p class="highlight">the same class.</p>
```

---

## Q6. How do you create a form in HTML? Which input types are commonly used?

Ans: A form is created using the `<form>` tag. It wraps all input elements and defines where and how data is sent.

```html
<form action="/submit" method="POST">
  <input type="text" placeholder="Enter name" />
  <button type="submit">Submit</button>
</form>
```

It is used to get information from the user and save that information in databases for later use i.e for login/signup or a survey form etc.

Common input types:
- `text` — for string or character data i.e name
- `number` — for numerical data i.e age, marks
- `email` — for getting email address of user
- `date` — for date input i.e date of birth
- `color` — for color picker input
- `password` — for hidden/masked text
- `radio` — to select one option from a group
- `checkbox` — to select multiple options

---

## Q7. What are meta tags in HTML and why are they used?

Ans: Meta tags are HTML tags that provide "metadata" — information about the webpage rather than content on the webpage. They are placed inside the `<head>` section and are not visible to users on the page, but are read by browsers, search engines, and social media platforms.

```html
<head>
  <meta charset="UTF-8">
  <meta name="description" content="This is my website">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
```

They are used for SEO, giving browser information, and responsive design etc.

---

## Q8. Explain the purpose of the alt attribute in the `<img>` tag.

Ans: The alt (alternative text) attribute provides a text description of an image. It is placed inside the `<img>` tag and describes what the image shows.

```html
<img src="example.jpg" alt="A description of the image">
```

It acts as a fallback when the image is not able to load. It also helps screen readers describe images to visually impaired users and improves SEO.

---

## Q9. How do you make an image clickable in HTML?

Ans: To make an image clickable we can wrap the image tag inside an `<a>` (anchor) tag.

For example:

```html
<a href="https://www.google.com">
  <img src="logo.png" alt="Click to visit Google">
</a>
```

The image now acts as a clickable link.

---

## Q10. What is the difference between JPG, PNG, SVG, and WebP image formats in web development?

Ans:

JPG: JPG uses lossy compression, meaning some image data is permanently removed to reduce file size. It does not support transparency and quality degrades with repeated editing. It is best used for photographs and background images.

PNG: PNG uses lossless compression, meaning no image data is lost. It supports transparency (alpha channel) and preserves sharp edges and text perfectly. It is best used for logos, icons, and screenshots.

SVG: SVG is a vector-based format made of mathematical shapes rather than pixels. It is infinitely scalable without any quality loss, supports transparency and animation, and can be styled with CSS. It is best used for icons, logos, and illustrations.

WebP: WebP is a modern format developed by Google. It produces smaller file sizes than JPG and PNG while maintaining good quality. It also supports transparency and animation. It is best used as a modern replacement for JPG and PNG.

---

## Q11. What are semantic tags introduced in HTML5 such as `<header>`, `<footer>`, `<section>`, and `<article>`?

Ans: HTML5 introduced a set of semantic tags that give clear meaning to different parts of a webpage. Before HTML5, developers used `<div>` for everything making code hard to read. Semantic tags describe what the content is, not just how it looks.

| Tag | Purpose |
|---|---|
| `<header>` | Top section — logo, title, navigation |
| `<footer>` | Bottom section — copyright, links |
| `<nav>` | Navigation links |
| `<main>` | Primary content of the page |
| `<section>` | Thematic grouping of content |
| `<article>` | Independent, self-contained content |
| `<aside>` | Sidebar or related content |

---

## Q12. What is the difference between `<script>`, async, and defer in HTML?

Ans: When the browser sees a `<script>` tag, how and when it loads the script depends on the attribute used.

1. Normal `<script>` tag:
Stops HTML parsing, downloads and executes the script immediately, then continues. It slows down page loading.

```html
<script src="app.js"></script>
```

2. async:
Downloads script in the background while HTML keeps parsing. Executes as soon as it is downloaded — order is not guaranteed. Best for independent scripts like analytics.

```html
<script src="analytics.js" async></script>
```

3. defer:
Downloads script in the background while HTML keeps parsing. Executes only after HTML is fully parsed — order is guaranteed. Best for most scripts.

```html
<script src="app.js" defer></script>
```

---

## Q13. How do you embed audio and video in HTML5?

Ans: We can embed audio using the `<audio>` tag:

```html
<audio controls>
  <source src="song.mp3" type="audio/mpeg">
  Your browser does not support audio.
</audio>
```

We can embed video using the `<video>` tag:

```html
<video controls width="600">
  <source src="video.mp4" type="video/mp4">
  Your browser does not support video.
</video>
```

---

## Q14. What is the difference between relative paths and absolute paths in HTML?

Ans: Absolute path is a complete URL that includes the full address and works from anywhere.

```html
<img src="https://www.example.com/images/photo.jpg">
<a href="https://www.google.com">Google</a>
```

It starts with http or https and always points to the same location regardless of where you are.

Relative path is a path relative to the current file's location.

```html
<img src="images/photo.jpg">
<a href="about.html">About</a>
```

It is used for internal files within our own project.

---

## Q15. What are data attributes in HTML (data-*)? Where are they used?

Ans: Data attributes allow you to store custom data inside any HTML element without using extra variables or hidden inputs. They always start with data- followed by a custom name.

```html
<div data-user-id="101" data-role="admin">John Doe</div>
```

They can be accessed easily in JavaScript via dataset:

```javascript
const div = document.querySelector('div');
console.log(div.dataset.userId); // "101"
console.log(div.dataset.role);   // "admin"
```

They are commonly used for storing product IDs, user roles, tooltips, and filtering content.

---

## Q16. What is the purpose of the viewport meta tag in responsive web design?

Ans: The viewport meta tag tells the browser how to control the page's dimensions and scaling on different screen sizes, especially mobile devices.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Without the viewport tag, the browser zooms out and shows a tiny desktop version on mobile. With it, the page fits perfectly to the screen width, which is essential for responsive design.

---

## Q17. How can you improve SEO using HTML?

Ans: We can improve SEO using different techniques:

1. Use a descriptive `<title>` tag — shown in browser tab and search results:
```html
<title>Learn HTML5 - Beginner's Guide</title>
```

2. Use meta description — shown below title in search results:
```html
<meta name="description" content="Learn HTML5 from scratch with easy examples.">
```

3. Use semantic tags — helps search engines understand page structure:
```html
<header>, <nav>, <main>, <article>, <section>, <footer>
```

4. Use proper heading hierarchy — use only one `<h1>` per page:
```html
<h1>Main Title</h1>
<h2>Section</h2>
```

5. Add alt text to all images so search engines can index them.

---

## Q18. What are accessibility best practices in HTML?

Ans: Accessibility best practices in HTML are:

1. Always use alt text on images:
```html
<img src="logo.png" alt="Company Logo">
```

2. Use semantic tags — screen readers use these to navigate the page:
```html
<header>, <nav>, <main>, <article>, <footer>
```

3. Use proper heading hierarchy:
```html
<h1>Page Title</h1>
<h2>Section</h2>
<h3>Subsection</h3>
```

4. Use `<label>` with every form input:
```html
<label for="email">Email:</label>
<input type="email" id="email">
```

5. Add lang attribute to the `<html>` tag so screen readers know which language to use:
```html
<html lang="en">
```

---

## Q19. What is the difference between `<strong>` vs `<b>` and `<em>` vs `<i>` tags?

Ans: `<strong>` vs `<b>` — both make text bold visually but their meaning is different:

```html
<strong>This is important!</strong>  <!-- Semantic importance -->
<b>This is bold.</b>                 <!-- Just visual bold -->
```

`<strong>` means the content is important — screen readers read it with emphasis. `<b>` is just visual bold with no special meaning.

---

`<em>` vs `<i>` — both make text italic visually but their meaning is different:

```html
<em>This is emphasized!</em>   <!-- Semantic emphasis -->
<i>This is italic.</i>         <!-- Just visual italic -->
```

`<em>` means the content is stressed — screen readers read it with stress. `<i>` is just visual italic with no special meaning.