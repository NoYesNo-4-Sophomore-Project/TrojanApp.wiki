Page for Allison

__Notes about Designs__

- We need to design 3 background: A field, a cityscape, and a castle interior
- We need to design 6 characters and their animations: The main character, bandits, a giant wooden horse, a minotaur to serve as the big bad, guards, and a princess.

__Notes on Animations__

- Animations and character designs were done using Piskel.
- Not many issues were encountered during the Piskel portion of the design.
-- Good to note is that increasing the frame size is preferable to moving the whole character, in order to create more space for motion.


__Notes on File Design__

- Somehow this was much more difficult than expected, as most tutorials either used Phaser v2, or were using ES6, while the original demo project used ES5. Tons of incompatibility and difficulties.
- Finally figured out a basic file structure using the resources listed in the Report.



__Issues__
- Different scenes overlap(?) -> When we include more than once scene, the background no longer displayed, so that will need to be figured out.
- The colliders for the characters are too large, even though that's the size if the animation frame. 

__Resolved__
- Character was fuzzy; fixed by setting `pixelArt:true,` in the config file

