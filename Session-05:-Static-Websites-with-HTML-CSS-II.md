### Session 5

Last session we learned the basics of linking HTML and CSS files. In particular, we built from scratch the basic HTML header and body elements required to view text and images in a web browser. We then learned how to use CSS to style elements by tagging HTML elements, or using ID or class tags. Finally, we learned we could use CSS inline, internally, or externally - and that generally the latter is the best policy. 

In this session, we'll work with creating our own layout for a home page that will work with (hopefully) any browser or device. 

### Pixels vs. Proportions and Percentages

We touched on the importance of using proportions when we were designing in p5.js. The same logic applies here, except instead of employing ratios (HTML and CSS can't compute these), we will use <b>percentages</b>. In principle, percentages should guarantee that our elements, whether they be text, graphics or images, fit into a browser display of any dimension. Of course, it often isn't quite as easy as this, but we will discuss further requirements later.

### Basic Layout

For now, go to the template code for session 5 titled <b>basic-layout</b>. The file structure should show

* basic-layout (folder)
    - index.html
    - css (folder)
        - appstyle.css
    - html (folder)
        - about.html

Open the ```index.html``` file in your browser. You should see a very basic layout with one image inside a black container taking up about 2/3 of the screen space towards the right, and a simple header and link on the 1/3 screen space on the left. Click the link to ```About Me``` and you are brought to another page with the same simple layout, but no image.

Open then entire ```basic-layout``` folder in your Sublime 3 text editor, and view both the ```index.html``` and ```appstyle.css``` files. In the ```index.html``` file, note the ```elements``` and the ```id``` and ```class``` assignments each have. In the ```appstyle.css``` file, note the properties of each ```id``` and ```class```. Certainly, you will not understand everything, but many of the terms - such as margin, height, width, etc. - should be familiar. 

Experiment for a few minutes with familiar (or unfamiliar) properties by changing their values. Are the results what you expected?

### HTML Elements

HTML has an extensive list of elements available for the structure and content display of webpages. The template code provided for this session features some of the most common (and a few required) examples, such as ```<!DOCTYPE>, <html>, <head>, <body>, <div>, <article>, <img>, <a>, <nav>```. To learn more about these and other HTML Element, [use this reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element) 

### Parent and Child Elements

We will learn 2 more important concepts in this session, the first of which is elements being either <b>parent</b> or <b>child</b>. The concept is fairly simple: In ```html``` an element is a parent if it contains other elements inside of it, and an element is a child if it is inside of a parent element (called container). For example:

```
        <div id="main">
            <article>
                <img id = "image-main" src="https://media.wired.com/photos/593265a14dc9b45ccec5da2b/master/w_1200,c_limit/10_watering-can.jpg" alt="wired.com">
            </article>

            <nav class = "font">
                <h1 class="header">Me</h1>
                <a href="html/about.html">About Me</br></a>
                </br>
                </br> 
            </nav>
        </div>
```

In this block of html, the ```div``` element, or container, is parent of all other elements. The reason this is important is that we can either have child elements <b>inherit</b> properties of the parent container, or not. Whether to do so or not depends on one's objectives, but note that if an element, class or id is not behaving the way you expected, it could have something to do with inheritance.

### Flexbox

The other important concept - more of a method actually - is the use of ```flexbox```. What flexbox allows us to do is to treat HTML elements like a grid, and arrange their layout as rows or columns (e.g. horizontally or vertically). We can apply this same method to classes and ids that span across elements as well. For example, let's say we have 2 HTML elements with the same id: a navigation bar for site links and an article section for the main text and images. Perhaps we want the elements arranged as columns side by side, with the navigation bar on the left and the article section on the right. Also, we would like the article section to be larger than the navigation bar, since it is the main focus of the page. We can accomplish this with HTML, CSS and flexbox like so:

```
<body>
        <div id="main">
            <article>
                <img id = "image-main" src="https://media.wired.com/photos/593265a14dc9b45ccec5da2b/master/w_1200,c_limit/10_watering-can.jpg" alt="wired.com">
            </article>

            <nav class = "font">
                <h1 class="header">Me</h1>
                <a href="html/about.html">About Me</br></a>
                </br>
                </br> 
            </nav>
        </div>
    </body>
```
```
#main {
 min-height: 98%;
 max-height: 98%;
 margin: 0px;
 padding: 0px;
 display: flex;
 flex-flow: row;
 opacity: 0.75; 
 }

#main > nav {
 margin: 2%;
 padding: 2%;
 border: 10px solid #ffffff;
 border-radius: 5%;
 background: #fff;
 flex: 1 1 0;
 order: 1;
 }

#main > article {
 margin: 2%;
 padding: 2%;
 border: 1px solid #cccc33;
 background: #000;
 border-radius: 5%;
 flex: 3 1 0;
 order: 2;
 overflow: scroll;
 }
```

There is a lot to digest here, so let's focus only on the particular HTML and CSS properties that we need to. For HTML, notice that we have a ```<div>``` parent element with ```id=main``` that contains our ```<article>``` and ```<nav>``` child elements. In the CSS, the ```#main > nav``` and ```#main > article``` means to select all nav and article elements that belong to the parent id of #main. ```display: flex``` and ```flex-flow: row``` means we want to organize these elements in a row. In ```#main > nav``` and ```#main > article```, ```flex: 1 1 0``` and ```flex: 3 1 0``` means to first size our elements proportionally by 1/3, second shrink automatically, and third automatically fill the available screen space.

Okay, while this may seem confusing at first, try to change some of the numbers for these CSS properties to visualize the results. Also, there are excellent resources for CSS Flexbox below - be sure to try them. 

### Attendance Question - [Complete This Form](https://goo.gl/forms/QGCJhvDkvu1kNoJ03)

### Assignment

For your web layout assignment, you must do the following with the basic layout template (or start an entirely new one):
1. Change the layout arrangement of the html files
2. Add one more HTML element to the #main id
3. Change the image
4. Add one more html page (either for your CV or portfolio - or perhaps a blog, etc.)
5. Change the color scheme
6. Change the fonts
7. Add information for your home site, about and CV/portfolio/etc. pages

### Resources

[Flexbox cheatsheet](https://yoksel.github.io/flex-cheatsheet/)

[Everything to know about flexbox](https://medium.freecodecamp.org/understanding-flexbox-everything-you-need-to-know-b4013d4dc9af)

