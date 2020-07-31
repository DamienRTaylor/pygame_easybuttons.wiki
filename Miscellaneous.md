## Anchor options
All of the following are constants, precced all of them with Anchor, e.g Anchor.CENTER, Anchor.LEFT

They are used for the anchor_x and anchor_y arguments when creating a button

### CENTER

Can be used for either the x or y anchor, puts the center of the text to the middle of the axis

### LEFT

Only used on the x axis anchor, places the left of the text at the left end of the button

### RIGHT

Only used on the x axis anchor, places the right of the text at the right end of the button

### TOP

Only used on the y axis anchor, places the top of the text at the top end of the button

### BOTTOM

Only used on the y axis anchor, places the bottom of the text at the bottom end of the button


***

## Direction
All of the following are constants use then with a Direction. precceding them like with the above Anchor (e.g Direction.LEFT_TO_RIGHT)

Used when creating a slider to specify the direction of the slider (i.e left to right would have the lowest value at the left and the highest at the right)

### LEFT_TO_RIGHT
 Slider icon movement locked to the x axis
 
 slider bg should be bigger than the slider icon in width


### RIGHT_TO_LEFT
 Slider icon movement locked to the x axis
 
 slider bg should be bigger than the slider icon in width

### TOP_TO_BOTTOM
 Slider icon movement locked to the y axis
 
 slider bg should be bigger than the slider icon in height

### BOTTOM_TO_TOP
 Slider icon movement locked to the y axis
 
 slider bg should be bigger than the slider icon in height

***
## handleButtonActiveCountdown
This function handles the active state timer of DoActionOnClick buttons.

Call **One or the other** at the start of the main game loop, for example

```
clock = pygame.time.Clock()
running = True
while running
    clock.tick(60)
    handleButtonActiveCountdown_frames()
    for event in pygame.event.get():
        #code continues here
```

### handleButtonActiveCountdown_timed() _-> None_
Uses the time for the countdown.

Use this one for frame unlocked games.

> NOTE: only takes the time once for all of the buttons before it countsdown on the first button

### handleButtonActiveCountdown_frames() _-> None_
Uses frames for the count down

Only use in frame capped games.

***