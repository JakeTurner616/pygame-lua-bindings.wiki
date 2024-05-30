## clamp(value, min_val, max_val)

Clamps a numeric value so that it's no lower than min_val, and no higher than max_val.

***Parameters***:
- `value`: The value to clamp.
- `min_val`: The minimum value.
- `max_val`: The maximum value.

***Returns***:
The clamped value.

***Maps to***:
- `max`: This function is used to find the maximum value between two numbers.
- `min`: This function is used to find the minimum value between two numbers.

## lerp(a, b, weight)

Linearly interpolates between a and b by weight.

***Parameters***:
- `a`: The start value.
- `b`: The end value.
- `weight`: The weight of interpolation.

***Returns***:
The interpolated value.

***Maps to***:
- Arithmetic operations: This function performs arithmetic operations to calculate the linear interpolation.

## Vector2(x, y=None)

Create a 2D vector.

***Parameters***:
- `x`: The x component of the vector.
- `y`: The y component of the vector (optional).

***Returns***:
A 2D vector object.

***Maps to***:
- `pygame.math.Vector2`: This function creates a 2D vector.

## Vector3(x, y, z)

Create a 3D vector.

***Parameters***:
- `x`: The x component of the vector.
- `y`: The y component of the vector.
- `z`: The z component of the vector.

***Returns***:
A 3D vector object.

***Maps to***:
- `pygame.math.Vector3`: This function creates a 3D vector.