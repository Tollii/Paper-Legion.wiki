# Database Project <br> Vision Document 
### Version 1.1

## Revision History
<table>
  <tr>
   <td><strong>Date</strong>
   </td>
   <td><strong>Version</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Author</strong>
   </td>
  </tr>
  <tr>
   <td>20/02/2019
   </td>
   <td><1.0>
   </td>
   <td>First Draft
   </td>
   <td>Joakim Moe Adolfsen, Thomas Bakken Moe
   </td>
  </tr>
  <tr>
   <td>21/02/2019
   </td>
   <td><1.0.1>
   </td>
   <td>Small corrections and comments
   </td>
   <td>Andreas Tolnes
   </td>
  </tr>
  <tr>
   <td>24/02/2019
   </td>
   <td><1.0.2>
   </td>
   <td>Spell checking and small additions
   </td>
   <td>Thomas Bakken Moe
   </td>
  </tr>
  <tr>
   <td>27/02/2019
   </td>
   <td><1.0.3>
   </td>
   <td>Final draft revisions
   </td>
   <td>Joakim Moe Adolfsen, Thomas Bakken Moe, Andreas Tolnes, Jon Åby Bergquist, Kristoffer Vanebo, Eric Younger
   </td>
  </tr>
<tr>
   <td>18/03/2019
   </td>
   <td><1.0>
   </td>
   <td>Corrections and revisions as according to the client meeting 
   </td>
   <td>Joakim Moe Adolfsen, Jon Åby Bergquist
   </td>
  </tr>
</table>

## Table of contents 
1. [Introduction](#introduction)
    1. [References](#references)
2. [Positioning](#positioning)
    1. [Problem Statement](#problemstatement)
    2. [Production Position Statement](#productionstatement)
3. [Project Goals](#projectgoals)
    1. [Efficiency Goals](#efficiencygoals)
    2. [Result Goals](#resultgoals)
    3. [Process Goals](#processgoals)
4. [User Descriptions](#userdescriptions)
    1. [User Summary](#usersummary)
    2. [User Environment](#userenvironment)
    3. [User Needs](#userneeds)
5. [Product Overview](#productoverview)
    1. [Product Perspective](#productperspective)
    2. [Assumptions and Dependencies](#assumptionsanddependencies)
    3. [Risk Analysis](#riskanalysis)
    4. [Stakeholders](#stakeholders)
    5. [Cost, pricing and Benefits](#costpricingbenefits)
6. [Product Features](#productfeatures)
    1. [Features](#features)
    2. [Game Overview](#gameoverview)
7. [Requirements](#requirements)
    1. [Operational Requirements](#operationalrequirements)
    2. [Technical Requirements](#technicalrequirements)
    3. [Process Requirements](#processrequirements)
    3. [Usability Requirements](#usabilityrequirements)

<a name="introduction"> <h2> 1. Introduction </h2></a>
<p> 
This document will outline the needs and features of the database project in the subject “TDAT 1006 - Systemutvikling 1 med databaseprosjekt”.

The project involves creating a multiplayer game where each player can log in and play on separate machines. The game will be made as a standalone Java application and use a MySQL database to store game state and game history. Part of the assignment is also to display good practices by correctly using hashing, salting, prepared statements, connection pooling and program testing.
</p>
<a name="references"> <h3> 1.1 References </h3> </a>
<p>
[Project assignment](https://drive.google.com/open?id=15uBuEcCFeNY4Q1O-ZUE1VBIS5ZmiySrr)
</p>

<a name="positioning"> <h2> 2. Positioning </h2> </a>
<a name="problemstatement"> <h3> 2.1 Problem Statement </h3> </a>
<p>
The project is not aiming to solve a current problem, but rather to be an educational exercise and train the team in executing similar projects in the future.

The assignment given is detailed under the requirements chapter. We have chosen to solve the assignment given to us by making a turn based tactics game.

The game involves placing the x-number of pieces strategically and knocking out all of the opponent's pieces. The game has several components that makes the game dynamic; Each of the player’s pieces is different and has its own behaviour and ability. And each turn, consists of a movement phase and a attack phase. Which means that when it is a players turn, they can move and attack within the same move.
</p>
<a name="productionstatement"> <h3> 2.2 Product Position Statement </h3> </a>
<table>
  <tr>
   <td>For
   </td>
   <td><em>People interested in games.</em>
   </td>
  </tr>
  <tr>
   <td>Who
   </td>
   <td><em>Are interested in a casual, tactical game experience</em>
   </td>
  </tr>
  <tr>
   <td>The (Product Name)
   </td>
   <td><em>is a standalone Java application</em>
   </td>
  </tr>
  <tr>
   <td>That
   </td>
   <td><em>allows users to log in, engage in multiplayer games</em>
   </td>
  </tr>
</table>

<a name="projectgoals"> <h2> 3. Project Goals </h2> </a>
<a name="resultgoals"> <h3> 3.2 Result Goals </h3> </a>
<ul>
<li>Create a functioning standalone Java application that is able to play a game between two computers. </li>
<li>Create a multiplayer game with the technical knowledge learned in this course.</li>
<li>Schedule an efficient workflow for a long-form project.</li>
</ul>
<a name="processgoals"> <h3> 3.3 Process Goals </h3> </a>
<ul>
<li>Cooperation Training.</li>
<li>Increase competence with Java and Database integration.</li>
<li>Increase competence with using UML diagrams.</li>
<li>Pass the subject.</li>
</ul>

<a name="userdescriptions"> <h2> 4. User Descriptions </h2> </a>
<a name="usersummary"> <h3> 4.1 User Summary </h3> </a>
<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Role</strong>
   </td>
  </tr>
  <tr>
   <td>Player
   </td>
   <td>The average user of the system.
   </td>
   <td>Register him-/herself as a user. Play the game
   </td>
  </tr>
</table>
<a name="userenvironment"> <h3> 4.2 User Environment </h3> </a>
<p> The game is run in a standalone application. </p>
<a name="userneeds"> <h3> 4.3 User Needs </h3> </a>
<table>
  <tr>
   <td><strong>Need</strong>
   </td>
   <td><strong>Priority</strong>
   </td>
   <td><strong>Related to</strong>
   </td>
   <td><strong>Proposed Solution</strong>
   </td>
  </tr>
  <tr>
   <td>Register as User
   </td>
   <td>High
   </td>
   <td>Sign-in
   </td>
   <td>Sign-up with email. The user's password is sent via email
   </td>
  </tr>
  <tr>
   <td>Login 
   </td>
   <td>High
   </td>
   <td>Sign-in
   </td>
   <td>The user can login with his/her credentials
   </td>
  </tr>
  <tr>
   <td>Change Password
   </td>
   <td>Med
   </td>
   <td>Sign-in
   </td>
   <td>When logged in user has the option to change his/her password
   </td>
  </tr>
  <tr>
   <td>Reset Password
   </td>
   <td>Med
   </td>
   <td>Sign-in
   </td>
   <td>The user's password is changed to a temporary one and is sent to the user's email.
   </td>
  </tr>
  <tr>
   <td>Matchmaking
   </td>
   <td>High
   </td>
   <td>Game
   </td>
   <td>Display online users. Send an invite to players to start a game. 
   </td>
  </tr>
  <tr>
   <td>Match setup
   </td>
   <td>High
   </td>
   <td>Game
   </td>
   <td>Show the game map. Let users choose units.
   </td>
  </tr>
  <tr>
   <td>Play the game
   </td>
   <td>High
   </td>
   <td>Game
   </td>
   <td>Play the main game without critical errors
   </td>
  </tr>
  <tr>
   <td>Saving the game
   </td>
   <td>Low
   </td>
   <td>Game
   </td>
   <td>Have a game ID that can be used to set up the game from the last saved state.
   </td>
  </tr>
  <tr>
   <td>View statistics
   </td>
   <td>Low
   </td>
   <td>Game
   </td>
   <td>Show statistics about the games won, etc.
   </td>
  </tr>
  <tr>
   <td>Communicate with the other player
   </td>
   <td>Low
   </td>
   <td>Game
   </td>
   <td>Have a chat system that either works through the database or through a direct connection.
   </td>
  </tr>
</table>

<a name="productoverview"> <h2> 5. Product Overview </h2> </a>
<a name="productperspective"> <h3> 5.1 Product Perspective </h3> </a>
<img src="https://gitlab.stud.iie.ntnu.no/andrtoln/systemutvikling-team17/raw/master/src/images/Diagram.png">
<a name="assumptionsanddependencies"> <h3> 5.2 Assumptions and Dependencies </h3> </a>
<ul>
<li>The database is provided by NTNU.</li>
<li>Total time dedicated to the project is 11 weeks (150 hours per team member, including time for presentations).</li>
</ul>
<a name="riskanalysis"> <h3> 5.3 Risk Analysis </h3> </a>
<table>
  <tr>
   <td><strong>Number</strong>
   </td>
   <td><strong>Risk</strong>
   </td>
   <td><strong>Probability (0-10)</strong>
   </td>
   <td><strong>Severity (0-10)</strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>The visual design part of the project is largely unknown to the team. This could mean much time is used on trial and error. 
   </td>
   <td>9
   </td>
   <td>2
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>As we are a relatively small team anything that removes a member from the team, or team issues in general would slow down the development.
   </td>
   <td>1
   </td>
   <td>6
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>Making a game is relatively new territory for the team. There might be unforeseen difficulties that will hamper the development.
   </td>
   <td>9
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>Communications between two clients are also relatively new for the team. The requirements for communication are not too strict due to the turn-based nature of the game. However, it might still prove to be difficult.
   </td>
   <td>6
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>Bugs in the software could cause delays for the project timeline.
   </td>
   <td>8
   </td>
   <td>2
   </td>
  </tr>
</table>
<img src="https://gitlab.stud.iie.ntnu.no/andrtoln/systemutvikling-team17/raw/master/src/images/Risk%20Analysis.png"> 

<a name="stakeholders"> <h3> 5.4 Stakeholders </h3> </a>
<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Requirements</strong>
   </td>
  </tr>
  <tr>
   <td>The team
   </td>
   <td>The people making the project
   </td>
   <td>Define the scope of the project.
<p>
Plan the execution of project.
<p>
Write documentation of the process.
   </td>
  </tr>
  <tr>
   <td>The clients (Teachers)
   </td>
   <td>The people the project is made for
   </td>
   <td>Set project requirements.
<p>
Advise during the process.
   </td>
  </tr>
</table>


<a name="costpricingbenefits"> <h3> 5.5 Cost, Pricing and Benefits </h3> </a>
<p> 
The team consists of six members with an hourly wage of NOK 1300. It is estimated that each member will spend approx. 150 hours of work on this project plus/minus 10%. 
</p>
<table>
  <tr>
   <td>
   </td>
   <td><strong>Hours</strong>
   </td>
   <td><strong>NOK per member</strong>
   </td>
   <td><strong>NOK in total</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Best case</strong>
   </td>
   <td>135
   </td>
   <td>175.500 kr
   </td>
   <td>1.053.000 kr
   </td>
  </tr>
  <tr>
   <td><strong>Average</strong>
   </td>
   <td>150
   </td>
   <td>195.000 kr
   </td>
   <td>1.170.000 kr
   </td>
  </tr>
  <tr>
   <td><strong>Worst case</strong>
   </td>
   <td>165
   </td>
   <td>214.500 kr
   </td>
   <td>1.287.000 kr
   </td>
  </tr>
</table>

<a name="productfeatures"> <h2> 6. Product Features </h2> </a>
<a name="features"> <h3> 6.1 Features </h3> </a>
<p>
The table underneath shows a first draft of the features included in the game. Changes might occur during development.
</p>
<table>
  <tr>
   <td><strong>Login</strong>
   </td>
   <td>The first thing to appear is the login screen. There is also an option to create a new user or reset the password. Registration requires an e-mail address, username, and a password. Login will only require a username and a password. Stored passwords will be hashed.
   </td>
  </tr>
  <tr>
   <td><strong>Main Menu</strong>
   </td>
   <td>After logging in, the user is shown a list of online users. Selecting a user gives the option to invite them to a game. There is also info about the user's current statistics. A button will open the options for the game.
   </td>
  </tr>
  <tr>
   <td><strong>Options</strong>
   </td>
   <td>Allows the user to change the password. Other technical options can be shown here. 
   </td>
  </tr>
  <tr>
   <td><strong>Match setup</strong>
   </td>
   <td>Once an invite has been accepted, the users are taken to a match setup screen. Here they can choose their units and see the map they will be playing on.
   </td>
  </tr>
  <tr>
   <td><strong>Game</strong>
   </td>
   <td>Players are taken into the game. The game is turn-based. Each player can move a piece each turn. There are different unit types that have different abilities. Victory is achieved by eliminating all the opponent's units. There is a button to surrender/leave the game.
   </td>
  </tr>
  <tr>
   <td><strong>Post-game</strong>
   </td>
   <td>Once the game has ended, the users will be shown a victory/defeat screen and then taken back to the main menu.
   </td>
  </tr>
</table>

<a name="gameoverview"> <h3> 6.2 Game overview </h3> </a>
The game itself is a two-player turn based tactics game. The game can be divided into: the planning phase, movement phase and action phase. 

Planning phase. At the start of the game the players are represented a gridmap that represents the battlefield. During this phase each player can select which unit types to use in the game. They are restricted by a sum of in-game currency, and each unit has a seperate cost. Once both players have finished their planning, the game begins. 

Movement phase. A player can choose any of their unit and move them around the board. Each unit has a movement range that dictates how far they can move. 

Action phase. After the movement phase, the player can choose to attack with their units. Each unit has an attack value that is used to remove health from the attacked unit. A unit dies when it has no more health left. Each unit will also have unique abilities that can be activated in this phase. 
The movement and action phase constitutes one turn. The players take turns back and forth until one player has no more units left or concedes the game. 

<a name="requirements"> <h2> 7. Requirements </h2> </a>
<p>
The requirements for the project is stated in the [project assignment](https://drive.google.com/open?id=15uBuEcCFeNY4Q1O-ZUE1VBIS5ZmiySrr).
<a name="operationalrequirements"> <h3> 7.1 Operational Requirements </h3> </a>
<p> 
The task given by the client is to create a multiplayer game where each player uses their own laptop to play. Each player should have a personal account and should log on with a username and password.
The game shall not have any animated graphics, but can use static graphics in the form of
images, icons, charts and drawn objects like maps and so on.
</p>
<a name="technicalrequirements"> <h3> 7.2 Technical Requirements </h3> </a>
<ul>
<li>The game must be made as a standalone Java application.</li>
<li>Use the MySQL database at the university to store game state and game history/statistics.</li>
<li>User passwords should be hashed and salted. Find theory and examples of this online.</li>
<li>Use PreparedStatement when making database calls to prevent SQL injection.</li>
<li>Use a connection pool with one connection (or more if you have multiple threads). This is to improve performance and avoid using too many database connections. Find theory and examples of this online.</li>
<li>Test all the classes that define the game logic with JUnit (be sure to isolate the game logic in dedicated classes instead of spreading this around). </li>
</ul>
<a name="processrequirements"> <h3> 7.3 Process Requirements </h3> </a>
<p>
There are some requirements set as to how the project should be completed. There will be two team meetings with the client and a final presentation at the completion of the project. 

The project will be carried out in three iterations. The results of the two first iterations are
presented in the first two team meetings. The result of the third will be presented in the project’s final
presentation. 
</p>
<table>
  <tr>
   <td>Iteration
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>In the 1st iteration, the focus is on the vision and requirements. The goal here is to make an early game prototype using BalsamiQ and perform a usability test using the prototype with users outside of the team. The test is for both the user interaction and if the game is engaging. 
<p>
This prototype will be presented at the first team meeting along with the vision document and the first version of the domain model, which is essential in explaining the game concepts.
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>In the 2nd iteration, the focus is on making an MVP (Minimum Viable Product) using
<p>
Java. This is a prototype, with just enough functionality to make the game playable. This
<p>
prototype should also be (usability) tested. 
<p>
This prototype will be presented at the second team meeting along with the first version of the requirements documentation WIKI.
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>In the 3rd iteration, the focus is on finishing the game and all the documentation.
   </td>
  </tr>
</table>

<a name="usabilityrequirements"> <h3> 7.4 Usability Requirements </h3> </a>
It is required for each iteration of the project to be user tested. The tester should be someone outside of the team and preferably someone outside of the course. The user should be given some simple tasks and it will be noted what they do successfully or incorrectly. The user is also helpful to give feedback to the team.