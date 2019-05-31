<h1>ER-diagram and other database documentation</h1>
<img src="https://gitlab.stud.iie.ntnu.no/andrtoln/systemutvikling-team17/raw/master/src/attachments/charts/ER_diagram.png">


<h2>Explanation for some of the less obvious variables:</h2>

<b>Users</b>: <br>
online_status: tinyint, to explain if the user is already logged in or not, to avoid multiple people on the same account at the same time

<b>Matches</b>: <br>
surrendered: contains the player_id of a player if they surrender

Player1_ready: player1 is done with placement phase and is ready to play

player2_ready: same as above, but for player2

obstacle_amount: an integer of the amout of obstacles created. There to compare to a count of the obstacles in Obstacles. So that player1, the player that does not initilize the obstacles. Knows that all are in place in the Obstacles table

password: custom matches can have passwords, not hashed since it is not of importance

<b>Unit_types</b>: <br>
defence_multiplier: divides attack by this number, so damage is not constant for all units

<h2>Note:</h2>
The reason we connect Turn and Pieces directly to Users, instead of through Matches is that they only utilize one of the players in the match, but matches store both players. So for simplicity we refer directly to User. We ensure that the the player_id’s are correct by only using values retrieved from Matches using the correlated match_id.