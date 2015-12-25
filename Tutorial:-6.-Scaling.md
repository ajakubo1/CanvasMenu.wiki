[<< Back](https://github.com/ajakubo1/CanvasMenu/wiki/Tutorial:-5.-Menu-Animations)

[Code for this tutorial](https://github.com/ajakubo1/CanvasMenu/tree/master/samples/scale)

[Demo for this tutorial](http://trash.thedimgames.com/CanvasMenu/samples/scale/)

Consider the following example scaler, which I've written:
```javascript

var SCALER = function (config) {

    var self = this;
    this.canvas = document.getElementById(config.canvas);
    this.width = config.width;
    this.height = config.height;
    this.scale,
    this.menu = config.callback;

    this.listener_resize = function () {
        var windowWidth = window.innerWidth,
            windowHeight = window.innerHeight,
            scaleX = windowWidth / self.width,
            scaleY = windowHeight / self.height,
            left,
            top;

        self.scale = Math.min(scaleX, scaleY);
        if (self.scale === scaleX) {
            left = "0px";
            top = ((windowHeight - self.height * self.scale) / 2) + "px";
        } else {
            left = ((windowWidth - self.width * self.scale) / 2) + "px";
            top = "0px";
        }

        self.canvas.style.transformOrigin = "0 0"; //scale from top left
        self.canvas.style.transform = "scale(" + self.scale + ")";

        //self.canvas.style.transform = "scale(" + scaleX + ", " + scaleY + ")"; // uncomment this and comment out
        // previous two lines to scale x and y to fill the whole screen


        self.canvas.style.top = top;
        self.canvas.style.left = left;

        /*if (self.menu) { // uncomment this to update scale manually
            self.menu.updateScale(self.scale);
        }*/
    };

    window.addEventListener('resize', this.listener_resize);

    this.listener_resize();
};

```

Basically I've made it to listen on 'resize' event and scale canvas given in constructor. With library version 1.0.0 it wouldn't work, unfortunately :/... Canvas is resized, but button listeners are getting messy.

But - in version 1.1.0 I've managed to correct some scale issues which I've had and add some new configuration constructor. Right now, if you want to manage scale manually, you can do that by calling the following functions:
- Menu.updateScale - updates x and y
- Menu.updateScaleX - updates only x
- Menu.updateScaleY - updates only y
- Menu.isVisible - helper function which indicates if menu is visible or not (has ``init()`` been called, and ``destroy()`` not been called)

**Every menu should be scaled individually**.

There is also an alternative to scaling manually - it may be more preferable to you, if ``Menu`` itself is following screen rescaling. In that case, you need to call constructor with ``config.autorescale`` equal to ``true``.

How does this autorescale works? Basically it listens for ``resize`` event and extracts information from canvas about ``transform`` css property (to be more precise: values for x-scale and y-scale separately), and properly updates scale variables.

How would new ``Menu`` constructor work:

```javascript

var menuConfig = {
    canvas: canvas,
    width: width,
    height: height,
    animation: new MenuAnimation(),
    autorescale: true
};

```

Hope, you find it useful!