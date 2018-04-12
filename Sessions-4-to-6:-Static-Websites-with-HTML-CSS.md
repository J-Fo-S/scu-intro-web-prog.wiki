### Sessions 4 - 6

We now have a fundamental understanding of using p5.js - a JavaScript library - to generate graphic design in our web browser. We also have a basic understanding of some programming fundamentals, such as using variables, loops and library functions. Even more, we understand how our program links together our JavaScript program and libraries through an html file, which allows all to be visible in our browser. We will focus on this last aspect - linking - to begin building our first static website with HTML and CSS.

#### What Is CSS?

CSS is a file type which stands for "Cascading Style Sheets". Simply put, CSS allows us to both <b>position</b> and <b>style</b> all of our elements in our HTML pages (e.g. sections, text, images, etc.). One important benefit of using CSS is that we can use native HTML <b>elements</b>, <b>ID</b> and <b>class</b> to position and style many elements with only one script. 

Imagine you have a website with a header, a footer, a left navigation column, and a center content section. Each navigation column link opens to another page with the same setup but different content. You want the layout, color scheme and text format to be consistent throughout all of it. Using HTML, you would have to rewrite the specifications for each element on each page - very time consuming! And if you find a mistake or want to change something, then you must redo each one. This is not ideal.

HTML has <b>native elements</b> such as headers(```<h1>...</h1>```), paragraphs(```<p>...</p>```), divisions(```<div>...</div>```), and many others. With CSS, you can position and style each of these once for as many times as they get used. 

Or, perhaps you want to position or style across different elements. For this, use CSS <b>class</b> for each element - regardless of element type - that you need to position and style, and specify its attributes once. Then in the HTML file you simply link the class using its name (e.g. ```.quotation```, ```.grayscale```, etc.).

Or, perhaps you have native elements and classes with CSS attributes, but there is one element you want to be different (e.g. a different background color for the home page only). For this, use CSS <b>ID</b> for the one specific element you want different (e.g. ```#homecolor```) position or styling for. 

#### 3 Ways of Using CSS

CSS can be utilized with HTML in 3 different ways: <b>inline, internal</b> and <b>external</b>

Though we will practice all 3 ways, using an external CSS file is generally considered best practice. It ensures all of your CSS is in one file, and not spread throughout multiple HTML files. Maintenance and alterations are much easier and manageable this way.

#### Starting from Scratch - The HTML Document

Before we jump into CSS, let's whip up a very basic HTML document that we can then experiment with CSS with. Create a new folder "basic_html", open your text editor (Sublime 3 or whatever else) and create and save a new HTML file called "index.html". 

First, the HTML file must have a header that only the computer reads - telling it that "this is an HTML file". It looks like this:
```
<!DOCTYPE html>
<html>

</html> 
```

We will not see anything yet, but this tells the computer that this is an HTML file and everything between <html> and </html> is HTML.

The first thing we can see is contained with the ```<body> </body>``` elements. Let's get a heading and a paragraph there as proof.

```
<!DOCTYPE html>
<html>
  <body>
    <h1>Yes, I am a heading</h1>
    <p>Yes, I am a paragraph</h>
  </body>
</html>
```

Save and open in your browser and you should see larger heading text and smaller paragraph text in the top left corner. This tells us HTML has a basic formatting for these native elements, but we'll definitely want to do more with them. Let's get an image in there for good measure.

```
<!DOCTYPE html>
<html>
  <body>
    <h1>Yes, I am a heading</h1>
    <img src="https://public-media.interaction-design.org/images/uploads/88e6e6bc206e2799d637529d590376d4.jpg">
    <p>Yes, I am a paragraph</h>
  </body>
</html>
```

Notice that we sourced the image from the internet - we can do either that or source an image from our own directory (more on that later). And again, the image comes in with its own formatting, which we'll most often want to change.

#### Positioning and Styling with HTML

We can do some basic positioning in HTML as well, though it has the shortcomings of having to be manually applied and changed in each case. Still, to see how it works, let's shrink our image to a 200 by 200 pixel square.

```
<!DOCTYPE html>
<html>
  <body>
    <h1>Yes, I am a heading</h1>
    <img src="https://public-media.interaction-design.org/images/uploads/88e6e6bc206e2799d637529d590376d4.jpg" 
      width="200px" height="200px">
    <p>Yes, I am a paragraph</h>
  </body>
</html>
```

Great, it works and interestingly the poorly designed image is easier to read (more on that later too). There's an important point though before we move on - if we give the image attributes of 200px by 200px for width and height, that means it will always be that size no matter what. Displayed on your phone, 200 by 200. Displayed on a HD display, 200 by 200. More often, we will want our websites and content to be proportional - if the screen is bigger they get bigger, and smaller than smaller. To achieve this, we can use % instead of pixels.
```
<!DOCTYPE html>
<html>
  <body>
    <h1>Yes, I am a heading</h1>
    <img src="https://public-media.interaction-design.org/images/uploads/88e6e6bc206e2799d637529d590376d4.jpg" 
      width=20% height=20%
    <p>Yes, I am a paragraph</h>
  </body>
</html>
```

#### Positioning and Styling with CSS

Having touched on HTML, let's turn to CSS. As mentioned, we can use CSS either inline, internally or externally. Inline is probably the least recommended as it's easy to overlook or confuse with internal or external CSS. But, let's check it out. We will change the color and font of the ```<h1>``` heading.
```
<!DOCTYPE html>
<html>
  <body>
    <h1 style= "color: magenta; font-family: Georgia;"> Yes, I am a heading</h1>
    <img src="https://public-media.interaction-design.org/images/uploads/88e6e6bc206e2799d637529d590376d4.jpg" 
      width=20% height=20%>
    <p>Yes, I am a paragraph</h>
  </body>
</html>
```

Great, it works, but fits in awkwardly inside the opening ```<h1>``` tag. Also, note that it has different syntax, such as quotations over attribute and value, and semi-colons. A lot of inline CSS will become confusing to look at and manage.

Let's try internal CSS on our image, and add another image at the same time to show its usefulness.

```
<!DOCTYPE html>
<html>
  <head>
    <style>
      img {width: 20%; height: 20%;}
    </style>
  </head>
  <body>
    <h1 style= "color: magenta; font-family: Georgia;"> Yes, I am a heading</h1>
      <img src="https://public-media.interaction- 
            design.org/images/uploads/88e6e6bc206e2799d637529d590376d4.jpg" alt="interaction-design.org">
      <img src="https://media.wired.com/photos/593265a14dc9b45ccec5da2b/master/w_1200,c_limit/10_watering- 
            can.jpg" alt="wired.com">
      <p>Yes, I am a paragraph</p>
  </body>
</html>
```
 
So you can see that though we only entered dimensions once in our internal CSS, it was applied to both images. This is good. However, though the images are the same width, one is higher than the other. This is due to their original dimensions and that width has priority over height. We'll revisit this later.

Finally, let's apply CSS externally to our ```<p>``` element. To do this, we must create and save a CSS filed called "appstyle.css" in the same folder as our index.html file. In our HTML file, we must link the CSS file in the ```<head>``` section.

```
<link rel="stylesheet" type="text/css" href="appstyle.css">
```

In our CSS file, let's try the following:

```
p {
  color: hotpink;
  font-family: "consolas";
  writing-mode: vertical-rl;
  text-orientation: upright;
}
```

And in our HTML:
```
<!DOCTYPE html>
<html>
  <head>
    <!-- css -->
    <link rel="stylesheet" type="text/css" href="appstyle.css">
    <style>
      img {width: 20%; height: 20%;}
    </style>
  </head>
    <body>
      <h1 style= "color: magenta; font-family: Georgia;"> Yes, I am a heading</h1>
      <img src="https://public-media.interaction-design.org/images/uploads/88e6e6bc206e2799d637529d590376d4.jpg" 
        alt="interaction-design.org">
      <img src="https://media.wired.com/photos/593265a14dc9b45ccec5da2b/master/w_1200,c_limit/10_watering-can.jpg" 
        alt="wired.com">
      <p>Yes,</br> I am</br> a paragraph</p>
    </body>
</html>
```

We should have vertical pink text in consolas font. Search around for some other attributes you can add that might be interesting. Some may not work the way you think (or at all), and we'll explore more of that next class. Let's now focus on our business card assignment with the remaining time.

#### Resources
Here are some essential resources for learning HTML, CSS (and JavaScript) for the web

1. [w3schools.com](https://www.w3schools.com/html/html_basic.asp)
2. [w3schools.com - css](https://www.w3schools.com/html/html_css.asp)
3. [w3schools.com - css selectors](https://www.w3schools.com/cssref/css_selectors.asp)
4. [Mozilla HTML Intro](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML)(More technical, but Mozilla is the authority on all things HTML, CSS, JavaScript) 