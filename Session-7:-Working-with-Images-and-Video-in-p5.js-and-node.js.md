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

Once node and npm are in place, you’re ready to begin working with images and video.