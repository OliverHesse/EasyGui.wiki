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
        View view = new View(this.eventHolder,this,0,0);
addView(view);

}
```