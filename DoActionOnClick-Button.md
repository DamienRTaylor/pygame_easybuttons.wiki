# _class_ DoActionOnClick(text, text_anchor_x, text_anchor_y, active_bg, inactive_bg, x_pos, y_pos, on_click_action, until_inactive)
>Button Class with all the Button functions and properties plus the following

>When pressed it will do the on_click_action and then after the time/frames given in until_inactive reset back to being unclicked

## init args
>See base button for the ones not given here

### on_click_action
 list - _format of (function , [args] ), function should not be called but pointing to the function that is meant to be called on click_

### until_inactive
float - _time in either seconds or frames until the button goes from the active state to the inactive state after the `click` function is called, the one it is is determined by which [handleButtonActiveCountdown](https://github.com/DamienRTaylor/pygame_easybuttons/wiki/Miscellaneous#handlebuttonactivecountdown) is used._

***
## Properties
*All base Button properties all all additional given init args plus*

### until_inactive_original
float - _same as until_inactive but won't change when pressed_

### prev_inactive_check
float - _time since the last check for whether the button is active was done, used for calculating the the until_inactive in `handlebuttonactivecountdown_timed()`, on a `click()` it is set to the current time_

***
## Functions
*All base Button Functions plus*

### click(self) _-> return of `on_click_action`_

if the button is inactive it will
1. set itself to active
2. add itself to the list to be handled by `handlebuttonactivecountdown`
3. set `prev_inactive_check` to the current time 
4. call `on_click_action`
5. return whatever `on_click_action` returns