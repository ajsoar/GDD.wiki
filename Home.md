## Game Design
### Objective
Try to not fall by jumping onto ledges.
### Gameplay Mechanics
This is an endless runner game that uses normal platformer physics. A player jumps onto platforms by the use of TWO jumps. A player can not get onto a platform with just one jump. The world will contain randomly placed in air platforms. 

### Level Design
There is only one level since it is an endless runner where one tries not to fall into a pit of despair.

## Technical
### Scenes
* Main Menu
* World Select(optional)
* Tutorial (optional)
* Gameplay
* Game Over

### Controls/Input
* Tap based controls
  * 1st Tap:
    * starts actual game
  * 2nd+ Tap:
    * jumping (only 2 consecutive ones will be allowed for each block; others after will not react)

### Classes/CCBs
* Scenes
  * Main Menu
  * World Select(optional)
  * Tutorial (optional)
  * Gameplay
  * GameOver
* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
  * WorldObject (abstract superclass)
    * ledges to jump onto

## MVP Milestones
### Week 3 (7/10 - 7/12/2015)
* Implement platformer physics
  * Add gravity to all entities/objects except the ledges
  * Entity movement
    * Jump
    * Resolve player death
* Control scheme for player

^if not done push into week 4

### Week 4 (7/13 - 7/19/2015)
* Save user data -- how many jumps as well as blocks they have passed/ stepped onto (Game Over Scene)
* ledge movement

### Week 5 (7/20 - 7/26/2015)
* make a Main Menu or a drop down like in Sushi Neko
* make actual game over scene 

### Week 6 (7/27 - 8/2/2015)
* Start polishing everything and putting other fancy effects

### Week 7 (8/3 - 8/9/2015)
* Determine what other polish is needed

### Week 8 (8/10 - 8/14/2015)
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible