## File structure
### External libraries
External libraries shall be put within the /lib folder and loaded directly within the main html page. Require.js should always be loaded last as it's basically launching the main script for the game.

### Game files
The game related files will be placed in the /script folder. 
Apart from the main script or any global utils, all files should be organized in folders, packaged with their dependencies and eventual sub-classes. 

### Image files
The images and icons shall be placed in the /img folder, packaged by usage (ex: map, GUI, etc...)

## Code structure
As JS can be quite messy, a strong code structure should be decided now to avoid various issues as we go.
