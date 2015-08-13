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

In the above list the components are separated in 2 groups: The ones which need no label/text and the ones needing it. In the the 1st group (A to D) the only required value is the ID, if, e.g. you create a Joystick like this:

```lua
gooi.newJoystick("joy_1")
```

...then you get a new Joystick, with bounds x = 10, y = 10, w = 100 and h = 100, like this:

![Joystick image](http://s24.postimg.org/i887ivwcl/image.png)

Rest under construction... :)