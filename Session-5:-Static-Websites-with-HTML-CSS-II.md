### Session 5

Last session we learned the basics of linking HTML and CSS files. In particular, we built from scratch the basic HTML header and body elements required to view text and images in a web browser. We then learned how to use CSS to style elements by tagging HTML elements, or using ID or class tags. Finally, we learned we could use CSS inline, internally, or externally - and that generally the latter is the best policy. 

In this session, we'll work with creating our own layout for a home page that will work with (hopefully) any browser or device. 

### Pixels vs. Proportions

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

### Flex


### Resources

[Flexbox cheatsheet](https://yoksel.github.io/flex-cheatsheet/)

[Everything to know about flexbox](https://medium.freecodecamp.org/understanding-flexbox-everything-you-need-to-know-b4013d4dc9af)

