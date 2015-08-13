## Builders

In this list you can see the available _builders_ with a complete set of parameters:

```lua
A - gooi.newJoystick   (id, x, y, size, deadZone, group)
B - gooi.newSlider     (id, x, y, w, h, value, group)
C - gooi.newSpinner    (id, x, y, w, h, value, min, max, step, group)
D - gooi.newProgressBar(id, x, y, w, h, value, color1, color2, group)

E - gooi.newButton     (id, label, x, y, w, h, image, group)
F - gooi.newCheckbox   (id, label, x, y, w, h, checked, group)
G - gooi.newLabel      (id, label, x, y, w, h, image, orientation,  group)
H - gooi.newRadio      (id, label, x, y, w, h, selected, radioGroup, group)
I - gooi.newTextfield  (id, text,  x, y, w, h, group)
```

There are some general _rules_ we may mention, not rules, more like default _sets_:

* When 'x' and 'x' coordinates are not specified for a component, they're x = 10 and y = 10.
* When 'w' and 'h' are to given, they adjust to the component text.
* 'value' is zero by default.
* 'group' is "default" if not specified (same for radio buttons in a given group).
* 'min', 'max' and 'step' are 0, 10 and 1 by default.
* Ckeck boxes and radios are unchecked by default.
* orientation in labels is "center" by default (it can be "left" or "right").

There are 2 basic types of components, the ones which need no label/text and the ones needing it. In the the 1st group (A to D) the only required value is the ID. If. let's say, you create a Joystick like this:

```lua
gooi.newJoystick("joy_1")
```

...then you get a new Joystick, with bounds x = 10, y = 10, w = 100 and h = 100, a deadZone = 0 (which means it's very sensitive) and in the "default" group:

![Joystick image](http://s24.postimg.org/i887ivwcl/image.png)


Rest under construction... :)