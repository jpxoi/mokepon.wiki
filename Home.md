## NodeJS Implementation
The main branch includes an index.js file. This code is a server-side JavaScript code using the Express framework. The code starts by requiring the Express and Cors packages, creating an instance of Express, and setting up middleware to use JSON and serve static files.

A player array is declared, which will store instances of the Player class, which has id, mokepon, x, y, and attacks properties. The 

Mokepon class, which has a name property, is also defined.

The code sets up the following endpoints:

1. GET '/join': generates a random id and creates a new Player instance with the id and adds it to the player array. The response will be the player's id.
2. POST '/mokepon/:playerid': assigns the mokepon to the player with the matching playerid.
3. POST '/mokepon/:playerid/position': updates the player's position with the matching playerid. Returns an object with the enemies array, which is all the players in the player array except the player with the matching playerid.
4. POST '/mokepon/:playerid/attacks': assigns the attacks to the player with the matching playerid.
5. GET '/mokepon/:playerid/attacks': returns an object with the attacks array of the player with the matching playerid.

Finally, the code starts the Express server on port 8080 and logs some messages to the console to show that the server has started successfully.