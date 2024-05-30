## get_focused()

Check if the Pygame window is currently focused.

***Returns:***:
- `True` if the Pygame window is focused, `False` otherwise.

***Maps to***:
- `pygame.key.get_focused()`: This function checks if the Pygame window is currently focused.

## get_pressed()

Get the state of all keyboard keys.

***Returns:***:
A Lua table containing the state of all keyboard keys, where the keys are the key codes and the values are `True` if the key is pressed, `False` otherwise.

***Maps to***:
- `pygame.key.get_pressed()`: This function returns the state of all keyboard keys as a list.

## get_mods()

Get the state of modifier keys (Shift, Ctrl, Alt, etc.).

***Returns:***:
An integer representing the state of modifier keys.

***Maps to***:
- `pygame.key.get_mods()`: This function returns an integer representing the state of modifier keys.

## set_mods(mods)

Set the state of modifier keys (Shift, Ctrl, Alt, etc.).

***Parameters:***:
- `mods`: An integer representing the new state of modifier keys.

***Maps to***:
- `pygame.key.set_mods(mods)`: This function sets the state of modifier keys.

## set_repeat(delay=None, interval=None)

Set keyboard key repeat behavior.

***Parameters:***:
- `delay`: The delay in milliseconds before the first repeated key event. If `None`, the key repeat is disabled.
- `interval`: The interval in milliseconds between repeated key events.

***Maps to***:
- `pygame.key.set_repeat(delay, interval)`: This function sets the keyboard key repeat behavior.

## get_repeat()

Get the current keyboard key repeat delay and interval.

***Returns:***:
A tuple containing the delay and interval in milliseconds.

***Maps to***:
- `pygame.key.get_repeat()`: This function returns the current keyboard key repeat delay and interval.

## key_name(key, use_compat=True)

Get the name of a key given its key code.

***Parameters:***:
- `key`: The key code.
- `use_compat`: Whether to use the compatibility key names. Default is `True`.

***Returns:***:
The name of the key.

***Maps to***:
- `pygame.key.name(key, use_compat)`: This function returns the name of a key given its key code.

## key_code(name)

Get the key code of a key given its name.

***Parameters:***:
- `name`: The name of the key.

***Returns:***:
The key code of the key.

***Maps to***:
- `pygame.key.key_code(name)`: This function returns the key code of a key given its name.

## start_text_input()

Start text input mode.

***Maps to***:
- `pygame.key.start_text_input()`: This function starts text input mode.

## stop_text_input()

Stop text input mode.

***Maps to***:
- `pygame.key.stop_text_input()`: This function stops text input mode.

## set_text_input_rect(rect)

Set the rectangle where text input will be captured.

***Parameters:***:
- `rect`: A tuple or list containing the (x, y, width, height) of the rectangle.

***Maps to***:
- `pygame.key.set_text_input_rect(rect)`: This function sets the rectangle where text input will be captured.