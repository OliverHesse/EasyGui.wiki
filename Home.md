# Getting Started

EasyGui is a library mod that aims to make writing GUI that bit easier. <br>
Here i will document some basic things you should know when getting started

The basics
=
It all starts with the screen. if you wish you could use the default screens or abstractContainerScreens<br>
but i recomend using the easy gui versions if you are using this library since otherwise the event system will get messed up

the 2 options you have for screens are EasyGuiBaseScreen and EasyGuiContainerScreen.

to start building your gui we will first visit the constroctur<br>
``` java
 public TestScreen(Component title) {
        super(title);
        View view = new View(this,0,0);
        addView(view);
}
```
so whats going on here? well we are creating a **View** these are used to house all your elements and handles most of our scaling.<br>
these are quite nifty and you will learn about them more in a minute.

the view takes in 3 parameters:
* IEasyGuiScreen. here we are just passing the screen we are using to the view. <br>
this lets it and all its children access it for things like events
* x,y. this is the screens offset from the top left corner. be carefull since this will always scale with the minecraft GUI scale

and to make sure it actualy renders we make sure to ```addView(view)``` 

now lets add a child. i feel like adding a button in the middle of the screen

``` java
 public TestScreen(Component title) {
        //previous code

        ColorButton button = new ColorButton(this,view.getWidth()/2,view.getHeight()/2,200,40);
        button.addChild(new Label.Builder()
                .screen(this)
                .text( Component.literal("Some random text. cool right?"))
                .x(button.getWidth()/2)
                .y(button.getHeight()/2)
                .centered(true)
                .build());
        view.addChild(button);
}
```
you probably noticed we also added a label. this is just a nice wrapper around displaying text to make life a bit easier.<br>
but it is not mandatory for displaying text if it is to restrictive for you

**and boom you have your first GUI!** i know its not exciting now but its just the begining

View options
-
**there are a few things we can do with or view to make it exciting!<br>**
first we can set a custom Scale factor. this enlarges everthing in the viewport by that ammout.<br>

for example lets say we have a button positioned at x = 200,y=20 with a size of 16x16. and we set the custom scale of the view to be 2
when rendered the buttons actual position is x=400,y=40 and it will have a size of 32x32!

the other option you have is the ```useMinecraftScale```. this option just determines if your UI elements scale with the minecraft GUI scale.<br>
lets use the above example. but instead of our customScale at 2 the users GUI scale is at 2. if  ```useMinecraftScale``` is true then the cords and size<br> will become x=400,y=40 and 32x32. but if we set it to false it stays the same regardless of the scale used.

now all Elements in this mod library have a custom scale option. importantly an elements custom scale does not affect its own position. only that of its children. but it does effect its size. so for the button from before. if we instead set its own custom scale to 2 its coordinates would stay the same whilst it enlarges to 32x32.

Only views have the ```useMinecraftScale``` option. so if the view scales with it so do the children.


## Events
this will only be a short introduction. for a list of all events and what they do go [[here|https://github.com/OliverHesse/EasyGui/wiki/Events]]

the way events work here are abit differnt than you may be used to.<br>
to register for an event all you need to do is implement its interface. yep its that simple.<br>
for example i want my button to listen to the click event. so i just implement Clickable and get an onClick function to use.

``` java
public abstract class AbstractButton extends SquareRenderable implements Clickable{

    @Override
    public void onClick(double mouseX, double mouseY, int button,boolean clicked) {
        //code here
    }
}
```

there are lots of different events, but there are also a special type of event called Complex events.<br>
these are events that require other events to work

take a draggable button for example. i could just listen to the drag event by itself. but that can cause problems with maintaining state since there is no Stop Drag event

so to remedy this there is the complex event Draggable. which listens to mouseClicked. mouseReleased and Dragged.<br>
the only function you need to overide is ```onDrag()```,```isDragged()``` and ```setDragged()```.<br>
the complex event will then handle the mouse clicks for you
there are more examples but they are all coverd in Events
