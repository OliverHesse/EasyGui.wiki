EasyGui is a library mod that aims to make writing GUI that bit easier. <br>
Here i will document some basic things you should know when getting started

The basics
=
It all starts with the screen. if you wish you could use the default screens or abstractContainerScreens<br>
but i recomend using the easy gui versions if you are using this library since otherwise the event system will get messed up

the 2 options you have for screens are EasyGuiBaseScreen and EasyGuiContainerScreen.

to start building your gui we will first visit the constroctur<br>
```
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

### **and boom you have your first GUI!** i know its not exciting now but its just the begining

View options
-
**there are a few things we can do with or view to make it exciting!<br>**
first we can set a custom Scale factor. this enlarges everthing in the viewport by that ammout.<br>

for example lets say we have a button positioned at x = 200,y=20 with a size of 16x16. and we set the custom scale of the view to be 2
when rendered the buttons actual position is x=400,y=40 and it will have a size of 32x32!

the other option you have is the ```useMinecraftScale```. this option just determines if your UI elements scale with the minecraft GUI scale.<br>
lets use the above example. but instead of our customScale at 2 the users GUI scale is at 2. if  ```useMinecraftScale``` is true then the cords and size<br> will become x=400,y=40 and 32x32. but if we set it to false it stays the same regardless of the scale used.

now all Elements in this mod library have a custom scale option. importantly an elements custom scale does not affect its own position. only that of its children. but it does effect its size. so for the button from before. if we instead set its own custom scale to 2 its coordinates would stay the same whilst it enlarges to 32x32.



