## Notation

Key combinations are written:

`(modifier key 1) - (modifier key 2) - key`

... to show which modifier keys are pressed with which key. There can
be zero or more modifier keys, depending on the keyboard:

| Shorthand  | Key |
|------------|---------------|
| A | alt/option|
| C |control|
| M ("meta") |Command/Win/Tux|
| S | shift |

So, for example, `M-enter` means hold down the `Command/Win/Tux` key
and press enter, whereas `C-M-left` means hold down the `control` and
`Command/Win/Tux` keys while pressing the left arrow key.

If we eventually expand to allow emacs-style key _sequences_, the
notation above would expand to allow a series of one or more key
combinations, separated by spaces. For example, to encode pressing
`control` + `c` two times we would write `C-c C-c`, whereas `C-c A-a`
would represent `control` + `c` followed by `Alt` + `a`.

An additional special case for mouse gestures:

One would write `mouse-1` to indicate clicking with the first (on Macs, only) 
mouse  button, which can also be combined with keys presses as above.
