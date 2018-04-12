### Sessions 1-3

Now we really begin. Hop over [here for sessions 1-3](https://github.com/J-Fo-S/no-business-business-cards) to learn to code in JavaScript and p5.js. <b> Go through section 1 and the first 8 code examples.

<b>First Assignment: Modify at least 2 of the first 8 code examples. Your modifications must include:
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

### Assignment: Business Cards Project 

We are now ready to take on a project - designing our own business cards. Return to the [business cards repo](https://github.com/J-Fo-S/no-business-business-cards) and go through sections II through V. See the code examples 9-12 and see what you can do to make your own designs. Focus on shape, color, position and text style and formatting. Good luck! <b>The deadline for submission is April 18th at 11:59 p.m.</b> See the assessment rubric [here](https://github.com/J-Fo-S/scu-intro-web-prog/blob/master/resources/assignments_rubric.pdf). [Upload submissions here](https://goo.gl/forms/P2eW3CEjgegD8e8h2) 

### Resources for design (intermediate to advanced)
1. [Lycee Le Corbusier](http://www.lyceelecorbusier.eu/p5js/?page_id=2861)
2. [Custom shapes and curves](https://programmingdesignsystems.com/shape/custom-shapes/index.html)

And for those of you who would like to be more sophisticated with your colors than me, [Adobe's online color organizer](https://color.adobe.com/create/color-wheel/) should be of interest.