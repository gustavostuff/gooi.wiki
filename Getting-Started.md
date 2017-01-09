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
        align = "left"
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

[![btn_more_1.png](https://s30.postimg.org/eoj7o19ox/btn_more_1.png)](https://postimg.org/image/6vsjw23pp/)
[![btn_more_2.png](https://s29.postimg.org/a0fr43ref/btn_more_2.png)](https://postimg.org/image/fbunotdgz/)

## Channeling a value:

```lua
require "gooi"
function love.load()
	btn = gooi.newButton({
		text = "Exit",
		x = 100,
		y = 100,
		w = 150,
		h = 35,
		align = "left"
	}):onRelease(function()
		gooi.confirm("Are you sure?", function()
			love.event.quit()
		end)
	end)
	:bg("#FFFF00")-- yellow
	:fg({0, 0, 0})-- black
	:setRadius(6)-- corner radius
	:border(3, "#FF8800")-- 3 pixels width, orange

	slider = gooi.newSlider(1)-- move it to change from yellow to red
end

function love.update(dt)
	gooi.update(dt)
	btn:bg({255, slider:getValue() * 255, 0})
end

function love.draw()
	gooi.draw()
end

function love.mousepressed(x, y, button)  gooi.pressed() end
function love.mousereleased(x, y, button) gooi.released() end
```

[![btn_more_3.png](https://s29.postimg.org/g8n5tt91z/btn_more_3.png)](https://postimg.org/image/wjn9q4ljn/)