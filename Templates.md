# Introduction

Templates allow you to create entire UI from a single json file. while there are some limitations these can be mitigated using actions.

to start with we need to know how to define elements.
here is an example for creating a view
```json
{
   "type":"easy_gui:view"
}
```

this is the simplest an element can get.

to construct a ui we need too put the view elements in a root view list
```json
{
   "views":[
      {
         "type":"easy_gui:view"
         "id":"view1"
      },

      {
         "type":"easy_gui:view"
         "id":"view2"
      }
   ]
}
```
here we have defined a ui that includes 2 views.

now to use this view in an actualy screen we just need to feed it into our builder
```java
EasyGuiBuilder builder = new EasyGuiBuilder(ResourceLocation.fromNamespaceAndPath("{mod_id}","{file_location}"));

try{
     System.out.println("trying to build");
     builder.build(this);
}catch (Exception e){
     System.out.println(e);
}
```

now this UI is quite empty. lets add a button. to do this we need to create a button in the views child property
```json
{
  "views": [
    {
      "type": "easy_gui:view",
      "id": "view1",
      "children": [
        {
          "type": "easy_gui:color_button",
          "width": 100,
          "height": 20
        }
      ]
    },

      {
         "type":"easy_gui:view"
         "id":"view2"
      }
   ]
}
```

boom now we have a button!

but i want it positioned in the center of the screen. and we can do that using Variables!

```json
{
    "type": "easy_gui:color_button",
    "width": 100,
    "height": 20,
    "x":"parent.scaledWidth/2-scaledWidth/2",
    "y":"parent.scaledHeight/2-scaledHeight/2"
}
```
this creates a button positioned at the center of the screen!
here are the available variables

| Variable | usage |
| ------------- | ------------- |
| parent  | gets the parent element  |
| width  | gets the width of this element  |
| height| gets the height of this element  |
| scaledWidth | gets the width of this element but includes scaled<br> should only be used to position elements in a view not an element within another  |
| height |gets the height of this element but includes scaled<br> should only be used to position elements in a view not an element within another  |

and these are the operations available to you
| Operation syntax | operator | 
| ---------|---------|
|+|plus|
|-|minus|
|/|divide|
|*|multiply|
|^|raise to the power|
|()|brackets|


and with that we created a centered button in a view. but now we have another problem. the button does nothing...

so lets make it do something!

do give functionality to elements we have to use actions. elements have predefined actions you can assign a function too  like this

```json
{
  "type": "easy_gui:color_button",
  "{action_name}":{
    "function": "{mod_id}:{function_name}",
    "args": [
      "..."
    ]
  }
}
```
|key|explanation|
|-----|-----|
| {action_name} | the name of the action. Things like on_click or on_tick  |
| "function" | the function that should be executed. these are predefined and held in a registry.<br> you can add your own  |
| args | allows you to pass bonus arguments to the function other than the event args.<br> example : i have an action that changes active view. to do this i need the target view id.<br> this is not included in the on_click args so i add it to "args"|

for our button i want to change my active view when i press it. so to do that i will use the change_view function in the on_click action
```json
{
  "type": "easy_gui:color_button",
  "on_click":{
    "function": "easy_gui:change_view",
    "args": [
      "view2"
    ]
  }
}
```

and voila it now changes our active view!
there are alot of actions and functions available to you. and you can find more information on each in the elements respective entry and in the [[Actions|https://github.com/OliverHesse/EasyGui/wiki/Actions]] article

here is the full example

```json
{
  "views": [
    {
      "type": "easy_gui:view",
      "id": "view1",
      "children": [
        {
          "type": "easy_gui:color_button",
          "width": 100,
          "height": 20,
          "on_click":{
              "function": "easy_gui:change_view",
              "args": [
                 "view2"
              ]
          }
        }
      ]
    },

      {
         "type":"easy_gui:view"
         "id":"view2"
      }
   ]
}
```