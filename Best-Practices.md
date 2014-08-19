## File structure
### External libraries
External libraries shall be put within the /lib folder and loaded directly within the main html page. Require.js should always be loaded last as it's basically launching the main script for the game.

### Game files (JS or JSON)
The game related files will be placed in the /script folder. 
Apart from the main script or any global utils, all files should be organized in folders, packaged with their dependencies and eventual sub-classes. 

### Views and CSS
Views and CSS should be put respectively in /views and /css folders.

### Image files
The images and icons shall be placed in the /img folder, packaged by usage (ex: map, GUI, etc...)

## Code structure
As JS can be quite messy, a strong code structure should be decided now to avoid various issues as we go.
Use of the Require.js library seem to be a good choice for guaranteeing at least dependency management.
### Classes
Easiest way to create a class in JS:

    function Apple (type) {
        this.type = type;
        this.color = "red";
        this.getInfo = function() {
            return this.color + ' ' + this.type + ' apple';
        };
    }
    var apple = new Apple('macintosh');

Now with Require.js and dependencies (adapted from the Require.js API):

    //my/Apple.js now has some dependencies, a Type and Color module in the same directory as Apple.js
    define(["./type", "./color "], function(Type, Color) {
            //return an object to define the "my/Apple" module.
            return function (type) {
                this.type = new Type(type);
                this.color = new Color("red");
                this.getInfo = function() {
                    return this.color + ' ' + this.type + ' apple';
                }
            }
        }
    );