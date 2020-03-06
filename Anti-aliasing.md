
## Anti-aliasing
AwesomeWM can anti-alias titlebars, but not the client content itself.

The `ephemeral` window decoration theme implements anti-aliasing by adding anti-aliased titlebars at the top and bottom of the window, in order to round all 4 corners.

For some windows, (check `wants_equal_padding(c)` function in `config/awesome/decorations/themes/ephemeral.lua`) 4 titlebars are added instead of 2 in order to create equal padding around all window sides.

Additionally, anti-aliasing can be applied to any wibox by making its background color transparent and putting all its items in a shaped container with the desired background color.

Here is an example of an anti-aliased wibox.

```lua
-- Load these libraries (if you haven't already)
local awful = require("awful")
local gears = require("gears")
local wibox = require("wibox")

-- Create the box
local anti_aliased_wibox = wibox({visible = true, ontop = true, type = "normal", height = 100, width = 100})

-- Place it at the center of the screen
awful.placement.centered(anti_aliased_wibox)

-- Set transparent bg
anti_aliased_wibox.bg = "#00000000"

-- Put its items in a shaped container
anti_aliased_wibox:setup {
    -- Container
    {
        -- Items go here
        wibox.widget.textbox("Hello!"),
        -- ...
        layout = wibox.layout.fixed.vertical
    },
    -- The real background color
    bg = "#111111",
    -- The real, anti-aliased shape
    shape = gears.shape.rounded_rect,
    widget = wibox.container.background()
}

```