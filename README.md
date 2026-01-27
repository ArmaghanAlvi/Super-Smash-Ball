<!-- TITLE AND SHORT DESCRIPTION -->
<div align="center">
  <h1 align="center">Super-Smash-Ball</h1>
  <p>A 2D ball smash game based on Super Smash Bros.</p>
  <img src="README_logo.png" alt="Logo" width="1300" height="600">
  <a href="https://super-smash-ball-v-11--armaghanalvi1.replit.app/">
    <p >Link to Game</p>
  </a>
</div>
<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#project-overview">Project Overview</a></li>
    <li><a href="#features-and-classes">Features and Classes</a></li>
    <li><a href="#lessons">Lessons</a></li>
    <li><a href="#built-with">Built With</a></li>
    <li><a href="#acknowledgements">Acknowledgements</a></li>
  </ol>
</details>


## Project Overview
This project was made in 2022 as the final for my Video Game Design class in high school. The requirements were to show a basic level of mastery with Java Processing and use various
aspects of the language to create a functioning game. I created most of the game in that year before submitting. Over the next two years, however, I revisted it and updated it to 
improve the game's physics mechanics and general quality. 

The game is a simple multi-player game, where a few people use the same keyboard to battle on a variety of different stages. The launch system is based on damage percentages, just
like the real Super Smash Bros, although there is only one attack input. Once only one person remains alive, they win. The game sends the players back to the stage selection screen to play again.

### Built with
**Languages used:** Java Processing, HTML, CSS  
Note: the HTML and CSS were used to allow the use of Java Processing in the Java file, and to display the results on a canvas.


## Features, Functions, and Classes
Key Control: Uses `keyPressed()` and `keyReleased()` functions along with `switch`, `case:` to register different key imputs

Color-changing title screen: the fading, cycling colors of the background are set up in the `cycleBackground()` function, which uses the millis() function, PI, the sin() function, 
and colorMode(HSB, 2.0). This allows for the background to fade through a cycle of colors.

`setup()` function: this is where the display window is established, as well as where all Buttons, Platform, and Sprite objects are created

`draw()` function: this function is where the program runs, essetntially. it is a long if, elif, else statement, which uses the `scene` variable to determine which screen to display.
It uses many other functions to support these scenes and their puproses.

`platIntersect()` function: Checks if a player/ball is intersecting with a platform

`ballIntersect()` function: Checks if a player/ball is intersecting another player/ball

`deathCheck()` function: Checks how many players are alive, and whether to trigger the win screen

`button` class: allows the creation and manipulation of various button objects, from forward and back buttons, to tage selection buttons

`Sprite` class: allows the creation and manipulation of Sprite (player) objects. Manages things like the displying of the Sprite objects and updating of the objects' positions, which includes all of the game's physics (gravity, air resistence, friction).

`Platform` class: allows te creation and mainuplation of Platform objects - these objects make up each of the different levels, and are created at the beginning, when the program starts



## Lessons
This project helped me learn much of the logic for dealing with Java, as well as object oriented programming in general. It also taught me how to approach a completely
different type of program than the python game I'd made earlier that year.


## Acknowledgements
This project was made on replit.com. 


