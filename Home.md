## Game Design
### Objective
Try to stay out of poverty while collecting money as fast as you can; money helps gain life back.
### Gameplay Mechanics
This is an endless runner game that uses normal platformer physics. A player's character runs on it's own but controls the jumps that their character makes. Money is collected by colliding with a coin. The world will contain random in air platforms, coins, a timer, and of course the player's character. The player can change the direction of the jump also controlling where his/her character is running towards.

### Level Design
There is only one level since it is an endless runner. The timer speeds up as time progresses.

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
    * starts running
  * 2nd, 3rd, 4th, etc. taps:
    * controls the jump of the character (toggles between the left and right direction) 
  * Tap two consecutive times to jump higher right/left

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
    * Coins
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

### Week 4 (7/13 - 7/19/2015) - _finishing a playable build_
* Implement coins and the timer

### Week 5 (7/20 - 7/26/2015)
* Save user data -- how much money was collected in each run and show high score (Game Over Scene)
* make a Main Menu or a drop down like in Sushi Neko

### Week 6 (7/27 - 8/2/2015) - _finishing core gameplay_
* Start polishing everything and putting other fancy effects

### Week 7 (8/3 - 8/9/2015)
* Determine what other polish is needed

### Week 8 (8/10 - 8/14/2015) - _finishing the polish_
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible