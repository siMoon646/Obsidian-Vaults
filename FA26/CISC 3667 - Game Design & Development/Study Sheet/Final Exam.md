# Q40:
``` javascript
let score = 0;
let bonus = 5;
let gameOver = false;
score += 10;
if (score >= 10) {
	bonus += 3;
	gameOver = true;
}
score += bonus;
if (score > 20) {
	console.log("Level Complete");
}
console.log(score);
console.log(gameOver);
```

a. What is the final value of score?
- 18
b. What is the final value of bonus?
- 8
c. What is the final value of gameOver?
- true
d. What appears in the console, and in what order?
- console displays:
```
18
true
```
e. Explain why the first conditional does not execute again after score += bonus.
- There is no behavior that allows the first conditional to be ran again.

# Q41
``` javascript
let inventory = ["key", "potion", "shield"];
let collected = 0;
for (let i = 0; i < inventory.length; i++) {
	if (inventory[i] !== "potion") {
		collected++;
	}
}
console.log(collected);
console.log(inventory[1]);
```
a. How many times does the loop execute?
- 3 times
b. What values does i take during the loop?
- 0, then 1, then 2, then 3, but 3 doesn't make it inside the loop body.
c. What is the final value of collected?
- 2
d. What is printed by inventory[1]?
- `potion`
e. Explain why the loop does not count the potion.
- because of the operator `!==` means "not equal to". The conditional inside the loop explicitly excludes "potion" from being counted.

# Q42:
``` C#
using UnityEngine;
public class ScoreManager : MonoBehaviour {
	private int score = 0;
	void Start() {
		score += 5;
	}
	void Update() {
		if (score >= 5) {
			score += 2;
		}
		if (score >= 10) {
			Debug.Log("Target Reached");
		}
	}
}
```
Assume Start() executes once, followed by three calls to Update().

a. What is the value of score immediately after Start()?
- 5
b. What is the value of score after the first Update()?
- 7
c. What is the value of score after the third Update()?
- 11
d. How many times is "Target Reached" printed?
- 1 time
e. Why does Update() continue to execute the conditions?
- Unity's engine runs the game loop and repeatedly calls Update() to apply game rules and update the game state as part of each loop cycle.
# Q43:
```gdscript
extends Node
var score: int = 0
var coins_remaining: int = 3

func collect_coin() -> void:
	score += 1
	coins_remaining -= 1

	if coins_remaining == 0:
		print("All coins collected!")
	print(score)
```
Assume collect_coin() is called three times.

a. What is the value of score after each call?
- 1, then 2, then 3
b. What is the value of coins_remaining after each call?
- 2, then 1, then 0
c. How many times is "All coins collected!" printed?
- once
d. What is the purpose of the if statement?
- to check if coins_remaining is zero, which means logically means that all coins have been collected.
e. Identify two syntax clues that indicate this is GDScript.
- the indentation for scoping
- the `: <datatype> = <value>` syntax
# Q44: 

A player moves horizontally at 120 units per second.

The JavaScript code is:
```javascript
player.x += player.speed * deltaTime;
```
a. How far does the player move if deltaTime is 0.5 seconds?
- 60 units
b. How far does the player move if deltaTime is 0.1 seconds?
- 12 units
c. Why is multiplying by delta time important?
- It makes movement dependent on standardized time instead of hardware. `deltaTime` is a field that records a change in time. Without `deltaTime` the speed of the player's hardware would influence the movement speed of the player.
d. What could happen if movement were instead written as player.x += player.speed every
frame?
- This takes out `deltaTime` from the computation. This line makes it so that player movement is hardware dependent. A user playing the game at 30 frames/sec will move by player.speed 30 times a second, while a user playing the game at 144 frames/sec will move by player.speed 144 times a second.

# Q45
A strategy game has two players. Both players can see the map and the locations of all visible

units. However:

● Each player has a private mission.
● Some enemy units are hidden until discovered.
● The game randomly generates a weather event at the beginning of each round.
Answer the following:

a. Is this a game with perfect or imperfect information? Explain.
- the game is with imperfect information. There is private information between players and players discover hidden enemies.
b. Identify one example of information known to everyone.
- At the beginning of each round, all players are made aware of the weather event. (assuming that the weather is observable to players)
c. Identify one example of information known only to an individual player.
- an individual player is the sole knower of their own private mission.
d. Identify one example of information known internally by the game but not initially revealed to
players.
- information known internally by the game but not initially revealed to players are some of the enemy units.
e. How does the randomly generated weather event affect the information available to players?
- The randomly generated weather event is new information to the players at the start of each round. This new information may cause players to change their strategy at the start of the round.
f. Explain how hidden information could influence player strategy.
- Because players do not have pre-existing knowledge of all the enemies on the map, they may have to play more cautiously to avoid a loss.
- Assuming that players compete against each other, if a player learns the private mission of their opponent, they could formulate their strategy around impeding that mission to increase the chance of their own success.

# Q46: Game Balance and Player Choices
A multiplayer game gives the winning player additional resources after every round. Players
who lose receive no additional resources.

After several rounds, the early winner becomes increasingly difficult to defeat. Most players
begin using the same strategy because it is the only reliable way to win.

Answer the following:
a. What type of feedback loop is being demonstrated?
- A positive feedback loop
b. Why might this system create a balance problem?
- The first person to win in the game will receive an advantage, which makes them more likely to win in succeeding parts of the game. This creates a snowballing effect of success granting more advantages granting more success. This means that the first winner is likely to win succeeding rounds, making it so that losing players fall behind, unable to realistically catch up.
c. How could this system reduce meaningful choices?
- All players may end up using the same dominant strategy for a chance at outmaneuvering the winning player's additional resources. This takes away meaningful choices from the players and makes the game monotonous.
d. Suggest one change that could help balance the game. Explain how it would affect the
feedback loop.
- Assuming the overall winner is the player with the most round wins, players could choose to concede a round in exchange for resources equal to or greater than the round winner's bonus. Conceding counts as a loss, so it's a trade-off: players give up score to rebuild their resources.
  
  This adds a negative (balancing) feedback loop. Players who fall behind have a way to recover, which weakens the positive loop that lets the early winner snowball. With the leader's advantage under control, more strategies become viable again.

# Q47: Designing a User Interface  
A developer creates a platformer with the following interface elements:  
● A health bar displayed at the top of the screen.  
● A watch on the character's wrist that displays the remaining time.  
● A floating arrow above the next objective.  
● A red flash across the screen when the player takes damage.  
Answer the following:  
a. Identify the UI type for each of the four elements.  
- Health bar: Non-diegetic
- Watch: Diegetic
- Floating arrow: Spatial
- Red flash: meta
b. Explain the difference between the health bar and the watch in terms of diegetic and non-diegetic UI.  
- The health bar is non-diegetic because it does not exist within the game world and is only visible to the player, while the watch exists inside the game world and is visible to the characters in that game world.
c. Why might the red flash be considered meta UI?  
- Meta UI is used to communicate information about the  game world to the player. Meta UI often does not physically exist in the game world. The red flash across the screen when the player takes damage is an example of meta UI--the player takes damage, so the game tells the player that they took damage by using the red flash.
d. Suggest one accessibility improvement that could help players who have difficulty  
distinguishing colors.
- Implement a setting that implements a hue shift on the game's overall visuals, the player may tune the hue shift to some configuration that makes it easier for them to distinguish game objects.

# Q48: Evaluating a Serious Game  
A developer creates a game to teach players how to respond to emergencies. The game includes realistic scenarios, timed decisions, and feedback explaining the consequences of each action.
However, players can complete the game by memorizing the correct button sequence without understanding why those actions are appropriate.  
Answer the following:  
a. What is the intended purpose of this serious game?  
- To teach player how to respond to emergencies.
b. Explain why the current mechanics may not adequately support the learning objectives.  
- The current mechanics allows players to circumvent the learning aspect my simply memorizing the sequence of buttons to press to get a successful result.
c. How could safe failure be incorporated into the game?  
- The safe failure could be a captioned image that shows the result of an incorrect option that they player picked.
d. Suggest one change that would encourage players to understand the consequences of their decisions rather than memorize a sequence.
- Assuming all the buttons look the same, the varying answers could be shuffled among the buttons so that the sequence of buttons become meaningless. Additional answers could be introduced to the answer pool so that there are multiple correct answers and only one of them appear among the buttons at a time.

# Q49: Evaluating a Game's Motivation and Flow  
A puzzle game initially provides challenging puzzles. As players improve, the game introduces more complex puzzles.  
However, after completing a puzzle, players receive many badges and points. Some players begin rushing through puzzles just to collect rewards instead of enjoying the challenge.  
Answer the following:  
a. Identify one example of intrinsic motivation in this scenario.  
- The player playing the game to reproduce feelings of pride or intellectual achievement for finishing a puzzle is an example of intrinsic motivation in relation to this scenario.
b. Identify one example of extrinsic motivation.  
- The player playing the game for the rewarded badges and points for completing a puzzle is an example of extrinsic motivation in relation to this scenario.
c. Explain how the game initially supports flow.  
- The game may ensnare the player's attention by presenting them with a puzzle that is challenging, yet not too complex that it frustrates them.
d. Which three psychological needs are identified by Self-Determination Theory?
- The three psychological needs identified by the self-determination theory are:
	- Relatedness, Competence, and Autonomy
e. Suggest one design change that could encourage players to remain engaged with the puzzles themselves.
- Adding performance metrics--how many moves they used in an attempt to solve the puzzle. This encourages players to think more carefully as they play the puzzle.

# Q50 Game Development and Game Logic  
You are developing a 2D coin-collection game. The player moves around a level, collects coins, avoids enemies, and must collect all coins before the timer reaches zero. 
The game must also display a results screen when the round ends.  
Answer the following:  
a. Identify at least four variables or attributes that the game needs to track.  
- The player's position
- The player's score (how many coins they've collected, assuming there's a score)
- Enemy positions
- The time left in an instance/round(?) of the game
b. Describe the sequence of events and state changes that should occur when the player collects a coin.
- The player's position changes -> player hitbox collides with coin hitbox -> player collects the coin -> coin disappears -> score increases. This all happens while the time on the timer is decreasing.
c. What condition should determine whether the player wins? 
- The player wins if they collect all the coins before the timer reaches zero and they don't collide with any enemies.
d. What condition should determine whether the player loses?  
- The player loses if they collide with an enemy or fail to collect all coins before the timer runs out.
e. Explain how the game loop supports player movement, collision detection, and updating the timer.
- Movement: The game loop is listening for player input to output a change in the player's position.
- Collision detection: The game loop checks for overlapping entity hitboxes. A collision is said to occur when two hitboxes clip touch or clip into each other.
- Timer updates: the loop calculates a difference in elapsed time and reflects that difference in the in-game timer.
f. Identify one way the game could provide feedback to communicate progress to the player.
- The game could play vfx or sfx or both when they pick up a coin. 

# Q51: Analyze and Improve a Game System  
A developer creates a competitive survival game with the following rules:  
● Every player starts with 100 health.  
● Players collect resources by defeating enemies.  
● Defeating an enemy increases the player's score and gives them additional health.  
● Players can choose between a safe attack and a risky attack.  
● The risky attack has a chance to deal significantly more damage, but it can also fail.  
● Players cannot see their opponents' health or inventory.  
● A player wins when all other players are eliminated.  
After playtesting, the developer notices the following:  
● Players who defeat enemies early gain an increasingly large advantage.  
● Most players stop using the safe attack because the risky attack is more rewarding.  
● Some players feel frustrated because they cannot tell how close their opponents are to  
being eliminated.  
Answer the following:  
a. Identify the feedback loop created by defeating enemies and gaining additional health.  
- A positive feedback loop.
b. Explain why the system may create a dominant strategy.
- The higher expected value from risky attacks makes players more prone to spamming risky attacks.
c. How do the hidden opponent health and inventory create imperfect information?  
- A hidden opponent inventory and health state allows players to create imperfect information by feigning their health state or playing in a way that suggests a highly advantageous item is in their inventory. Hidden game states allows them to mislead other players.
d. Identify one way the developer could introduce more meaningful choices.
- Players could be better rewarded for successfully eliminating the most successful player. This gives players a reason to target the best-performing player. This could lead to alliances with other players to eliminate the best-performing player. Alliances open up opportunities for betrayals and other inter-player schemes.
e. Suggest one change that could improve balance without removing the game's competitive  
nature.  
- Players could be better rewarded for successfully eliminating the most successful player. This gives players a reason to target the best-performing player. This could lead to alliances with other players to eliminate the best-performing player. Alliances open up opportunities for betrayals and other inter-player schemes.
f. Explain how the developer could improve player feedback while preserving some hidden  
information.
- The developers may expose a player's health when they are close enough in proximity and engaged in PVP, this retains player health state secrecy, but resolves the issue of not knowing how close a player is to being eliminated, while preventing frustration from far-away onlookers learning of your health-state.

# Q52: Design a Serious Game Mechanic  
You have been asked to design a short serious game that teaches players how to manage  
limited resources during an emergency.  
Your game must include:  
● A clear goal.  
● Rules and limitations.  
● At least two meaningful player choices.  
● A feedback system.  
● An opportunity for safe failure.  
Answer the following:  
a. Describe the game's goal and intended learning objective.  
- The goal is to last as many days as possible. The game hopes to train the player's ability to manage limited resources during an emergency.
b. Identify two mechanics that would support the learning objective.  
- Mechanic 1: 
	- A player has limited food and water resources and has to ration the food to survive. They can choose how they use the food depending on what they plan to do during that day.
	- A player can choose an activity for the day in hopes of finding more food and water resources, and will make a series of choices that determine the success of finding food and water.
c. Explain how players would receive feedback about their decisions.  
- Captioned graphics and lasting game impact. 
  
  For example, if the player chooses to ration for for multiple days -- it may leave their player character looking skinny. This will impact the game by making their character too weak to perform certain activities.
d. Describe one example of safe failure.  
- The player is presented with a captioned graphic that their player character has died on day `x`. This indicates to them that their decisions helped them survive for `x` days, without having them die in real life to learn this❤️.
e. Explain how you would determine whether the game successfully teaches the intended skill.
- Perhaps I could survey the player(s) before and after to see if their responses changed. The survey may consist of open-ended questions to allow maximal freedom in answering.