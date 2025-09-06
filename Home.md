<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/a9fce805-58f6-4218-b3c0-90da263a596e" />

# Adding Trailpad to OBS

1. Add a Browser source to your scene.

2. Open it's settings and enter this URL:
https://chrisdejoya.github.io/2XKO-Overlay/2XKO_Trailpad.html

<img width="637" height="169" alt="image" src="https://github.com/user-attachments/assets/360a833c-a48c-4a8f-8db2-0ad20363f08b" />

3. Set the width and height to 750 x 400 to keep things tidy. (Note: You may want to change this when you start editing layouts.)

4. Go back to your scene to edit Trailpad's size and position.

That's it!
 


# Customizing buttons
Right-click on Trailpad and click 'Interact' to start customizing.
Press Esc to reset everything back to default. (Note: You won't receive a warning message!)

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

<img width="479" height="132" alt="image" src="https://github.com/user-attachments/assets/d6b6083b-d56a-47f5-9875-01c4e2500dd5" />
<img width="332" height="196" alt="image" src="https://github.com/user-attachments/assets/ae422bb0-1337-4543-b4ac-c7def38f23cc" />
<img width="334" height="133" alt="image" src="https://github.com/user-attachments/assets/40645242-62f1-47e9-96f9-8e484190a98b" />

* .btn[data-btn="A"] { visibility: hidden }
* .btn[data-btn="B"] { visibility: hidden }
* .btn[data-btn="X"] { visibility: hidden }
* .btn[data-btn="Y"] { visibility: hidden }
* .btn[data-btn="LB"] { visibility: hidden }
* .btn[data-btn="RB"] { visibility: hidden }
* .btn[data-btn="LT"] { visibility: hidden }
* .btn[data-btn="RT"] { visibility: hidden }
* .btn[data-btn="LS"] { visibility: hidden }
* .btn[data-btn="RS"] { visibility: hidden }
* .btn[data-btn="View"] { visibility: hidden }
* .btn[data-btn="Menu"] { visibility: hidden }