### Session 0

Hi all, and welcome to the course. Before we dive into the world of web and programming, let's dip our toes into a [graphic-based introduction](https://blockly-games.appspot.com/) to some programming fundamentals.

### Resources and Tutorials

For a good general purpose introduction to JavaScript, who better than Mozilla? [Bookmark this resource](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/JavaScript_basics) for concepts and practice that we will use throughout this course.

However, even beginner Mozilla tutorials can be sometimes wordy and technical. For a very user-friendly site that explains all things web (HTML, CSS, JavaScript) AND let's you test code in the browser, you can use [w3school.com](https://www.w3schools.com/). Between these two, you have exponential lifetimes worth of knowledge base.

Yet, when you have a specific bug or problem not addressed in generalized tutorials, your best bet is [Stack Overflow]https://stackoverflow.com/). Just search Google with your specific code issue and this site is likely to come up with an answer (or 20).

### Sessions 1-3

Now we really begin. Hop over [here for sessions 1-3](https://github.com/J-Fo-S/no-business-business-cards) to learn to code in JavaScript and p5.js. We'll put these new concepts and skills towards our first project: designing our very own generative business cards.

<b>First Assignment: Modify at least 2 of my first 8 code examples. Your modifications must include:
1. Adding or changing shapes
2. Adding or changing color
3. Adding interactive motion
4. BONUS: Adding different interactivity (e.g., what can we do besides using mouseX and mouseY for interactivity?)

When you are finished, save all of your files into one folder titled "Assgnt_1_[YOUR STUDENT ID]

Your zipped folder should be structured in the following way

* Assgnt_1_XXXXXXX (folder)
    - index.html
    - sketch_01.js
    - sketch_02.js
    - libraries (folder)
        - p5.js
        - p5.dom.js
        - p5.sound.js

<b>Upload your zipped and CORRECTLY titled and organized files to [this Google Drive folder](https://drive.google.com/drive/folders/1fniJU1SAv1FYvOdbtnpNWaIvR8dg7t_Y?usp=sharing)</b>

<b>NOTE: Keep a copy of all of your own work as well - just in case. I can't be responsible if you claim you did something but it is not in the folder and you "lost" it. Save your work.</b>

<b>Tips and Resources: 
Most important is to become familiar with the [p5.js reference page](https://p5js.org/reference/). In particular, be sure that for your shape, color or other function you know:
1. How many parameters are required as a minimum, and how many parameter options there are as a maximum.
    - for example:
    ```js
    rect(x,y,w,h,[tl],[tr],[br],[bl])
    ```
    - this means the rect (a rectangle) function object requires 4 parameters (also called arguments), one for x position, y position, width and height. HOWEVER, it also can take 4 additional optional parameters for curving the 4 corners. So, <b> this function object has a minimum of 4 parameters required and a maximum of 8 - no less than 4 no more than 8 will work.</b>

2. What each parameter does and the range of values it accepts
    - for example, color values in RGB mode range from 0-255 (0 being no color, 255 being the maximum color).

3. Order of execution
    - for example, if I want a square with a red color I will set up the color before drawing the square
    ```js
    fill(255, 0, 0) //maximum red
    rect(50, 50, 50, 50) // a square
    ```

Finally, try looking elsewhere to <b>Rip, Modify and Mash!</b>: What this means is that new (and old) programmers should be resourceful and look for interesting code they can copy and modify for their own. Just be sure to <b>give credit to the original creator</b> in the comments at the top of your code.

Quality and difficulty vary, but search [codepen](https://codepen.io/search/pens?q=p5.js&limit=all&type=type-pens) for p5.js examples you can modify and reuse. 

There are great resources at some personal sites and design universities too. Check [Allison Parrish](https://creative-coding.decontextualize.com/interaction/), [Gene Kogan](http://genekogan.com/code/p5js-perlin-noise/), or [Jagracar](https://jagracar.com/p5jsSketches.php) for some inspiration AND reusable code.  
