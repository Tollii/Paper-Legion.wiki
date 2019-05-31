<img src="https://gitlab.stud.iie.ntnu.no/andrtoln/systemutvikling-team17/raw/master/src/attachments/charts/Use_case.png">


# Use-Cases in text

| UC1 - Signup | Sign up account for using application |
| --- | --- |
| Goal | To let people register as users. |
| Participant | User |
| Pre-Condition | User has no account already User chose a username not in use already| 
| Post-Condition | User has created an account Is given access to the gameIs able to login| 
| Main flow | User is able to register with their credentials. | 
| Side flow | UC2 - User is notified on registration if the username they want to register is already in use.| 
| Exceptions | UC3 - User forgot password, and will be able to retrieve it. | 
| Additional information  | None | 

| UC4- Login | Login to account, and can start using application |
| --- | --- |
| Goal | To let people login to the application, and is given access to the game. |
| Participant | User |
| Pre-Condition |User has account already No errors in username or password | 
| Post-Condition | Is given a menu with choices like statistics and matchmaking or settings. Is given access to the game.| 
| Main flow | User puts in credentials, and is able to login to the game menu. | 
| Side flow | None| 
| Exceptions | UC3 - User forgot password, and will be able to retrieve it. | 
| Additional information  | None | 

| UC5 - View Stats | Views of past game statistics |
| --- | --- |
| Goal | To let people login to the application, and is given access to the game. |
| Participant | User |
| Pre-Condition |User has logged in. User chose to view statistics. User have to play at least one game to have information in the statistics menu. | 
| Post-Condition | User is returned to the main menu | 
| Main flow | User can view statistics by pressing the Statistics button, and is then able to have access to past games statistics, ranking etc. | 
| Side flow | None | 
| Exceptions | None | 
| Additional information  | None | 

| UC6 - Matchmaking | Can find games or create games|
| --- | --- |
| Goal | Is given statistics of past games, and see their win/loss percentage and ranking.. |
| Participant | User |
| Pre-Condition | User has logged in. User chose to find game. User either joined or created their own game. | 
| Post-Condition | At least 2 players has to join the same game to be able to play.Both users has to agreed to start game. | 
| Main flow | Users can find games already created, or create their own for others to join. When two players have joined the same game, both users have to signal that they are ready to play before the game start. | 
| Side flow | None | 
| Exceptions | UC7 - No games available, user can create his own game and other people can join him/her. | 
| Additional information  | None | 

| UC8 - Start game | Start game and deploy units |
| --- | --- |
| Goal | Game is initialised and set up. |
| Participant | Player vs Player |
| Pre-Condition | Two users has joined and started a game together. The game has just started.| 
| Post-Condition | Players have deployed units. | 
| Main flow | Game has started and now players can deploy their units on the map, and after both players have placed their units the game starts and is turn based. | 
| Side flow | None | 
| Exceptions | None | 
| Additional information  | None | 

| UC9 - Move Unit | Moves a unit |
| --- | --- |
| Goal | Move a unit. |
| Participant | Player vs Player |
| Pre-Condition | Two users has joined and started a game together. Both players have their units deployed. It is players turn.| 
| Post-Condition | Player has moved their unit in a legal matter. User can choose to attack or end turn. The unit type can move desired move. | 
| Main flow | When it is a players turn they can move their unit around the map, and either end their turn or attack before their turn is ended. | 
| Side flow | None | 
| Exceptions | None | 
| Additional information  | Player can end their turn after moving. UC11. | 


| UC10 - Attack with unit | Attack with unit |
| --- | --- |
| Goal | Attack another players unit.|
| Participant | Player vs Player |
| Pre-Condition | Two users has joined and started a game together. Both players have their units deployed. It is players turn.| 
| Post-Condition | Next players turn | 
| Main flow | When it is a players turn they can move their unit around the map, and either end their turn or attack before their turn is ended. | 
| Side flow | UC11 - If a player attacks another players units, then UC11 is automatic, which means it is the next players turn. | 
| Exceptions | None | 
| Additional information  | UC 11 - End turn. Player can end turn before attacking. | 




