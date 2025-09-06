# Adding Trailpad to OBS

1. Add a Browser source to your scene.

2. Open it's settings and enter this URL:
https://chrisdejoya.github.io/2XKO-Overlay/2XKO_Trailpad.html

3. Set the width and height to 750 x 400 to keep things tidy. (Note: You may want to change this when you start editing layouts.)

4. Go back to your scene to edit Trailpad's size and position.

That's it!
 
# Customizing buttons
Right-click on Trailpad and click 'Interact' to start customizing.

### Button Labels
Edit button labels by left-clicking on the text and start typing.

### Moving Buttons
Move buttons by left or right-clicking and using the arrow keys.

### Resizing Buttons
Adjust the width and height of buttons by pressing Shift + (Arrow Key).

### Adjusting Corner Roundness
Adjust the corner roundness with the bracket keys [/].

### Resizing Text
Resize text by pressing ctrl-[ or ctrl-] while a button is active.

# Hide buttons with Custom CSS
You can add these to the Custom CSS field in Trailpad's settings to hide buttons you don't want.

* .btn[data-btn="A"] { visibility: hidden ];
* .btn[data-btn="B"] { visibility: hidden ];
* .btn[data-btn="X"] { visibility: hidden ];
* .btn[data-btn="Y"] { visibility: hidden ];
* .btn[data-btn="LB"] { visibility: hidden ];
* .btn[data-btn="RB"] { visibility: hidden ];
* .btn[data-btn="LT"] { visibility: hidden ];
* .btn[data-btn="RT"] { visibility: hidden ];
* .btn[data-btn="LS"] { visibility: hidden ];
* .btn[data-btn="RS"] { visibility: hidden ];
* .btn[data-btn="View"] { visibility: hidden ];
* .btn[data-btn="Menu"] { visibility: hidden ];