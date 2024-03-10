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
### Carpeta
[Arcade_-_Pac-Man_-_Sound_Effects.zip](https://github.com/Pascra/Game-Analysis-Pac-Man/files/14551879/Arcade_-_Pac-Man_-_Sound_Effects.zip)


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



## Game Workflow:
Start and main menu:
In Pac-Man, the user interface (UI) and game workflow are designed to be intuitive and easy to navigate, enhancing the overall player experience. Let's explore the start and main menu images and how they function:

### Start Screen:
   - The start screen typically features the game's title, "Pac-Man," along with colorful graphics and artwork that evoke the game's iconic aesthetic.
   - Players may also see additional information, such as the game's developer (Namco) and publisher (Midway Games), displayed on the start screen.
   - Below the title, players are presented with options to start the game, access settings, view high scores, or exit to the main menu.

### Main Menu:
   - The main menu offers players a range of options to customize their gameplay experience and access various features.
   - Options on the main menu may include:
     - "Start Game": Initiates gameplay and begins a new session of Pac-Man.
     - "Settings": Allows players to adjust game settings such as sound volume, controls, and display preferences.
     - "High Scores": Displays a list of the highest scores achieved by players, providing a competitive element to the game.
     - "Exit": Returns players to the start screen or exits the game entirely, depending on the version.
   - In addition to these options, the main menu may feature vibrant visuals and animations that reflect the game's playful and energetic atmosphere.

### Navigation:
   - Players can navigate the start and main menu images using directional inputs, typically controlled by a joystick or arrow keys on the game controller or keyboard.
   - Once a desired option is highlighted, players can confirm their selection by pressing a designated button, such as "Start" or "Enter."
   - The UI is designed to be user-friendly and accessible, allowing players to quickly and efficiently navigate through menu options and begin playing Pac-Man.

## In game screens:
In-game screens in Pac-Man are designed to provide players with essential information and feedback during gameplay while maintaining a clear and unobtrusive interface. Here's an overview of the key components of in-game screens in Pac-Man:

### Maze Display:
   - The central focus of the in-game screen is the maze itself, where players navigate Pac-Man through a series of interconnected pathways.
   - The maze is populated with pellets, power pellets, fruit, and ghosts, creating a dynamic and challenging environment for players to explore.

### Score Display:
   - A prominent feature of the in-game screen is the score display, which shows the current score accumulated by the player.
   - Points are earned by consuming pellets, eating fruit, and consuming vulnerable ghosts after eating power pellets. The score continually updates as players progress through the game.

### Lives Indicator:
   - Typically located near the score display, the lives indicator shows the number of lives remaining for the player's current session.
   - Pac-Man starts the game with a set number of lives, usually three, and loses a life each time he is caught by a ghost.
   - Losing all lives results in a game over, while earning extra lives through accumulating points provides players with additional opportunities to continue playing.

### Fruit Counter:
   - Some versions of Pac-Man feature a fruit counter, indicating the number of fruit collected by the player during gameplay.
   - Eating fruit awards bonus points and adds an extra layer of challenge and reward to the gameplay experience.

### Power-Up Status:
   - When Pac-Man consumes a power pellet, a visual indicator may appear on the screen to signal the activation of the power-up.
   - This indicator typically shows the remaining duration of the power-up, allowing players to track how much time they have left to consume vulnerable ghosts.

### Ghost Behavior Indicators:
   - In some versions of Pac-Man, additional information may be provided to help players understand the behavior patterns of the ghosts.
   - This information can include indicators showing the current target or movement strategy of each ghost, helping players anticipate their actions and plan their movements accordingly.

## Back to main menu:
Returning to the main menu after encountering a "Game Over" screen in Pac-Man is a common occurrence during gameplay. Here's how it typically works:

### Game Over Screen:
   - When Pac-Man loses all of his lives, players are presented with a "Game Over" screen.
   - The "Game Over" screen typically displays the final score achieved by the player during the session and may also show other relevant information, such as the highest score achieved or options to continue playing.
### Options for Continuation:
   - After viewing the "Game Over" screen, players are typically given the option to continue playing or return to the main menu.
   - Choosing to continue allows players to start a new session of Pac-Man with a fresh set of lives, providing an opportunity to improve their score and progress further through the game.
   - Alternatively, players can opt to return to the main menu to access other features, such as adjusting settings, viewing high scores, or starting a new game.

### Navigation:
   - Players can navigate the options presented on the "Game Over" screen using directional inputs, typically controlled by a joystick or arrow keys on the game controller or keyboard.
   - Once a desired option is highlighted, players can confirm their selection by pressing a designated button, such as "Start" or "Enter."

### Return to Main Menu:
   - Choosing to return to the main menu takes players back to the starting point of the game, where they can access various features and options as described earlier.
   - From the main menu, players can choose to start a new game, adjust settings, view high scores, or exit the game entirely.

When a level or game is completed in Pac-Man, players are typically rewarded with a brief interlude before progressing to the next stage. Here's how it usually unfolds:

## Game/Level completed:
### Level Completion Screen:
   - After successfully clearing a level, players are presented with a level completion screen.
   - The level completion screen may display various elements, such as the player's score for the completed level, any bonus points earned, and possibly a congratulatory message or animation.

### Transition to Next Level:
   - Following the level completion screen, Pac-Man transitions smoothly to the next level or stage of the game.
   - The maze resets with a new arrangement of pellets, power pellets, fruit, and ghosts, presenting players with fresh challenges and opportunities to earn points and progress further.

### Continuation of Gameplay:
   - Once the next level begins, players resume control of Pac-Man and continue their journey through the maze.
   - The difficulty may increase slightly with each successive level, introducing new obstacles, faster ghost movement, and more complex maze layouts to keep the gameplay engaging and challenging.

### Score and Lives Carryover:
   - The player's score and remaining lives typically carry over from one level to the next, allowing them to build upon their progress and strive for higher scores with each subsequent level completed.
   - Accumulating points and earning extra lives throughout the game provides players with additional opportunities to tackle increasingly difficult challenges and achieve higher scores.

## Credits:
In many versions of Pac-Man, especially modern adaptations and re-releases, the game may include a credits sequence. Here's how it typically works:

### Accessing Credits:
   - Players can usually access the credits from the main menu or through a dedicated option in the game's settings or extras menu.
   - Once selected, the game transitions to the credits sequence, displaying information about the individuals and teams involved in creating and developing the game.

### Credits Content:
   - The credits sequence typically includes a list of names and roles for everyone who contributed to the game's development, including designers, programmers, artists, musicians, and more.
   - Additionally, the credits may acknowledge the original creators of Pac-Man, such as Toru Iwatani, the designer of the original arcade game.

### Presentation:
   - The credits are often presented in a visually appealing format, with scrolling text or animated graphics accompanying the list of names and roles.
   - Background music or sound effects may accompany the credits, enhancing the overall experience for players as they view the acknowledgments.

### Appreciation and Recognition:
   - The inclusion of credits in Pac-Man serves as a gesture of appreciation and recognition for the talented individuals and teams whose efforts contributed to the creation and success of the game.
   - It provides players with an opportunity to learn more about the people behind the scenes and gain insight into the creative process behind their favorite games.

## Heads Up Display Analysis:
In Pac-Man, the Heads-Up Display (HUD) provides essential information to players during gameplay, enhancing their understanding of the game state and facilitating strategic decision-making. Let's analyze the components of the HUD and their colors:

### Score Display:
   - Color: Typically displayed in yellow or white.
   - Reasoning: Yellow or white text stands out against the darker background of the maze, ensuring that players can easily see their current score at a glance. These colors also evoke the classic arcade aesthetic of Pac-Man.

### Lives Indicator:
   - Color: Often represented by a series of Pac-Man icons or numeric values, typically in yellow or white.
   - Reasoning: Yellow or white is again chosen for visibility against the maze background. The color continuity with the score display creates a cohesive visual style for the HUD.

### Power-Up Status:
   - Color: When Pac-Man consumes a power pellet, the ghosts turn blue to indicate vulnerability.
   - Reasoning: The color blue is used to contrast with the typical colors of the maze and the ghosts themselves, signaling to players that the power-up is active and that they can consume ghosts for bonus points.

### Ghost Behavior Indicators:
   - Color: In some versions of Pac-Man, additional indicators may display the current behavior or target of each ghost.
   - Reasoning: Different colors may be used to represent distinct ghost behaviors, such as chasing, ambushing, or patrolling. This visual differentiation helps players anticipate ghost movements and plan their strategies accordingly.

### Fruit Counter:
   - Color: Often displayed in a contrasting color such as red or green.
   - Reasoning: Red or green stands out against the maze background and other HUD elements, drawing players' attention to the fruit counter. This color choice also aligns with the vibrant and colorful aesthetic of Pac-Man.

In Pac-Man, the UI navigation map typically follows a structured order, guiding players through various screens and options. Here's the typical flow of UI navigation in Pac-Man:

## UI Navigation Map:
### Start Screen:
   - Players begin their journey at the start screen, which serves as the entry point to the game.
   - Options on the start screen may include starting the game, accessing settings, viewing high scores, or exiting to the main menu.

### Main Menu:
   - From the start screen, players navigate to the main menu to access additional features and options.
   - Options on the main menu typically include:
     - Start Game: Initiates gameplay and begins a new session of Pac-Man.
     - Settings: Allows players to adjust game settings such as sound volume, controls, and display preferences.
     - High Scores: Displays a list of the highest scores achieved by players, providing a competitive element to the game.
     - Exit: Returns players to the start screen or exits the game entirely, depending on the version.

### Gameplay:
   - After starting the game from the main menu, players enter the gameplay mode and control Pac-Man through the maze.
   - During gameplay, players navigate the maze, collect pellets, eat fruit, avoid ghosts, and aim to achieve the highest score possible.

### Game Over Screen:
   - If Pac-Man loses all of his lives during gameplay, players encounter a "Game Over" screen.
   - Options on the "Game Over" screen typically include the choice to continue playing or return to the main menu.

### Continue or Return to Main Menu:
   - If players choose to continue playing after encountering the "Game Over" screen, they restart the game with a fresh set of lives.
   - Alternatively, players can opt to return to the main menu, where they can access various features and options as described earlier.
