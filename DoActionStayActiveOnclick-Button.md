# _class_ DoActionStayActiveOnClick(text, text_anchor_x, text_anchor_y, active_bg, inactive_bg, x_pos, y_pos, on_click_to_active_action, on_click_to_inactive_action)
>Button Class with all the Button functions and properties plus the following

>When pressed it will do the on_click_action and then after the time/frames given in until_inactive reset back to being unclicked

## init args
>See base button for the ones not given here

### on_click_to_active_action
 list - _format of (function , [args] ), function should not be called but pointing to the function that is meant to be called on click when the button is inactive (the click will turn the button to active)_


### on_click_to_inactive_action
 list - _format of (function , [args] ), function should not be called but pointing to the function that is meant to be called on click when the button is active (the click will turn the button to inactive)_

***
## Properties
*All base Button properties all all additional given init args*

***
## Functions
*All base Button Functions plus*

### click(self) _-> return of `on_click_to_blank_action`_

if the button is going to inactive (active before the click) it will
1. set itself to inactive
2: call on_click_to_inactive_action function

if the button is going to active (inactive before the click) it will
1. set itself to active
2: call on_click_to_active_action function

finally it will return whatever the return of the called function is