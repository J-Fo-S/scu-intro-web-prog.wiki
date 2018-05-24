### Working with Images and Video in p5.js and node.js

Some of you expressed interest in working with images and video during the last project. This is a very interesting area indeed, with applications ranging from pixel art to computer vision to artificial intelligence applications. But, to even load an image, video or webcam so we can work with it we will need set up the most basic of servers using node.js. We will use node.js for more later, so I won't go into heavy details on it at the moment. However, know that that running a server allows for secure remote hosting, execution, communications and access that isn't possible just through a static (no server) website. 

### Install and run node.js

Download the [node.js installer](https://nodejs.org/en/) and install it on your computer. Then open your command line terminal. On OSX, open the Terminal app, which can be found in the Applications/Utilities directory. On Windows, go to the start menu and type cmd then press enter to open a window to the command line.

You should see the command prompt indicated like this:

$ 

Any commands you need to type will follow the $ symbol. The actual command prompt will vary depending on your operating system. On Windows, it’s typically this: >. On most Unix and Linux systems, including OSX, it’s $.

When you’ve installed node.js, type this command at the command prompt to get the version of node that you’re running:

```$ node -v```

If you installed it correctly, you’ll get a version number like 0.12.7. The node installer should also install the node package manager (npm). You can check that in the same way:

```$ npm -v```

Lastly, we'll need to install http-server, which is a simple, zero-configuration server to use for local development and tessting

```$ npm install http-server -g```

Note, you may have to run ```$ sudo npm install http-server -g``` if the above doesn't install. If so, do so and enter your user/administrator password (the one for logging onto your computer)

Once node, npm and http-server are in place, you’re ready to begin working with images and video.

Run your simple server by changing to the local directory of your p5.js index.html file:
```$ cd /[YOUR LOCAL FILE ADDRESS]```

Now in the right directory address, start the server with the following: 
```$ http-server -c-1 -p 8080```

Now you can enter the following into your browser's web address bar
```http://localhost:8080/```

You should see your program running in the browser. If not, retry the above steps.

### Working with Images, Video and Camera

As much if not all of our work with computer vision will focus on camera work, we will be brief with our introduction on images and video. However, they are fairly similar with working with camera, and further resources for working with them can be found below in the credits and resources section. 

With video and camera (and generally images too) we will want to load them in the setup() function and then draw (or update) them in the draw() function. Why? Well, since setup() only runs once, video and camera will be frozen on the first frame the entire program. Like our earlier "sketches" in the canvas(), we'll need to update and continually "draw" each video and camera frame. We can do so for our webcam by the following method (see the p5.js example section and change createCapture() to createVideo() for video):

```
function setup() {
  createCanvas(640, 480);
  cap = createCapture(VIDEO);
  cap.size(640, 480);
  cap.hide();
}
function draw() {
  image(cap, 0, 0, w, h);
}
```

So what is happening here? Simply put, in the setup() function we are creating our canvas display, loading the p5.js camera DOM object (html terminology, see here) into the variable cap, giving cap the same size as our canvas, and hiding it. This last part might seem odd, but we hide it so we can then draw it in an image() function container in the draw() function, which allows the camera to update each frame also be resized by us. 
With this basic starter, you may follow along the camera sketches showing different techniques of using the camera feed. Have fun and experiment with the parameters and adding your own funcitons and variables, and make it more interactive. When ready, we can then move onto pixels.


### Working with Pixels – What's a Pixel?

The first thing we need is an understanding of just what a pixel is, and how JavaScript and p5.js work with them. A pixel is the basic storage and display unit of color and transparency in digital visualizations, which of course include our computer screen display. In 2D visuals, each pixel represents a coordinate on an XY axis. (Each coordinate can be thought of as unit size of space, a "cell", a vector or a point.. Depends on what your objective is!) We have actually already been working with pixels when drawing our shapes, for instance the line
```ellipse(20, 40, 10, 10);```
tells our p5.js sketch to draw an ellipse at pixel 20 on the x-axis and pixel 40 of the y-axis that is 10 pixels wide and 10 pixels high.
Thus, this means that when we draw our canvas
```canvas(640, 480);```
we are setting the pixel width and height for our entire visual display. This has two implications for us which are inversely correlated: resolution and computational cost.

Resolution we should be familiar with. If we buy an ultra HD television we might be given something with 3,840 x 2,160 pixels on a 55-inch screen.  That means within around 1300 square inches we have 8,294,400 pixels. That's quite a lot, and they would be so small that we couldn't see them with a magnifying glass (don't try this, doesn't sound like a healthy experiment). So we would have what we presently consider a very high definition resolution.

But what if we tried drawing our p5.js canvas at ```canvas(3,840, 2,160)``` and then try to draw hundreds of shapes with function calls and variables throughout? Everything will likely immediately freeze on your computer and you will spend minutes trying to close non-responsive problems (don't try this, also not a healthy experiment for your computer). Why? Because the computational cost, the demand and amount of computer processing, far exceeds the capabilities of our computer. At a frame rate of 60 times per second, we are asking our computer to perform millions if not billions of near simultaneous calculations, depending on what we are trying to do. 

So we have a trade-off – if we have higher resolution we often have higher computational cost. And unfortunately, p5.js and JavaScript aren't the most efficient languages, especially when we are operating on the CPU and not utilizing GPU. So we must content ourselves with more modest resolutions..

..But this doesn't mean we can't have any quality fun – quite the opposite, this is where we'll begin. For we can access and modify the contents of pixels themselves in p5.js to create interesting results from almost any pixel size and resolution.

 
### Working with Pixels in JavaScript

In digital visualization programs such as p5.js, each pixel can normally contain up to 4 values. Most often, these 4 values are for RGBA (red, green, blue, alpha). Thus, for each pixel we can specify on a range of 0-255 how much red, green, blue and alpha we want. If we only use 3 values, then we only specify RGB (alpha will be default). If we only use 2 values, we only specify greyscale and alpha, and one value is only grayscale. In fact, we've already done this before with basic drawing code such as the following:

```
fill(255, 0, 255);
ellipse(20, 40, 10, 10);
```

This code is saying draw an ellipse and color each pixel purple (fuchsia to be more specific). No alpha value is given, so by default it will not be transparent. This simple code then colors the 80 pixels of our ellipse purple.

Nice to know, but thinking about it this way really comes in handy when working with video and camera pixels. Run the following program to have a look and think of how it works [INSERT LINK].

Neat, so we have a grid of rectangles that are filling in with the color of the camera stream. And what happens if you comment out the image() function like so?

```// image(cap, 0, 0, w, h);```

The camera stream is no longer shown, but we can still make out the footage through the colors shown through the rectangles. In effect, we are lowering the resolution greatly (downsampling), but the effect is, in my eyes anyways, quite appealing. 

But how is this actually happening, let's look at a section of the code and the sneaky trick JavaScript uses in order to process pixel values faster.

```
cap.loadPixels(); // loads the pixels to get the color attributes of each XY position
  for (var y = 0; y < h; y += 20) {
    for (var x = 0; x < w; x += 20) {
      var pixVals = ((y*w)+x)*4; 
      fill(cap.pixels[pixVals], cap.pixels[pixVals+1], cap.pixels[pixVals+2]);  
      rect(x, y, 15, 15);
    }
 }
```

In the two for loops, notice that we increment x and y by 20 pixels each loop. This is our step size between each rect() we draw. Then look at var pixVals - this is the secret. What is this odd ((y*w)+x)*4 calculation for? 

Though each pixel can hold up to four values, JavaScript stores each of these four values in a separate array. It is faster to process this way for the computer – but let's see if we can process it too by doing the math for the first 2 pixels.

The first pixel in our canvas is at coordinates (0, 0). We would reasonably imagine (0, 0) to store its pixel's 4 RGBA values in one location, but they are actually stored separately in four locations: R is in pixel[0], G is in pixel[1], B is in pixel[2], A is in pixel[3].

Thankfully, the equation in var pixVals will do the math for us for higher values, but let's do the next coordinate (20, 0) to be sure we understand. (Recall our step size of 20!)

For ```var pixVal = ((y*w)+x)*4```, we have:
((0*640)+20)*4 = 80 

So the R value of coordinate (20, 0) is pixel[80], G is pixel[81], B is pixel[82], A is pixel[83]. Of course we don't want to write this by hand, so we run the for loops and specify using var pixVal
```fill(cap.pixels[pixVals], cap.pixels[pixVals+1], cap.pixels[pixVals+2]);```
where pixVals equals R, pixVals+1 equals G, pixVals+2 equals B (and alpha is left default).
Now we can draw all kinds of shapes, geometries and colors using our camera pixels as the source – experiment!

### Computer Vision with clmntrackr.js

We have one more technology to add to our took kit – 'computer vision'. Computer vision is a term that actually refers to a large and quickly growing field of using cameras (or other visual sensors) and computers to recognize, track and act on specific elements or features. It's very prevalent in society, technology and economy, and can be seen everywhere from facial scanning systems common at workplaces to popular image-altering apps to the latest developments in AI (self-driving cars, for example). 

The field and technologies are advanced, and we will begin some basic experiments with a JavaScript computer vision library called clmntrackr.js. What this library does is fit facial models to faces in cameras or videos. Basically, the facial model contains pixel data normally found in the human face, i.e. the eyes, nose, mouth and facial outline. This model is then applied to a camera feed or video, and when something with similar pixel data appears – like a human face – the facial model is applied to the image. Let's have a look some examples of it in action.

Besides being interesting to look at, what is so useful about this method of computer vision? For starters, it gives us pixel coordinates for up to 60 different locations on the face. Check out some of the example p5.js programs we made with using this data, such as detecting emotions and skin tones, and think of how you would like to use this data for your own purposes!

(NOTE: For more technical information on this library and its techniques, see here).

### Assignment 3

Take any template code of mine or online examples you find interesting, and manipulate the pixels of images, video or cam feed in an unique way. If you use an example online, be sure to credit the source and include it so I can check that you modified it and did not simply copy it.

**Due 5/24 @ 11:59 P.M. (23:59)**
