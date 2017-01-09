Groups are just internal labels (given explicitly) to classify the components, so we can choose which ones we need to draw. If no group is specified, the component will be in the "default" group (literally a string = "default") so they will be draw with ```gooi.draw()```. In the other hand, if the code looks like this:
```lua
btn = gooi.newButton("Start"):setGroup("main_menu")
```
or like this:
```lua
btn = gooi.newButton({text = "Start", group = "main_menu"})
```
then this code will be needed to draw the element:
```lua
function love.draw()
    gooi.draw("main_menu")
end
```

###Please note:

* If one or more components are not being drawn, this doesn't mean they won't react to clicks and stuff. For this reason, setEnabled() or setGroupEnabled() need to be used in conjunction, so we make sure they will be invisible _and_ disabled.
* In a different approach, if a component is explicitly hidden using ```setVisible(false)```, then we don't need to worry about using ```setEnabled(false)``` right after, the component won't do anything as long as we don't show it again.