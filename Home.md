## Game Design
### Objective
Try to stay out of poverty while collecting money as fast as you can. This is an endless runner where the time is ticking and speeds up as you move between a loop of worlds.

### Gameplay Mechanics
The game uses normal platformer physics. A player's character runs on it's own but controls the jumps that their character makes. Money is collected by colliding with either a coin or a bill. The world will contain random in air platforms, coins, a timer, and of course the player's character.

The player can change the direction of the jump also controlling where his/her character is running towards. The area/world does not affect the speed of the player's timer but how long the player is actually in game.

### Level Design
There is only one level since it is an endless runner. The timer speeds up as time progresses.


## Technical
### Scenes
* Main Menu
* World Select(?)
* Gameplay
* Game Over

### Controls/Input
* Tap based controls
  * Tap once to jump right/left
  * Tap two consecutive times to jump higher right/left

### Classes/CCBs
* Scenes
  * Main Menu
  * World Select
  * Gameplay
  * GameOver
* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
    * Enemy(?)
  * WorldObject (abstract superclass)
    * Coins
    * Dollar Bills
    * ledges to jump onto


## MVP Milestones
### Week 3 (7/10 - 7/12/2015)
* Implement platformer physics
  * Add gravity to all entities/objects except the ledges
  * Entity movement
    * Jump
    * Resolve player/enemy death
* Control scheme for player

### Week 4 (7/13 - 7/19/2015) - _finishing a playable build_
* Implement coins and dollar bills
* Implement a change between worlds

### Week 5 (7/20 - 7/26/2015)
* World design -- look at how the transition between worlds is like and fix if possible (Playtest)
* Save user data -- how much money was collected in each run and show high score (Game Over Scene)

### Week 6 (7/27 - 8/2/2015) - _finishing core gameplay_
* control of player in each run between worlds -- playtest
* Refine control scheme of character -- the jumps and such

### Week 7 (8/3 - 8/9/2015)
* World select scene
* Determine what other polish is needed

### Week 8 (8/10 - 8/14/2015) - _finishing the polish_
* Work on effects for coin and dollar bill collecting -- as well as other affects that the game might need
* Integrate analytics
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible