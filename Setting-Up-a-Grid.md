## Setting Up a Grid

Setting up a grid for Kaleidoscope is one of the first, and most basic things you can do. In fact, it is the first thing you must do when starting Kaleidoscope.

There are two times you can input settings to create a grid: when Kaleidoscope is started, and whenever "resize grid" is clicked within the properties menu. Both of these methods do the same thing - create a `GridSelectionForm`, that when submitted, initalizes a `Graph` using the dimensions given.

### Setting Up a Grid On Startup
##

When you run Kaleidoscope, the first thing you'll see, before even the main window, is the `GridSelectionForm` window. In this window, you are asked to input three things: a number of rows for the grid, a number of columns for the grid, and the time in between steps (used when running grid steps automatically). All of these values must be greater than one, and you will be unable to move forward until all fields contain valid input. Once all fields have been filled out correctly, and the "Ok" button is pressed, the `GridSelectionForm` moves to initialize the grid. 

In this case, as the `GridSelectionFrame` does not have a `Base` object to refer to, it will use the settings it received to create the `Base` that is the main window for Kaleidoscope. Setting up the `Graph` and `Canvas`, and reading any settings it has saved, the window will be created, and the main portion of Kaleidoscope will start.

### Resizing a Grid
##

Once Kaleidoscope has been started, and a `Base` window has been created, you are still able to set up a new grid, using the "resize grid" button in the properties menu. As is seen when you start Kaleidoscope, a `GridSelectionFrame` is created when you press the button. Unlike the case on startup however, this `GridSelectionFrame` is populated with the current values pertaining to each field. Additionally, this new window has been provided with the main `Base` object, and as such knows not to create a new window, instead changing the runtime of the existing one.

Much like the first `GridSelectionFrame`, this new one will not accept any values less than one. This time though, if the number of rows and columns have not changed from their populated values, the `Base` does not clear the grid and create a new one of the exact same size. Instead, only the `stepTime` for the `Base` is updated, reflecting the new value for the delay between steps.