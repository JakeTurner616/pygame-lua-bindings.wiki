## Clock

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

### Misc Utils

## initialize_pygame()

Initialize Pygame modules.

***Returns***:
None.

***Maps to***:
- `pygame.display.init()`: Initializes Pygame display module.
- `pygame.font.init()`: Initializes Pygame font module.

## delay(milliseconds)

Delay execution for a given number of milliseconds.

***Parameters***:
- `milliseconds`: The number of milliseconds to delay execution.

***Returns***:
None.

***Maps to***:
- `pygame.time.delay(milliseconds)`: Delays execution for the specified number of milliseconds.

## sleep(seconds)

Delay execution for a given number of seconds.

***Parameters***:
- `seconds`: The number of seconds to delay execution.

***Returns***:
None.

***Maps to***:
- `time.sleep(seconds)`: Delays execution for the specified number of seconds.