## Game Design
### Objective

To do before playtesting
* Platformer game in landscape!
* shouldnt always be able to jump in mid air
* look at hoppy bunny, and use clampf(....) to clamp velocity when jumping and falling

**A more explicit one sentence objective.**
An endless scroller game where a character jumps onto random moving platforms to escape from falling. 

### Gameplay Mechanics
**Full detail gameplay mechanics, such that another developer could build your game given your GDD**

This is an endless scroller game that uses normal platformer physics. A player jumps onto platforms by going from platform to platform by only using two jumps . A player can not get onto a platform with just one jump. The world will contain randomly placed in air platforms that also move in mid-air. 

### Level Design
There is only one level since it is an endless scroller where one tries not to fall off a platform.

## Technical
### Scenes
* Main Menu
* World Select(optional)
* Tutorial (optional)
* Gameplay
* Game Over

### Controls/Input
**Major selling point for your game, be very specific about what happens (exactly) when a user touches a specific portion of the screen**

* Tap based controls: A player can tap anywhere onto the screen for these things to happen
  * 1st tap when one opens up the game and the game scene is opened up:
    * starts actual game
  * 1st tap going onto a platform:
    * The player jumps into mid-air but has not been able to reach the next platform yet
  * 2nd tap when in mid air and trying to land onto the platform:
    * The player lands on platform and stays on it till the next jump
    * The player misses the platform and dies once he/she reaches the bottom of the screen
    * If the player tries to tap more than two consecutive times no jumping will happen
  * tapping from the platform: everything from the count of taps is reset
    * The first tap is like that of when you start the game; the player jumps into mid-air but does not reach the next platform
    * The second tap either lets the player land onto the next platform or the player falls instead and die once he/she reaches the bottom    

### Classes/CCBs
* Scenes
  * MainScene
  * MainMenu
  * World Select(optional)
  * Settings
  * Store
  * GameOver
* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
  * WorldObject (abstract superclass)
    * ledges to jump onto

## MVP Milestones
### Week 3 (7/10 - 7/12/2015)
* Implement platformer physics -- DONE!
  * Add gravity to all entities/objects except the ledges
  * Entity movement
    * Jump
    * Resolve player death
* Control scheme for player -- DONE!

### Week 4 (7/13 - 7/19/2015)
* Save user data -- how many jumps as well as blocks they have passed/ stepped onto (Game Over Screen)
* ledge movement

### Week 5 (7/20 - 7/26/2015)
* finish the jump with enum
* moving platforms?
* fix the several glitches that are seen in the gameplay
* make a Main Menu/ Home Screen
  * Something similar to peeved penguins
  * Similar to other games -- research for landscape games home screen 
* Fix Game Over Screen
* Make the main assets

### Week 6 (7/27 - 8/2/2015)
* TOP PRIORITY: ADD IN BLOODY ASSETS :hocho: :skull:
* Everything below this is not important at all. (except settings takes second priority)
* Make a settings screen 
* share scores to fb and twitter
* More characters? and bg
* in-app purchases?

### Week 7 (8/3 - 8/9/2015)
* Determine what other polish is needed

### Week 8 (8/10 - 8/14/2015)
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible