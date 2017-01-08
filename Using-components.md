* [Label](#label)
* [Button](#button)
* [Slider](#slider)


#Label

### Builders:
```lua
gooi.newLabel()-- Default text = ""
gooi.newLabel(text)
gooi.newLabel(text, x, y)
gooi.newLabel(text, x, y, w, h)
gooi.newLabel({
    text = text,
    x = x,
    y = y,
    w = w,
    h = h,
    align = align,
    icon = icon
})
```
where:
* text = Text for the label (string)
* x = X coordinate (number)
* y = Y coordinate (number)
* w = Width (number)
* h = Height (number)
* align = Text orientation (string)
* icon = Path to image (string) or [Image](https://love2d.org/wiki/Image) object
* group = Drawing group control (string)

### Functions:
```lua
:setText(text)
```
where:
* text = any object, it uses tostring()
```lua
:setAlign(align)
```
where:
* align = "left", "center" or "right" (string)
```lua
:setIcon(icon)
```
where:
* icon = "path/to/icon.png" or an [Image](https://love2d.org/wiki/Image)

#Button

### Builder:
```lua
gooi.newButton(text, x, y, w, h)
```
where:
* text = Text for the label (string)
* x = X coordinate (number)
* y = Y coordinate (number)
* w = Width (number)
* h = Height (number)

### Functions:
```lua
:setText(text)
```
where:
* text = any object, it uses tostring()
```lua
:setAlign(align)
```
where:
* align = "left", "center" or "right" (string)
```lua
:setIcon(icon)
```
where:
* icon = "path/to/icon.png" or an [Image](https://love2d.org/wiki/Image)

#Slider