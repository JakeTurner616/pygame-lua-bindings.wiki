A class for managing time-related operations.

### Methods:

### __init__()
Constructor method to initialize the Clock object.

### tick(framerate=0)
Update the clock.

#***Parameters***:
- `framerate`: Frame rate to cap.

#***Returns***:
Number of milliseconds passed since the last call.

### tick_busy_loop(framerate=0)
Update the clock using a busy loop.

#***Parameters***:
- `framerate`: Frame rate to cap.

#***Returns***:
Number of milliseconds passed since the last call.

### get_time()
Get the time used in the previous tick.

#***Returns***:
Number of milliseconds.

### get_rawtime()
Get the actual time used in the previous tick.

#***Returns***:
Number of milliseconds.

### get_fps()
Compute the clock framerate.

#***Returns***:
Frames per second.