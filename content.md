Python lets you convert between integers and floats using built-in functions. This is useful when you need a specific numeric type for calculations or formatting.

# Converting to int

Use the `int`{.python} function to convert a value to an integer. When converting a float, Python drops the decimal part:

```py-cell
print(int(3.9))
print(int(10.1))
print(int(-2.7))
```

Note this rounds toward zero rather than to the nearest integer, so `int(3.9)`{.python} gives `3`{.python}, not `4`{.python} and `int(-2.7)`{.python} gives `-2`{.python}, not `-3`{.python}.

# Converting to float

Use the `float`{.python} function to convert a value to a floating-point number:

```py-cell
print(float(3))
print(float(10))
print(float(-2))
```

# Rounding Numbers

Use the `round`{.python} function to round a float to the nearest whole number and return an integer:

```py-cell
print(round(3.4))
print(round(3.5)) # Midway between rounds up
print(round(3.6))
```

## Rounding to a Specific Number of Decimal Places

You can also round to a specific number of decimal places by passing a second integer argument to `round`{.python}:

```py-cell
print(round(3.14159, 2))
print(round(3.14159, 3))
```

In this case, the value returned will be a float with the specified number of decimal places.
