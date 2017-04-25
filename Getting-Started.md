Let's create a button with an event. X and Y coordinates are 10 and 10 by default, width and height fit the text:

```lua
require "gooi"
function love.load()
    gooi.newButton({text = "Exit"}):onRelease(function()
        love.event.quit()
    end)
end

function love.draw()
    gooi.draw()
end

function love.mousepressed(x, y, button)  gooi.pressed() end
function love.mousereleased(x, y, button) gooi.released() end
```
Result:

![image](https://s17.postimg.org/7c09ajfwv/ss3.png)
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
        icon = "imgs/exit.png"
    }):onRelease(function()
        gooi.confirm({
            text = "Are you sure?",
            ok = function()
                love.event.quit()
            end
        })
    end)
    :warning()

end

function love.draw()
    gooi.draw()
end

function love.mousepressed(x, y, button)  gooi.pressed() end
function love.mousereleased(x, y, button) gooi.released() end
```

Result:

![image](https://s14.postimg.org/d63civ68x/ss5.png)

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
        icon = "imgs/exit.png"
    }):onRelease(function()
        gooi.confirm({
            text = "Are you sure?",
            ok = function()
                love.event.quit()
            end
        })
    end)
    :warning()

    slider = gooi.newSlider()
end

function love.update(dt)
    gooi.update(dt)
    btn.style.bgColor[2] = slider:getValue() * 255
end

function love.draw()
    gooi.draw()
end

function love.mousepressed(x, y, button)  gooi.pressed() end
function love.mousereleased(x, y, button) gooi.released() end
```

![image](https://s15.postimg.org/ux3q8g7y3/ss4.png)