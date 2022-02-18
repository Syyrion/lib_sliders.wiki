# Welcome to the lib_sliders wiki!


THIS WIKI IS UNDER CONSTRUCTION!


# Defaults

| Parameter | Default | Restrictions (unless stated otherwise)
|-|-|-
| Function | `function () end` | Return values of this function are discarded.
| Period | 1 | Must be greater than 0.
| Value | 0
| Amplitude | 1
| Y-Offset | 0
| X-Offset (phase) | 0
| Timescale| 1 | Cannot be negative.
| Easing Function | `function (x) return x end` | Must accept one input and return one output both ranging from 0 to 1.
| Frequency | 240 | Must be greater than 0.
| Duty Cycle | 0.5 | Must range from 0 to 1.
| Asymmetry | 0.5 | Must range from 0 to 1.