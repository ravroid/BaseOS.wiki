Menus provide an interface for interacting with BaseOS and its programs. Menus contain
options that perform actions when selected. Typical applications should launch their own
menu upon initialization that will be used for interaction with the app.

###Menu Structure###
A typical menu follows this basic structure:

    {
        [1] = {
            name = 'Option 1',
            action = function(self) ... end
        },
        [2] = {
            name = 'Option 2',
            action = function(self) ... end
        },
        [3] = {
            name = 'Exit',
            exit = true,
            action = function(self) ... end
        }
    }

A menu is represented by a table containing numeric indices which contain data for each
menu choice.

###Names###
Menu choice names should offer a short description of the choice's action. Avoid using
long strings of text for names as it may cause names to wrap to the next line and cause
display issues.

###Menu Actions###
The `action` property contains a closure (a function that is referred to outside of its
context) whose `self` parameter will always refer to the BaseOS table. Take this into
consideration when writing functions that refer to methods or data located in another
table. Reference data accordingly.

###Exit and Back Options###
Every menu should offer an option to exit the menu. Exiting the menu may simply entail
returning the user to the previous menu or running some other functionality that
offers a way out of the current menu.

BaseOS automatically appends a 'Back' menu choice to any menu that does not contain
an option with an `exit` property that is set to true. Additionally, if no menu history
exists, this option will instead be named 'Exit' which will terminate the program when
chosen.

To add a custom exit choice to your menu, add a table of choice data containing a
property `exit` with a value of true. The choice's action should bring the user
out of the menu in some way.

    {
        ...,
        [4] = {
            name = 'Close',
            exit = true,
            action = function(self) ... end
        }
    }

###Choice Coordinates###
Each time a menu choice is written to the screen, its coordinates are stored in the data
representing that menu choice. Coordinates are stored under the `coords` property in the format of `coords = {{1,1},{1,9}}` where the first set of coordinates represents the top left position of the item while the second set represents the bottom right position.

###Using Menus###
BaseOS provides methods that allow you to easily switch between menus in your application.

**BaseOS:addMenu(title, data)** - Register a menu for use with BaseOS. `title` will be used to refer to the menu and also to act as a window title when the menu is displayed. `data` will contain a table representing your menu.

**BaseOS:useMenu(title)** - Activate a menu.

**BaseOS:previousMenu()** - Activate the previous menu. This method is used by the 'Back' action.

