## DOM Elements
* sectionRestart - The restart section element in the HTML file
* sectionSelectAttack - The select attack section element in the HTML file
* petSelectButton - The button for selecting a pet element in the HTML file
* restartButton - The restart button element in the HTML file
* sectionSelectPet - The select pet section element in the HTML file
* playerPet - The player's pet element in the HTML file
* enemyPet - The enemy pet element in the HTML file
* spanPlayerVictories - The player victories span element in the HTML file
* spanEnemyVictories - The enemy victories span element in the HTML file
* notification - The result notification element in the HTML file
* attacksPlayer - The player's attacks element in the HTML file
* attacksEnemy - The enemy's attacks element in the HTML file
* cardsContainer - The cards container element in the HTML file
* attacksContainer - The attacks container element in the HTML file
* sectionViewMap - The view map section element in the HTML file
* map - The map canvas element in the HTML file

## Variables
* playerid - The ID of the player's selected pet
* enemyid - The ID of the enemy's selected pet
* mokepones - An array of the player's selected pet's attacks
* enemyMokepones - An array of the enemy's selected pet's attacks
* playerAttack - An array of the player's selected attacks
* enemyAttack - An array of the enemy's selected attacks
* mokeponesOption - The option for selecting a pet
* attacksOption - The option for selecting an attack
* inputHipodoge - The input for the Hipodoge pet
* inputCapipepo - The input for the Capipepo pet
* inputRatigueya - The input for the Ratigueya pet
* playerPetName - The name of the player's selected pet
* playerPetObject - The object for the player's selected pet
* attacksEnemyPet - The attacks of the enemy's pet
* fireButton - The fire button for selecting an attack
* waterButton - The water button for selecting an attack
* earthButton - The earth button for selecting an attack
* buttons - An array of buttons for selecting an attack
* indexPlayerAttack - The index of the player's selected attack
* indexEnemyAttack - The index of the enemy's selected attack
* playerVictories - The number of victories for the player
* enemyVictories - The number of victories for the enemy

## Canvas
* canvas - The 2D context of the map canvas element
* interval - The interval for the map animation
* mapBackground - The image used as the background of the map canvas
* desiredHeight - The desired height of the map canvas
* mapWidth - The width of the map canvas, limited to 350 pixels

This section sets up a 2D rendering context for a canvas element on an HTML page, using the map.getContext('2d') method. The context is stored in the canvas variable.

The script also declares an interval, a background image for the map, and some variables for controlling the height and width of the canvas.

The background image is loaded from a file 'assets/img/webp/mokemap.webp' and stored in the mapBackground variable. The desired height of the canvas is then calculated based on the width and aspect ratio of the background image.

The width of the canvas is set to either window.innerWidth - 20 or maxMapWidth (350), whichever is smaller. The height of the canvas is set to desiredHeight.

Finally, the width and height of the canvas are set to the calculated values using the map.width and map.height properties.

## Mokepones
A Mokepon is a custom object type representing a mythical creature with various attributes, such as name, image, number of lives, and attacks. This code defines a JavaScript script for creating and managing Mokepons. 

The Mokepon class is defined using the class syntax, with a constructor method that takes several parameters for initializing a new Mokepon object. The constructor sets the following properties: name, image, lives, attacks, width, height, x and y position, mapImage, and speedX and speedY movement values.

The drawMokepon method is a member of the Mokepon class, and is used to render a Mokepon on a 2D canvas context by drawing its mapImage at its x and y position, with a specified width and height.

Three specific Mokepons, hipodoge, capipepo, and ratigueya, are created using the Mokepon class and its constructor.

A number of attack lists, representing different types of attacks that a Mokepon can perform, are also defined. These lists are then assigned to the attacks property of each Mokepon.

Finally, the Mokepons are added to an array mokepones.

## Game Sequence
* Displaying the game options to the user
* Selecting the player's pet
* Validating the player's pet
* Showing the player's available attacks
* Allowing the player to select the attacks they want to use
* Sending the selected attacks to the server

## NodeJS Implementation
The main branch includes an index.js file. This file includes a server-side JavaScript code using the Express framework. The code starts by requiring the Express and Cors packages, creating an instance of Express, and setting up middleware to use JSON and serve static files.

A player array is declared, which will store instances of the Player class, which has id, mokepon, x, y, and attacks properties. The 

Mokepon class, which has a name property, is also defined.

The code sets up the following endpoints:

1. GET '/join': generates a random id and creates a new Player instance with the id and adds it to the player array. The response will be the player's id.
2. POST '/mokepon/:playerid': assigns the mokepon to the player with the matching playerid.
3. POST '/mokepon/:playerid/position': updates the player's position with the matching playerid. Returns an object with the enemies array, which is all the players in the player array except the player with the matching playerid.
4. POST '/mokepon/:playerid/attacks': assigns the attacks to the player with the matching playerid.
5. GET '/mokepon/:playerid/attacks': returns an object with the attacks array of the player with the matching playerid.

Finally, the code starts the Express server on port 8080 and logs some messages to the console to show that the server has started successfully.