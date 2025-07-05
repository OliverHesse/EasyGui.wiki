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
# Complex Properties
## Textures
```json
"{texture_key}":{
   "file" : "{mod_id}:{path}",
   "texture_width" : 0,
   "texture_height" : 0,
   "width" : 0,
   "height" : 0,
   "u" : 0,
   "v" : 0,
}
```
|Property        | type   | default          | explanation |
|----------------|--------|------------------|-------------|
| file           | string | null             | resource location of the texture |
| texture_width  | int    | null             | the width of the texture |
| texture_height | int    | null             | the height of the texture |
| width          | int    | {texture_width}  | the subsection width of the texture|
| height         | int    | {texture_height} | the subsection height of the texture|
| u              | int    | 0                | x offset from top left for subsection |
| v              | int    | 0                | y offset from top left for subsection |

## Rotation
```json
"rotation":{
   "x" : 0,
   "y" : 0,
   "z" : 0
}
```

|Property | type | default | explanation |
|---------|------|---------|-------------|
|x        | int  | 0       | x rotation. can use variables and expressions |
|y        | int  | 0       | Y rotation. can use variables and expressions |
|z        | int  | 0       | z rotation. can use variables and expressions |


## Text
```json
"rotation":{
   "type" : "literal",
   "data" :"{mod_id}:{file_path}"
}
```

|Property | type    | default  | explanation |
|---------|---------|----------|-------------|
|type     | string  | required | the type of component this is. 1 of 3. literal,key,key_bind |
|data     | string  | required | either the string literal or the path|


# Elements
here i will go over all the properties and actions available for each element

## Base Renderable
these properties and actions are available to any element the extends Base Renderable  and has their Deserializer extend Base Renderable Deserializer

### Properties
|Property    | type    | default |explenation|
|------------|---------|---------|------------|
|width       | int     | 0       | the elements width. can use variables and expressions|
|height      | int     | 0       | the elements height. can use variables and expressions|
|x           | int     | 0       | the elements x position relative to its parent. can use variables and expressions|
|y           | int     | 0       | the elements y position relative to is parent. can use variables and expressions|
|cull        | boolean | false   | if true culls child elemnts outside of its border|
|visible     | boolean | true    | if true visible if false not |
|active      | boolean | true    | if false cannot listen to events or be rendered |
|cull_border | int     | 0       | adds padding around the cull region as to not accidentaly cull borders |
|scale       | double  | 1       | a scale factor seperate from minecraft scaling.<br>applies to width/height + child position + child width/heigh but not own postition |
|use_scale   | boolean | true    | if true uses its own custom scale. if false it does not |
|sticky      | boolean | false   | if true this element maintains its position in the view even after a window resize.<br> do not use on elements that are not a direct child of a view |
|id          | string  | null    | a unique identifier for this element|
|class       | string  | null    | the classes of this element seperated by spaces |
### Complex Properties
- [Rotation](#rotation)
### Actions

| Action           | Explanation                                      |
|------------------|--------------------------------------------------|
| on_tick          | runs function every tick                         |
| on_resize        | runs function when screen is resized             |
| on_scale_changed | runs function when minecraft gui scale is changed|

## Square Renderable
these properties and actions are available to any element the extends Square renderable and has their Deserializer extend square renderable Deserializer

### Extends
- Base Renderable


### Actions
| Action   | Explanation                                        |
|----------|----------------------------------------------------|
| on_hover | runs whenever this element is hovered by the mouse |

## View
these properties and actions are available to any element the extends View and has their Deserializer extend View Deserializer

### Extends
- Base Renderable

### Usage
```json
{
   "type":"easy_gui:view"
}
```

### Properties
|Property              | type    | default |explenation                                           |
|----------------------|---------|---------|------------------------------------------------------|
|use_minecraft_scaling | boolean | false   | if true uses minecraft scaling. otherwise disable it |

## Panel and Draggable Panel
these properties and actions are available to any element the extends Panel and has their Deserializer extend Panel Deserializer


### Usage
```json
{
   "type":"easy_gui:panel"
}
```
or

```json
{
   "type":"easy_gui:draggable_panel"
}
```

### Properties
|Property         | type | default  | explanation |
|-----------------|------|----------|-------------|
|background_color | int  | -7631989 | the background color represented as an rgba int|
|border_color     | int  | -3750202 | the border color represented as an rgba int|
|border_width     | int  | 2        | the border width in pixels |

## Abstract Scroll Box and Dynamic Scroll Box
these properties and actions are available to any element the extends Abstract Scroll Box and has their Deserializer extend Abstract Scroll Box Deserializer

### Usage
```json
{
   "type":"easy_gui:dynamic_scroll_box"
}
```

### Extends
- Square Renderable
- Base Renderable

### Properties
|Property         | type    | default   | explanation |
|-----------------|---------|-----------|-------------|
|background_color | int     | -16777216 | the background color represented as an rgba int|
|border_color     | int     | -8026747  | the border color represented as an rgba int|
|border_width     | int     | 1         | the border width in pixels |
|border_visible   | boolean | true      | if false border is not visible|
|scroll_bar_color | int     | -8026747  | the scroll bar color represented as an rgba int|
|scroll_bar_width | int     | 2         | the scroll bar width in pixels |
|cull             | boolean | true      | same property differnt default |

### Actions

| Action           | Explanation                                      |
|------------------|--------------------------------------------------|
| on_click         | runs function every mouse click                  |
| on_click_release | runs function when mouse is released             |
| on_scroll        | runs function when mouse is scrolled             |

## Fixed Sized Scroll Box
these properties and actions are available to any element the extends Fixed Sized Scroll Box and has their Deserializer extend Fixed Sized Scroll Box Deserializer

### Usage
```json
{
   "type":"easy_gui:fixed_sized_scroll_box"
}
```

### Extends
- Abstract Scroll Box
- Square Renderable
- Base Renderable

### Properties
|Property         | type    | default | explanation |
|-----------------|---------|---------|-------------|
|scroll_height    | double  | 0       | the y scroll limit|
|scroll_width     | double  | 0       | the x scroll limit|

## Abstract Button
these properties and actions are available to any element the extends Abstract Button and has their Deserializer extend Abstract Button Deserializer
### Extends
- Square Renderable
- Base Renderable

### Properties
|Property   | type | default | explanation |
|-----------|------|---------|-------------|
|press_time | int  | 10      | the time in ticks the button remains pressed |

### Actions 
| Action           | Explanation                                      |
|------------------|--------------------------------------------------|
| on_click         | runs function every mouse click                  |

## Color Button
these properties and actions are available to any element the extends Color Button and has their Deserializer extend Color Button Deserializer

### Usage
```json
{
   "type":"easy_gui:color_button"
}
```
### Extends
- Abstract Button
- Square Renderable
- Base Renderable
### Properties
|Property      | type | default  | explanation |
|--------------|------|----------|-------------|
|default_color | int  | -6118750 | the default color of the button |
|hovered_color | int  | -4013374 | the color when the mouse is hovered over it |
|pressed_color | int  | -7829368 | the color of the button when pressed |
|focused_color | int  | -6118750 | the color of the button when focused |

## Texture Button

these properties and actions are available to any element the extends Texture Button and has their Deserializer extend Texture Button Deserializer

### Usage
```json
{
   "type":"easy_gui:texture_button"
}
```
### Extends
- Abstract Button
- Square Renderable
- Base Renderable

### Properties
|Property        | type    | default           | explanation |
|----------------|---------|-------------------|-------------|
|default_texture | texture | null              | the resource location of the texture
|hovered_texture | texture | null              | the resource location of the texture
|pressed_texture | texture | null              | the resource location of the texture
|focused_texture | texture | {default_texture} | the resource location of the texture

### Complex Properties

- [Textures](#textures)
## Toggle Button

these properties and actions are available to any element the extends Toggle Button and has their Deserializer extend Toggle Button Deserializer

### Usage
```json
{
   "type":"easy_gui:toggle_button"
}
```
### Extends
- Abstract Button
- Square Renderable
- Base Renderable

### Properties
|Property           | type    | default           | explanation |
|-------------------|---------|-------------------|-------------|
|background_texture | texture | in_build_texture  | the background texture
|on_texture         | texture | in_build_texture  | the texture when state is true
|off_texture        | texture | in_build_texture  | the texture when state is false

### Complex Properties

- [Textures](#textures)

## Combo Box 
these properties and actions are available to any element the extends Combo Box and has their Deserializer extend Combo Box Deserializer

### Usage
```json
{
   "type":"easy_gui:combo_box"
}
```
### Extends
- Square Renderable
- Base Renderable

### Properties
|Property         | type        | default   | explanation |
|-----------------|-------------|-----------|-------------|
|background_color | int         | -1        | the background color represented as an rgba int|
|border_color     | int         | -16777216 | the border color represented as an rgba int|
|border_width     | int         | 1         | the border width in pixels |
|text_color       | int         | -16777216 | text color as an rgba int |
|hovered_color    | int         | -6250336  | the color of the hovered entry |
|default_entry    | int         | 0         | the index of the default entry. 0 indexed |
| entries         | string list |           | a string list of entries

### Actions
| Action           | Explanation                                      |
|------------------|--------------------------------------------------|
| on_click         | runs function every mouse click                  |
| on_value_changed | runs function when the selected value changes    |


## Text Box
these properties and actions are available to any element the extends Text Box and has their Deserializer extend Text Box Deserializer

### Usage
```json
{
   "type":"easy_gui:text_box"
}
```
### Extends
- Square Renderable
- Base Renderable

### Properties
|Property              | type        | default   | explanation |
|----------------------|-------------|-----------|-------------|
|hint                  | string      | ""        |the text displayed when textbox is unfocused
|text_color            | int         | 14737632  | text color as an rgba int
| unfocused_text_color | int         | 7368816   | text color as rgba int when text box is unfocused

### Actions
| Action           | Explanation                                      |
|------------------|--------------------------------------------------|
| on_click         | runs function every mouse click                  |
| on_value_changed | runs function when the text value changes        |
| on_click_release | runs function when mouse is released             |
| on_mouse_drag    | runs function when mouse is dragged              |
| on_char_typed    | runs function when character is typed            |
| on_key_pressed   | runs function when a key is pressed              |


## Multi Line Text Box
these properties and actions are available to any element the extends Multi Line Text Box and has their Deserializer extend Multi Line Text Box Deserializer

### Usage
```json
{
   "type":"easy_gui:multi_line_text_box"
}
```
### Extends
- Square Renderable
- Base Renderable

### Properties
|Property              | type        | default   | explanation |
|----------------------|-------------|-----------|-------------|
|text_color            | int         | 14737632  | text color as an rgba int
| unfocused_text_color | int         | 7368816   | text color as rgba int when text box is unfocused
|background_color      | int         | -16777216 | the background color represented as an rgba int|
|border_color          | int         | -1        | the border color represented as an rgba int|
|border_width          | int         | 1         | the border width in pixels |
|border_visible        | boolean     | true      | if false border is not displayed

### Actions
| Action           | Explanation                                      |
|------------------|--------------------------------------------------|
| on_click         | runs function every mouse click                  |
| on_value_changed | runs function when the text value changes        |
| on_mouse_drag    | runs function when mouse is dragged              |
| on_char_typed    | runs function when character is typed            |
| on_key_pressed   | runs function when a key is pressed              |

## Image
these properties and actions are available to any element the extends Image and has their Deserializer extend Image Deserializer


### Usage
```json
{
   "type":"easy_gui:image"
}
```

### Extends
- Base Renderable

### Properties
does not have a width or height property. that is set through the texture width and height

### Complex Properties

- [Textures](#textures)



## Label
these properties and actions are available to any element the extends Label and has their Deserializer extend Label Deserializer


### Usage
```json
{
   "type":"easy_gui:label"
}
```

### Extends
- Base Renderable


### Properties

does not have a width or height property. that is set through background/progress texture(bigger of the 2)

|Property              | type        | default   | explanation |
|----------------------|-------------|-----------|-------------|
|text                  | text        | null      | the text to be displayed|
|text_color            | int         | -16777216 | the color of the text in rgba int
|centered              | boolean     | false     | if true the string is rendered from its center rather than top left.(only applys to rendered text)

### Complex Properties

- [Text](#text)

## Progress Bar
these properties and actions are available to any element the extends Progress Barand has their Deserializer extend Progress Bar Deserializer

### Usage
```json
{
   "type":"easy_gui:progress_bar"
}
```

### Extends
- Base Renderable


### Properties

does not have a width or height property. that is set through background/progress texture(bigger of the 2)

|Property              | type        | default   | explanation |
|----------------------|-------------|-----------|-------------|
|background_texture    | texture     | null      |the background of the progress bar|
|progress_texture      | texture     | required  |the texture of the bar
|is_vertical           | boolean     | false     | is the progress done down/up or left/right
### Complex Properties

- [Textures](#textures)
