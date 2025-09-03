# 37800

## Current behavior

Ignores the exclusive border of the version range + change it to an inclusive one + changing the upper boundary to the latest allowed version, while keep the overall configured version boundary (< 15.0.0).

![alt text](image.png)

## Expected behavior

Leaves alone the exclusive boundary `)` and do not update the version for this boundary (< 11.0.0 for `netstandard2.0` and 14.0.0 for `net6.0`)

## Link to the Renovate issue or Discussion

[Put your link to the Renovate issue or Discussion here.](https://github.com/renovatebot/renovate/discussions/37800)
