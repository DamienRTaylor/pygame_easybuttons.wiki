
# _class_ Button(text, text_anchor_x, text_anchor_y, active_bg, inactive_bg, x_pos, y_pos)
>Base button class not called on its own but can be used as a base for any custom button classes you wish to make.All button classes have the following functions and properties

## init args
 **text :**  pygame.Surface - _The rendered text the button will display_ 
 
 **text_anchor_x :** int - _Use one of the Anchor constants, the part of the button the text is displayed from in the x axis_

 **text_anchor_y :** int - _Use one of the Anchor constants, the part of the button the text is displayed from in the y axis_

 **active_bg :** pygame.Surface - _Image to be shown when the button is pressed down. Obviously it should be the same size as inactive_bg_
 
 **inactive_bg :** pygame.Surface - _Image to be shown when the button isn't pressed down._

 **x_pos :** int - _pixel position of the left of the button. Uses the same system as pygame._

 **y_pos :** int - _pixel position of the top of the button. Uses the same system as pygame._
***
## Properties
**All given arguments except for `text_anchor_x` and `text_anchor_y`**

**is_active :** boolean - _wheather the button is pressed down_

**text_offset_x :** int - _pixel offset from the left of the button for where the text begins_

**text_offset_y :** int - _pixel offset from the top of the button for where the text height ends_

***
## Functions
### draw(surface) _-> None_
> blits the button to the given surface, the top left will be (x_pos,y_pos)

**surface :** pygame.Surface - _The surface to display the button on_



### isPosOverButton(pos) _-> boolean_
> checks a given pos (x,y) to see if it is within the button, returns `True` if so, else `False`. 

**pos :** list of ints - _the co-ordinates to check_

### changePos(new_x_pos = None, new_y_pos = None) _-> None_
>changes the top left position of the button, one or both arguments can be given and only given axis will change

**new_x_pos :** int or None - _If given the new left position of the button_

**new_y_pos :** int or None - _If given the new top position of the button_

### setOffsetFromAnchorMode(axis, anchor_type) _-> int_
>returns the text_offset of the given axis based the given anchor_type

**axis :** - str - _Either 'x' or 'y' to represent the given axis_

**anchor_type :** int - _One of the Anchor constants, defines where the offset will cause the text to end up_
