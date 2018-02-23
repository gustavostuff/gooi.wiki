### 0.0.6
* Fixed issue [#19](https://github.com/tavuntu/gooi/issues/19)
* Fixed tooltips not showing on scaled GUI
* Fixed some ugly pixels when using ```gooi.roughShapes()``` (new function)

[![change_rough.png](https://s17.postimg.org/8t2s9ey9r/change_rough.png)](https://postimg.org/image/t0g81pvqz/)

* Fixed tooltip not hiding after moving the mouse (```function love.mousemoved(x, y, dx, dy, istouch) gooi.moved() end``` is needed for this)
* Fixed global declaration of ```x```, ```y```, ```w``` and ```h``` in component functions
* Fixed some visual issues on Android
* Added property ```big``` (boolean) to dialog builders
* Added ```gooi.vibrate([seconds])```
* Property ```style.innerRadius``` is back for more shapes
* Some code refactoring here and there
* A few visual changes

### 0.0.5
* Background image for components with `component:setBGImage(string|Image)`
* Changed curves resolution from 50 to 25 (helps performance)
* Added `:getText()` function on text fields
* Radius and innerRadius are now `love.window.toPixels(3)`
* borderWidth is equals to `love.window.toPixels(2)`
* Some visual fixes in Grid layout
* Small visual change in Progress Bars

### 0.0.4
* Builders need a table now, including dialogs, this is not valid anymore: `gooi.newButton('Text')`
* This is valid now: `gooi.newButton({text = 'Text'})`
* Several visual modifications
* [Bootstrap 4 styles](https://github.com/tavuntu/gooi/wiki/Using-components#generic-component) (primary, success, etc.)
* Added support for cursor movement in text fields
* Added gooi.mode3d()
* Added gooi.glass()
* Added gooi.shadow()
* Added Button:left()
* Added Button:center()
* Added Button:right()
* Added Label:left()
* Added Label:center()
* Added Label:right()
* Removed Label:setAlign() and Button:setAlign()
* Removed mode2d and glass properties from the style object
* CheckBox text outside of component when not w is given
* RadioButton text outside of box when not w is given
* Added gooi.keyreleased(key, scancode)

### 0.0.3
* Added multiline [labels](https://github.com/tavuntu/gooi/wiki/Using-components#label)
* Added multiline [buttons](https://github.com/tavuntu/gooi/wiki/Using-components#button)
* [Modal](https://github.com/tavuntu/gooi/wiki/Using-components#modal) improvements
* [Joystick](https://github.com/tavuntu/gooi/wiki/Using-components#joystick) improvements
* Fixed: apply style to children when applying to panel

### 0.0.2
* Added [Joystick:noScaling()](https://github.com/tavuntu/gooi/wiki/Using-components#functions-8)
* Added [Joystick:anyPoint()](https://github.com/tavuntu/gooi/wiki/Using-components#functions-8)
* Added [Panel:debug()](https://github.com/tavuntu/gooi/wiki/Using-panels#functions) for grid panels
* Global ```padding``` in layouts is now in ```layout.padding```
* Default font size = ```love.window.toPixels(13)```
* Default tooltip font size = ```love.window.toPixels(11)```
* Default Joystick size = ```love.window.toPixels(72)```
* Fixed individual style [font issue](https://github.com/tavuntu/gooi/issues/8)
* Fixed chained modals functionality