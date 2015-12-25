[Code for this tutorial](https://github.com/ajakubo1/CanvasMenu/tree/master/samples/1)

[Demo for this tutorial](http://trash.thedimgames.com/CanvasMenu/samples/1/)

Right now, you can create the menu by constructor:

```javascript

var canvas = document.getElementById('canvas'),
    width = 800, // px
    height = 600; // px


var myMenu = new Menu({
    canvas: canvas,
    width: width,
    height: height
});

```

You have to start with that.

After that you can define buttons:

```javascript

var x = 20, // px
    y = 20, // px
    buttonWidth = 200, // px
    buttonHeight = 50, // px
    buttonText = "Test text";

var button = new Button({
    x: x,
    y: y,
    width: buttonWidth,
    height: buttonHeight,
    text: buttonText
});
```

Let's define some click handlers:

```javascript
button.clickHandler(function () {
    alert("You've clicked me!");
});

```

And append button to the main menu:

```javascript
myMenu.appendButton(button);

```

In order to activate the menu, you have to initialise it:

```javascript

myMenu.init();

```

One last thing I forgot to mention in original post - if you delete the ``Menu`` object, you need to call ``destroy()`` function.

[Next >>](https://github.com/ajakubo1/CanvasMenu/wiki/Tutorial:-2.-Two-menus-looped-together)