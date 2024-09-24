
I've been using JavaScript for web design and customizations for about as long as JavaScript has been around. However, I am new to JavaScript game development and I am still working on how best to encapsulate functions, objects, etc. I have been reviewing various design patterns but having a hard time nailing down the best approach, as most content online was pre JavaScript classes and not what I want. I am currently using classes but this doesn't give me everything I want, so I may end up changing the design. 

I do not like having so many global variables and functions, and I do not like having public functions that are only used in the given class and that should be scoped private. While it works fine as is, adding prototype seems to be a valid way to make these functions private, and I am considering changing my design so that all of the functions in the classes that need private scopes, would be coded as prototypes. I am still reviewing numerous perspectives on this and trying to nail down the best option. 

### Conventions Used

All games engines implement some sort of initialize, update, draw, and game time to allow for the separation of update and draw logic and allows for maintaining a consistent game speed while the players fps may change due to lagging. To support this, I am enforcing Update() and Draw() functions in the game asset classes in the game loop. I am enforcing this by executing only registered game asset classes and enforcing initialize, update, and draw functions through a forEach that is executed over a game asset class array. This is my simply way to create a sort of game asset registration. There are certainly better ways to do this, but remember that the competition requires no 3rd party libraries. So, I am rolling my own. Therefore, the structure of all the drawable game asset classes and their functions must be:

* **Initialize()**
* **Update()**
* **Draw()**

Any additional functions to support these functions should be scoped private and only accessible from within the class. However, they are currently global.

### Managing Drawable Game Assets/Components

I implemented a simple image manager class, audio manager class, and a drawable game asset manager and registration I mentioned above for each of the game assets (key, chalice, player, grid, etc.). The intent is to clean up the game-loop code and making it easy to add game assets with any additional code to implement, other than registering them in the array. 

### Updatable Games Assets vs Drawable Game Assets

I am calling these "drawable" game assets, because if I continue to develop this design, there will be a need for "updatable" only game assets. In that case, the Draw() function will not be needed. You can see this in the CollisionHandler class (CollisionHandler.js) where the Initialize() and Draw() functions are coded but do nothing. It would be nice to have an updateable game asset that does not perform the Draw() function. I can support that currently, I am not yet doing so just yet. I want to resolve the JavaScript scoping issues first. 