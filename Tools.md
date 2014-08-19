## Environment
### IDE
Preferably a ligth and free IDE specialized in JS.
So far, [Brackets]( https://github.com/adobe/brackets) is recommended,  with a set of additional useful plugins:
* Annotate (Auto JSDoc)
* Brackets Icons (for readability)
* Code Outline
* Code Folding
* Interactive Linter (hints on errors and line warnings)
* JavaScript Globals (globals highlighting)
* jsbeautifier (auto-format with ctrl-shift-b)
* Rename JavaScript Identifier (refactor with ctrl-r)
* Todo (lists TODO comments and more)
* Quick Search (word occurrence highlighting)
* Reasonable Comments (regular block comments handling)
* Static Preview (runs the project on a static http server)

### Git
Up to the developer. [SourceTree](http://www.sourcetreeapp.com/) can be used if a user interface is needed (auto merge and access to the useful functions)

### Server
A static http server might be needed to run the application. Brackets has a plugin for it (listed above).

### Project Management
As far as we are concerned, this project has no deadline. We will keep on improving the game until we desire. Project management will therefore be kept to its bare minimum. The integrated GitHub issue tool will be used for this purpose.

## Libraries
### Game engine
The following site has been used to choose the 2D rendering library.
http://html5gameengine.com/

[Phaser](http://phaser.io/) seems to be an interesting one:
* Uses Pixi.js rendering engine which is said to be the "fastest in town"
* Works fine on desktop and mobile recent browser
* [Documentation](http://www.photonstorm.com/phaser/tutorial-making-your-first-phaser-game) and [API](http://docs.phaser.io/) is said to be really good, which is important for any JS framework.
* Handle sprites, tilemaps, physics, grouping, sound and inputs (as per most engines)

### Loader
[Require.js](http://requirejs.org/) will be used to load JS dependencies and to keep the architecture as clear as possible. Please read [the simple API tutorials](http://requirejs.org/docs/api.html) to see how it works.

### UI
Not needed for now. 

## Best practices
### 
http://www.pairprogramwith.me/
