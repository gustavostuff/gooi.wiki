Let's create a button with an event. X and Y coordinates are 10 and 10 by default, width and height fit the text:

```lua
require "gooi"
function love.load()
	gooi.newButton("Exit"):onRelease(function()
		love.event.quit()
	end)
end

function love.draw()
	gooi.draw()
end

function love.mousepressed(x, y, button)  gooi.pressed() end
function love.mousereleased(x, y, button) gooi.released() end

-- Use these for Android:
--[[
	function love.touchpressed(id, x, y)  gooi.pressed(id, x, y) end
	function love.touchreleased(id, x, y) gooi.released(id, x, y) end
	function love.touchmoved(id, x, y)    gooi.moved(id, x, y) end
]]
```

Result:

[![demo_button.png](https://s30.postimg.org/rp6t2zvup/demo_button.png)](https://postimg.org/image/7htdaoyd9/)

## Adding more:

```lua
require "gooi"
function love.load()
    gooi.newButton({
        text = "Exit",
        x = 100,
        y = 100,
        w = 150,
        h = 35,
        align = "left",
        icon = "imgs/exit.png"
    }):onRelease(function()
        gooi.confirm("Are you sure?", function()
            love.event.quit()
        end)
    end)
    :bg("#FFFF00")-- yellow
    :fg({0, 0, 0})-- black
    :setRadius(6)-- corner radius
    :border(3, "#FF8800")-- 3 pixels width, orange

end

function love.draw()
    gooi.draw()
end

function love.mousepressed(x, y, button)  gooi.pressed() end
function love.mousereleased(x, y, button) gooi.released() end
```

Result:

[![btn_more_1.png](https://s24.postimg.org/dtnxnrcfp/btn_more_1.png)](https://postimg.org/image/7sq8qoptd/)
[![btn_more_2.png](https://s30.postimg.org/42uu35j4x/btn_more_2.png)](https://postimg.org/image/vdg5b2m1p/)

## Channeling a value:
(Note how update operations are needed here)
```lua
require "gooi"
function love.load()
    btn = gooi.newButton({
        text = "Exit",
        x = 100,
        y = 100,
        w = 150,
        h = 35,
        align = "left",
        icon = "imgs/exit.png"
    }):onRelease(function()
        gooi.confirm("Are you sure?", function()
            love.event.quit()
        end)
    end)
    :bg("#FFFF00")-- yellow
    :fg({0, 0, 0})-- black
    :setRadius(6)-- corner radius
    :border(3, "#FF8800")-- 3 pixels width, orange

    slider = gooi.newSlider(1) -- move it to change from yellow to red
end
function love.update(dt)
	gooi.update(dt)
	btn.bgColor[2] = slider:getValue() * 255
end
function love.draw()
    gooi.draw()
end

function love.mousepressed(x, y, button)  gooi.pressed() end
function love.mousereleased(x, y, button) gooi.released() end
```

[![btn_more_3.png](https://s28.postimg.org/ibr3ov1rx/btn_more_3.png)](https://postimg.org/image/mxn7x7nax/)