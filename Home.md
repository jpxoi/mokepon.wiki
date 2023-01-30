## DOM Elements
* `sectionRestart` - The restart section element in the HTML file
* `sectionSelectAttack` - The select attack section element in the HTML file
* `petSelectButton` - The button for selecting a pet element in the HTML file
* `restartButton` - The restart button element in the HTML file
* `sectionSelectPet` - The select pet section element in the HTML file
* `playerPet` - The player's pet element in the HTML file
* `enemyPet` - The enemy pet element in the HTML file
* `spanPlayerVictories` - The player victories span element in the HTML file
* `spanEnemyVictories` - The enemy victories span element in the HTML file
* `notification` - The result notification element in the HTML file
* `attacksPlayer` - The player's attacks element in the HTML file
* `attacksEnemy` - The enemy's attacks element in the HTML file
* `cardsContainer` - The cards container element in the HTML file
* `attacksContainer` - The attacks container element in the HTML file
* `sectionViewMap` - The view map section element in the HTML file
* `map` - The map canvas element in the HTML file

## Variables
* `playerid` - The ID of the player's selected pet
* `enemyid` - The ID of the enemy's selected pet
* `mokepones` - An array of the player's selected pet's attacks
* `enemyMokepones` - An array of the enemy's selected pet's attacks
* `playerAttack` - An array of the player's selected attacks
* `enemyAttack` - An array of the enemy's selected attacks
* `mokeponesOption` - The option for selecting a pet
* `attacksOption` - The option for selecting an attack
* `inputHipodoge` - The input for the Hipodoge pet
* `inputCapipepo` - The input for the Capipepo pet
* `inputRatigueya` - The input for the Ratigueya pet
* `playerPetName` - The name of the player's selected pet
* `playerPetObject` - The object for the player's selected pet
* `attacksEnemyPet` - The attacks of the enemy's pet
* `fireButton` - The fire button for selecting an attack
* `waterButton` - The water button for selecting an attack
* `earthButton` - The earth button for selecting an attack
* `buttons` - An array of buttons for selecting an attack
* `indexPlayerAttack` - The index of the player's selected attack
* `indexEnemyAttack` - The index of the enemy's selected attack
* `playerVictories` - The number of victories for the player
* `enemyVictories` - The number of victories for the enemy

## Canvas
* `canvas` - The 2D context of the map canvas element
* `interval` - The interval for the map animation
* `mapBackground` - The image used as the background of the map canvas
* `desiredHeight` - The desired height of the map canvas
* `mapWidth` - The width of the map canvas, limited to 350 pixels

This section sets up a 2D rendering context for a canvas element on an HTML page, using the `map.getContext('2d')` method. The context is stored in the canvas variable. The script also declares an interval, a background image for the map, and some variables for controlling the height and width of the canvas.

The background image is loaded from a file `'assets/img/webp/mokemap.webp'` and stored in the `mapBackground` variable. The desired height of the canvas is then calculated based on the width and aspect ratio of the background image.

The width of the canvas is set to either `window.innerWidth - 20` or `maxMapWidth (350)`, whichever is smaller. The height of the canvas is set to `desiredHeight`.

Finally, the width and height of the canvas are set to the calculated values using the `map.width` and `map.height` properties.

## Mokepones
A Mokepon is a custom object type representing a mythical creature with various attributes. This code defines a JavaScript script for creating and managing Mokepons. 

The `Mokepon` class is defined using the class syntax, with a constructor method that takes several parameters for initializing a new Mokepon object. The constructor sets the following properties: `name`, `image`, `lives`, `attacks`, `width`, `height`, `x` and `y` position, `mapImage`, and `speedX` and `speedY` movement values.

The drawMokepon method is a member of the `Mokepon` class, and is used to render a Mokepon on a 2D canvas context by drawing its `mapImage` at its `x` and `y` position, with a specified width and height.

Three specific Mokepons, `hipodoge`, `capipepo`, and `ratigueya`, are created using the `Mokepon` class and its constructor.

A number of attack lists, representing different types of attacks that a Mokepon can perform, are also defined. These lists are then assigned to the `attacks` property of each Mokepon.

Finally, the Mokepons are added to an array `mokepones`.

## Game Sequence
* Displaying the game options to the user
* Selecting the player's pet
* Validating the player's pet
* Showing the player's available attacks
* Allowing the player to select the attacks they want to use
* Sending the selected attacks to the server

The game starts with an event listener added to the `window` object that listens for the load event. When the load event is triggered, it calls the `startGame()` function to start the game.

### startGame()
The `startGame` function is the main function that is called when the page is loaded. It sets up the game interface by hiding certain sections and displaying others, and initializing various elements such as the options for selecting pets, the map, and the attack buttons. It then calls the `joinGame` function to join the game, and the `attackSequence` function to enable the attack buttons to be clicked.

### joinGame()
The `joinGame` function is called by the `startGame` function. It makes a `fetch` request to the URL `http://Jean-Pauls-MacBook-Air.local:8080/join` to join the game. If the request is successful, the function logs the answer to the console and sets the `playerid` variable to the answer.

### selectPlayerPet()
The `selectPlayerPet` function is called when the player clicks the "Select Pet" button. It checks which radio button is selected and sets the `playerPetName` variable to the name of the selected pet. It then calls the `validateMokepon` function to validate the selected pet, and the `extractAttacks` function to extract the attacks associated with the selected pet. Finally, it hides the pet selection section and displays the map section.

### validateMokepon()
The `validateMokepon` function is called by the `selectPlayerPet` function. It makes a `fetch` request to the URL `http://Jean-Pauls-MacBook-Air.local:8080/mokepon/${playerid}` with the selected pet name in the body of the request. This request validates the selected pet.

### extractAttacks()
The `extractAttacks` function is called by the selectPlayerPet function. It loops through the `mokepones` array to find the selected pet and extract its attacks. It then calls the `showAttacks` function to show the attacks in the attack section of the game interface.

### showAttacks()
The `showAttacks` function takes an `attacks` array as an argument and generates HTML buttons for each attack in the array. It appends the buttons to a container element on the page, specified by the `attacksContainer` variable. The generated buttons are given a class of `attack-button` and an id corresponding to the attack's id. The function also sets variables for specific buttons - `fireButton`, `waterButton`, and `earthButton` - based on their id. Finally, it sets the `buttons` variable to contain all elements with the `bAttack` class.

### initializeMap()
The `initializeMap` function is used to initialize the game's map and set up key events for the player's movement.

It assigns the value of the `playerPetObject` to the result of calling the `getPetObject` function with the `playerPetName` as its argument.

It logs the `playerPetObject` and `playerPetName` to the console for debugging purposes. Then, it sets up an interval for the `drawCanvas` function to be called every 50 milliseconds, which updates the game's display. Also adds two event listeners to the window object to detect key events - a `keydown` event that triggers the `keyPressed` function and a `keyup` event that triggers the `stopMovement` function. These functions control the player's movement in the game.

### getPetObject()
The `getPetObject` function is a JavaScript function that retrieves an object from an array of objects (`mokepones`) that matches a specific property value (`playerPetName`).

It uses a `for` loop to iterate through each element in the `mokepones` array and compares the value of `playerPetName` with the `name` property of each element. If a match is found, the function returns the entire object. If no match is found, the function returns `undefined`.

### drawCanvas()
The `drawCanvas()` function is responsible for updating and redrawing the game state on the canvas.

It updates the position of the player's pet, `playerPetObject`, by adding its speed in the X and Y axes to its current X and Y positions. Then, it clears the entire canvas using `canvas.clearRect(0, 0, map.width, map.height)`. After that, it draws the map background image on the canvas using `canvas.drawImage(mapBackground, 0, 0, map.width, map.height)`.

It calls the `drawMokepon()` method of the player's pet to draw it on the canvas. Also, it calls the `sendPosition(playerPetObject.x, playerPetObject.y)` function to send the updated position of the player's pet to the server. Iterates through the `enemyMokepones` array and performs the following actions for each enemy pet:
* Draws the pet using its `drawMokepon()` method.
* Calls the `collisionCheck(mokepon)` function to check for any collision between the player's pet and the current enemy pet.

This function is called repeatedly via the `setInterval(drawCanvas, 50)` line in the `initializeMap()` function to continuously update and redraw the game state on the canvas.

### sendPosition()
This function is used to send the player's position to the server. The function takes in two arguments, `x` and `y`, which represent the player's current position on the game map.

The function makes a `POST` request to the URL `http://Jean-Pauls-MacBook-Air.local:8080/mokepon/${playerid}/position` where `playerid` is the id of the player. The body of the request is a JSON object that contains the `x` and `y` values of the player's current position.

The response from the server is processed using a then statement. The response's ok property is checked to make sure the request was successful. If the request was successful, the response's JSON content is extracted and processed. The JSON object's enemies property is assigned to the enemyMokepones array.

For each item in the enemies array, the code creates a `Mokepon` object based on the name of the enemy's mokepon. The `Mokepon` object's properties `x` and `y` are set to the values of the enemy's current position. The newly created `Mokepon` object is then added to the `enemyMokepones` array.

### collisionCheck()
The function `collisionCheck` is used to detect the collision between the player's pet and the enemy pet. The function takes `enemy` object as the argument and calculates the collision by comparing the position of the two pets. If the collision is detected, it stops the movement of the player's pet, clears the interval, displays the `sectionSelectAttack` and hides the `sectionViewMap`. If the collision is not detected, the function returns nothing.

### Movement Functions
* `moveUp()`: This function sets the `speedY` of the `playerPetObject` to -5, which moves the object upward.
* `moveDown()`: This function sets the `speedY` of the `playerPetObject` to 5, which moves the object downward.
* `moveLeft()`: This function sets the `speedX` of the `playerPetObject` to -5, which moves the object to the left.
* `moveRight()`: This function sets the `speedX` of the `playerPetObject` to 5, which moves the object to the right.
* `stopMovement()`: This function sets the `speedX` and `speedY` of the `playerPetObject` to 0, which stops the movement of the object.

### keyPressed()
The `keyPressed` function listens to key events on the window. When a key event occurs, this function will be called and will execute a switch case statement based on the value of `e.key`, which represents the key that was pressed.

The function contains four cases, one each for the arrow keys 'ArrowUp', 'ArrowDown', 'ArrowLeft', and 'ArrowRight'. When one of these keys is pressed, the function will call one of the four move functions `moveUp()`, `moveDown()`, `moveLeft()`, and `moveRight()` respectively to update the `playerPetObject`'s speed in the x and y axis. If a key other than the arrow keys is pressed, the default case will be executed and do nothing.

### selectEnemyPet()
The `selectEnemyPet` function takes in an argument `enemy` and sets the `innerHTML` of the `enemyPet` element to the name property of the `enemy` object. It also sets the `attacksEnemyPet` variable to the `attacks` property of the enemy object. Finally, it calls the `attackSequence` function.

### attackSequence()
In the `attackSequence` function, an event listener is added to buttons which are present in the current document. The event listener listens for a click on the button and performs the following actions when a button is clicked:
1. If the text content is "🔥", it pushes the string "FUEGO" to the `playerAttack` array and disables the button.
2. If the text content is "💧", it pushes the string "AGUA" to the `playerAttack` array and disables the button.
3. If the text content is "🌳", it pushes the string "TIERRA" to the `playerAttack` array and disables the button.
4. If the `playerAttack` array length reaches 5, the function `sendAttacks` is called.



### NodeJS Implementation
The main branch includes an index.js file. This file includes a server-side JavaScript code using the Express framework. The code starts by requiring the Express and Cors packages, creating an instance of Express, and setting up middleware to use JSON and serve static files.

A player array is declared, which will store instances of the Player class, which has id, mokepon, x, y, and attacks properties. The Mokepon class, which has a name property, is also defined.

The code sets up the following endpoints:

1. `GET '/join'`: generates a random id and creates a new Player instance with the id and adds it to the player array. The response will be the player's id.
2. `POST '/mokepon/:playerid'`: assigns the mokepon to the player with the matching playerid.
3. `POST '/mokepon/:playerid/position'`: updates the player's position with the matching playerid. Returns an object with the enemies array, which is all the players in the player array except the player with the matching playerid.
4. `POST '/mokepon/:playerid/attacks'`: assigns the attacks to the player with the matching playerid.
5. `GET '/mokepon/:playerid/attacks'`: returns an object with the attacks array of the player with the matching playerid.

Finally, the code starts the Express server on port 8080 and logs some messages to the console to show that the server has started successfully.