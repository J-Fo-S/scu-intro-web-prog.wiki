### Sessions 4 -6

We now have a fundamental understanding of using p5.js - a JavaScript library - to generate graphic design in our web browser. We also have a basic understanding of some programming fundamentals, such as using variables, loops and library functions. Even more, we understand how our program links together our JavaScript program and libraries through an html file, which allows all to be visible in our browser. We will focus on this last aspect - linking - to begin building our first static website with HTML and CSS.

#### What Is CSS?

CSS is a file type which stands for "Cascading Style Sheets". Simply put, CSS allows us to both <b>position</b> and <b>style</b> all of our elements in our HTML pages (e.g. sections, text, images, etc.). One important benefit of using CSS is that we can use native <b>elements</b>, <b>ID</b> and <b>class</b> to position and style many elements with only one script. 

Imagine you have a website with a header, a footer, a left navigation column, and a center content section. Each navigation column link opens to another page with the same setup but different content. You want the layout, color scheme and text format to be consistent throughout all of it. Using HTML, you would have to rewrite the specifications for each element on each page - very time consuming! And if you find a mistake or want to change something, then you must redo each one. This is not ideal.

HTML has <b>native elements</b> such as headers(```<h1>...</h1>```), paragraphs(```<p>...</p>```), divisions(```<div>...</div>```), and many others. With CSS, you can position and style each of these once for as many times as they get used. 

Or, perhaps you want to position or style across different elements. For this, use CSS <b>class</b> for each element - regardless of element type - that you need to position and style, and specify its attributes once. Then in the HTML file you simply link the class using its name (e.g. ```.quotation```, ```.grayscale```, etc.).

Or, perhaps you have native elements and classes with CSS attributes, but there is one element you want to be different (e.g. a different background color for the home page only). For this, use CSS <b>ID</b> for the one specific element you want different (e.g. ```#homecolor```) position or styling for.  