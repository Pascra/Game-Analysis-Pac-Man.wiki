# Design:

## Narrative:
Pac-Man's narrative structure is distinct from traditional storytelling, given its nature as an arcade game focused on scoring points. However, the game incorporates narrative elements through its gameplay mechanics. Players control Pac-Man as he navigates maze-like levels, consuming pellets while avoiding ghosts. The pursuit of high scores drives player actions, creating a sense of challenge and accomplishment. Visual and audio cues immerse players in Pac-Man's world, while gameplay progression reflects a journey of skill development and mastery. Despite its unconventional narrative, Pac-Man offers a rich and immersive gaming experience characterized by its timeless appeal and engaging gameplay.
## Analysis levels:
In Pac-Man, the levels, also known as boards or mazes, play a crucial role in shaping the gameplay experience. Each level presents a unique layout of pellets, power pellets, fruit, and enemies, challenging players to navigate the maze while maximizing their score and avoiding ghosts.
### Text sprites
![73388](https://github.com/Pascra/Game-Analysis-Pac-Man/assets/160216424/6a94c011-17e6-45dc-a79f-a6933a2dcf9b)

### Maze parts
![73389](https://github.com/Pascra/Game-Analysis-Pac-Man/assets/160216424/15b1a5c9-3f40-4ed0-aad1-539736d2c5ab)

### General sprites
![52631](https://github.com/Pascra/Game-Analysis-Pac-Man/assets/160216424/213ba7f3-78a6-416f-b879-fa20c030fda3)

### Attract Mode & HUD Assets
![113279](https://github.com/Pascra/Game-Analysis-Pac-Man/assets/160216424/5737c11c-57fa-4c43-8d2f-48a9287fa887)

### All Assets/Palettes
![159361](https://github.com/Pascra/Game-Analysis-Pac-Man/assets/160216424/6a59e03b-b840-4894-9f08-9ab677f4055e)



### Pellets:
   - The primary objective of each level is to consume all the pellets scattered throughout the maze. Regular pellets are worth 10 points each, and there are typically hundreds of them in each level.
   - Consuming all the pellets in a level is necessary to progress to the next stage.

### Power Pellets:
   - Power pellets, also known as energizers, are special items that grant Pac-Man temporary invincibility and the ability to turn the tables on the ghosts.
   - When Pac-Man eats a power pellet, the ghosts turn blue and become vulnerable. During this time, Pac-Man can consume them for extra points.
   - Power pellets are strategically placed throughout the maze, usually in corners or central locations.

### Fruit:
   - Fruit appear periodically in certain levels, typically after a certain number of pellets have been consumed.
   - Eating fruit awards bonus points and adds an extra layer of challenge and reward to the gameplay.
   - The point value of fruit increases with each subsequent level.

### Enemies (Ghosts):
   - The enemies in Pac-Man are iconic and include four ghosts: Blinky (red), Pinky (pink), Inky (cyan), and Clyde (orange).
   - Each ghost has its own unique behavior and movement patterns, adding depth and complexity to the gameplay.
   - Blinky is the most aggressive and will actively pursue Pac-Man. Pinky attempts to ambush Pac-Man by targeting a position four spaces ahead of his current direction. Inky's movement is influenced by both Pac-Man's position and Blinky's, making it unpredictable. Clyde alternates between chasing Pac-Man and wandering aimlessly.

### Ghost Points:
   - Eating ghosts while they are vulnerable from power pellets awards varying point values. The first ghost eaten is worth 200 points, the second 400, the third 800, and the fourth 1600 points.
   - Points earned from eating ghosts contribute significantly to a player's score and can be crucial for achieving high scores.

### Special Ball Abilities:
   - In some versions of Pac-Man, there may be special balls or power-ups that grant additional abilities to Pac-Man.
   - These abilities can include increased speed, temporary invincibility, or other gameplay enhancements.
   - Special balls are often strategically placed and provide players with opportunities to gain an advantage or overcome challenging obstacles.

Overall, the levels in Pac-Man are meticulously designed to offer a balance of challenge, strategy, and reward. By mastering the mechanics of pellet consumption, power pellet usage, and ghost avoidance, players can navigate through each level with skill and precision, striving to achieve the highest score possible while enjoying the timeless gameplay that has made Pac-Man a classic in the world of gaming.

### Early Levels (Beginner)
   - The early levels of Pac-Man are designed to introduce players to the game mechanics gradually.
   - These levels typically feature simple maze layouts with relatively few obstacles and ghosts.
   - The arrangement of pellets and power pellets is straightforward, making it easier for players to navigate the maze and consume all the pellets.

### Intermediate Levels (Moderate Difficulty):
   - As players advance through the game, the levels become more complex, with intricate maze layouts and additional obstacles.
   - Ghost behavior may become more aggressive, with ghosts actively pursuing Pac-Man and coordinating their movements to corner him.
   - Intermediate levels may introduce new elements such as warp tunnels, which allow Pac-Man to teleport from one side of the maze to the other, adding a strategic element to gameplay.

### Advanced Levels (High Difficulty):
   - The advanced levels of Pac-Man pose the greatest challenge to players, featuring highly intricate maze designs and more aggressive ghost behavior.
   - Ghosts may adopt more complex movement patterns, making it difficult for players to predict their actions and evade capture.
   - Advanced levels may also include narrower passageways, dead ends, and other obstacles that require precise maneuvering and strategic planning to overcome.
   - Power pellets and fruit may be placed in more challenging locations, requiring players to take calculated risks to obtain them while avoiding ghosts.

### Bonus Rounds:
   - Interspersed between regular levels are bonus rounds, where players have the opportunity to earn extra points by consuming as many blue ghosts as possible within a limited time frame.
   - Bonus rounds typically feature simplified maze layouts and a higher concentration of power pellets, offering players a brief respite from the main game while still providing a challenge.

### Endless Gameplay:
   - In classic arcade versions of Pac-Man, the game continues indefinitely, with levels repeating in a loop of increasing difficulty.
   - The endless nature of Pac-Man's gameplay ensures that there is always a new challenge to conquer and a high score to beat, keeping players engaged and coming back for more.

## Gameplay:
In Pac-Man, players navigate through maze-like levels, consuming pellets while avoiding ghosts. As the game progresses, levels become increasingly complex, with more aggressive ghost behavior and challenging maze layouts. Players must strategically use power pellets to turn the tables on ghosts and earn bonus points by consuming fruit. The goal is to clear each level by eating all the pellets while maximizing points and avoiding capture by the ghosts. Bonus rounds offer additional challenges and opportunities for high scores. With endless gameplay and progressively increasing difficulty, Pac-Man provides an engaging and timeless gaming experience.

 ## Mechanics:
###  Difficulty:
As players progress through Pac-Man, it can initially make the game feel manageable, especially for experienced gamers. However, as the levels become more challenging, effective concentration becomes crucial. The increasing difficulty, combined with the need for coordinated strategy, can make completing levels significantly harder. This dynamic adds depth to the gameplay experience, requiring players to adapt to overcome obstacles and achieve success in the later stages of the game.

###  Movement:
In Pac-Man, the gameplay is characterized by static maze-like levels where the map doesn't move. Players control Pac-Man, guiding him through the maze to collect pellets and avoid ghosts. Pac-Man's movement is controlled using directional inputs, typically through a joystick or arrow keys. The player can move Pac-Man in four directions: up, down, left, and right.
Pac-Man's movement mechanics are simple yet precise, allowing players to navigate through the maze with ease. 

Conversely, the movement of the ghosts is governed by a set of predetermined AI algorithms, each ghost exhibiting distinct behavior patterns. For example, Blinky, the red ghost, actively pursues Pac-Man, while Pinky, the pink ghost, tries to ambush him by targeting a position ahead of his current direction. Inky and Clyde also have their own unique movement patterns, adding layers of complexity to the gameplay.

The ghosts' movement mechanics add an element of unpredictability to the game, requiring players to anticipate their actions and adjust their strategies accordingly. This interaction between Pac-Man and the ghosts creates dynamic and engaging gameplay experiences, ensuring that each playthrough is both challenging and rewarding.

 ### Lives:
In Pac-Man, respawns occur when Pac-Man loses a life after being caught by a ghost. When Pac-Man loses a life, he respawns at a predetermined location in the maze, typically at the starting point. Players start the game with a set number of lives, typically three, represented by icons at the bottom of the screen. Each time Pac-Man loses a life, one of these icons is lost.

The game ends when Pac-Man loses all of his lives. However, players have the opportunity to earn extra lives by accumulating points throughout the game. For example, reaching certain point thresholds or consuming special items like fruit can grant additional lives.

Respawns and lives add a layer of challenge and consequence to the gameplay, encouraging players to carefully strategize and avoid encounters with ghosts. Additionally, the limited number of lives adds tension and excitement to each playthrough, as players strive to achieve the highest score possible while navigating through increasingly difficult levels.

###  Power-ups:
In Pac-Man, power-ups, known as power pellets or energizers, grant Pac-Man temporary invincibility and the ability to turn the tables on ghosts. When Pac-Man consumes a power pellet, the ghosts turn blue and become vulnerable and edible for precisely 10 seconds . During this time, Pac-Man can consume the ghosts for extra points. Power pellets are strategically placed throughout the maze, typically in corners or central locations, offering players opportunities to gain an advantage and overcome challenging situations.

### Points:
In Pac-Man, scoring points is central to gameplay. Players earn points by consuming pellets, eating fruit, and consuming vulnerable ghosts after eating power pellets. Each regular pellet is worth 10 points, while fruit varies in point value. Eating ghosts awards increasing points: 200 for the first, 400 for the second, 800 for the third, and 1600 for the fourth. Accumulating points is essential for achieving high scores and advancing through the game's levels. The score is displayed prominently on the screen, providing players with a constant measure of their progress and performance.

 ### Controls:
In Pac-Man, players control the titular character using directional inputs. Typically, these inputs are provided through a joystick or arrow keys on the game controller or keyboard. Players can move Pac-Man in four directions: up, down, left, and right. The controls are simple yet responsive, allowing players to navigate Pac-Man through the maze with precision. Mastering the controls is essential for evading ghosts, collecting pellets, and maximizing points as players strive to clear each level and achieve high scores.




## Link
Sprites [(https://www.spriters-resource.com/arcade/pacman/)](https://www.spriters-resource.com/arcade/pacman/)
