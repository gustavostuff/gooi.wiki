Let's create a button with an event. X and Y coordinates are 10 and 10 by default, width and height fit the text:

```lua
connect(2) call to /dev/shm/jack-1000/default/jack_0 failed (err=No such file or directory)
attempt to connect to server failed
[Finished in 13.7s]
```

Result:

[![ss1.png](https://s23.postimg.org/e89apmi3v/ss1.png)](https://postimg.org/image/uj9elxulj/)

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
    :warning()

end

function love.draw()
    gooi.draw()
end

function love.mousepressed(x, y, button)  gooi.pressed() end
function love.mousereleased(x, y, button) gooi.released() end
```

Result:

[![ss2.png](https://s28.postimg.org/3rtn6kkm5/ss2.png)](https://postimg.org/image/bxbp4q8ux/)
[![ss3.png](https://s27.postimg.org/rnhr5lfrn/ss3.png)](https://postimg.org/image/pvosaowen/)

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

[![ss4.png](https://s29.postimg.org/gb4c2msev/ss4.png)](https://postimg.org/image/vju9gem37/)