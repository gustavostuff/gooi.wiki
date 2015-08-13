## Builders

In the above code you can see the available _builders_ with a complete set of parameters:

```lua
A - gooi.newJoystick   (id, x, y, size, deadZone, group)
B - gooi.newSlider     (id, x, y, w, h, value, group)
C - gooi.newSpinner    (id, x, y, w, h, value, min, max, step, group)
D - gooi.newProgressBar(id, x, y, w, h, value, color1, color2, group)

E - gooi.newButton     (id, label, x, y, w, h, image, group)
F - gooi.newCheckbox   (id, label, x, y, w, h, checked, group)
G - gooi.newLabel      (id, label, x, y, w, h, image, orientation,  group)
H - gooi.newRadio      (id, label, x, y, w, h, selected, radioGroup, group)
I - gooi.newTextfield  (id, text, x, y, w, h, group)
```