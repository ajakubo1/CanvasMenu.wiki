[<< Back](https://github.com/ajakubo1/CanvasMenu/wiki/Tutorial:-1.-Getting-started)

[Code for this tutorial](https://github.com/ajakubo1/CanvasMenu/tree/master/samples/2)

[Demo for this tutorial](http://trash.thedimgames.com/CanvasMenu/samples/2/)

At first we need to define those menus and setup the whole environment:

```javascript
var canvas = document.getElementById('canvas'),
    width = 800, // px
    height = 600; // px


var menuConfig = {
    canvas: canvas,
    width: width,
    height: height
};

var mainMenu = new Menu(menuConfig),
    optionsMenu = new Menu(menuConfig);

var buttonWidth = 400, // px
    buttonHeight = 50; // px

```

Define buttons used in ``mainMenu``:

```javascript

var newGameButton = new Button({
    x: 200,
    y: 280,
    width: buttonWidth,
    height: buttonHeight,
    text: "New Game"
});
//That's what we'll be looping
var optionsButton = new Button({
    x: 200,
    y: 280 + buttonHeight + 10,
    width: buttonWidth,
    height: buttonHeight,
    text: "Options"
});
var exitButton = new Button({
    x: 200,
    y: 280 + 2 * (buttonHeight + 10),
    width: buttonWidth,
    height: buttonHeight,
    text: "Exit"
});

```

Define buttons used in ``optionsMenu``:

```javascript

var infoButton = new Button({
    x: 200,
    y: 280,
    width: buttonWidth,
    height: buttonHeight,
    text: "Information"
});
var mainMenuButton = new Button({
    x: 200,
    y: 280 + 2 * (buttonHeight + 10),
    width: buttonWidth,
    height: buttonHeight,
    text: "<- Back"
});

```

Now it's time to make the loop:

```javascript

optionsButton.clickHandler(optionsMenu);
mainMenuButton.clickHandler(mainMenu);

```

As you may have noticed, instead of defining a function, you can put a ``Menu`` object into the ``clickHandler``. 
Don't worry about it. My code will deal with it :).

At the end we have to add previously defined buttons into the menus and init the ``mainMenu`` object:

```javascript
mainMenu.appendButton(newGameButton);
mainMenu.appendButton(optionsButton);
mainMenu.appendButton(exitButton);

optionsMenu.appendButton(infoButton);
optionsMenu.appendButton(mainMenuButton);

mainMenu.init();
```

So basically, when you're in ``mainMenu``, by clicking ``optionsButton`` you activate the ``optionsMenu`` (All of the 
animations for ``mainMenu`` are then suspended). When you're in ``optionsMenu`` and click '<- Back' button, you 
activate the ``mainMenu``.

You can loop more menus like that!

[Next >>](https://github.com/ajakubo1/CanvasMenu/wiki/Tutorial:-3.-Customize-buttons)