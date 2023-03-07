Welcome to the mokepon wiki!

This code is for a JavaScript game that uses the HTML canvas to display the game board and components. The code uses a class Mokepon to create three instances of creatures named hipodoge, capipepo, and ratigueya. The game has different sections (e.g. sectionRestart, sectionSelectPet, etc.) that are displayed or hidden based on the player's progress. The game keeps track of the player's and enemy's selected creatures and their respective attacks. The game also keeps track of the player's and enemy's victories. The canvas object is used to draw the game board and the creatures on it.

# Installation
Currently, there are two versions available to play. The version you choose is going to depend on your coding and basic local networking knowledge.

## Single-Player Version
The single-player version of this game is available at [mokepon.jpxoi.com](https://mokepon.jpxoi.com).

However, if you prefer to play an offline version of the game, you can [download](https://github.com/jpxoi/mokepon/tree/serverless) the GitHub code from the `serverless` branch.

## Multiplayer Version
### Prerequisites
* `Code Editor` - Visual Studio Code is recommended, available at [code.visualstudio.com](https://code.visualstudio.com)
* `NodeJS` - Available at [nodejs.org](https://nodejs.org/en)
* `Express Framework` - Available at [expressjs.com](https://expressjs.com)

### Process
[Download](https://github.com/jpxoi/mokepon/tree/main) the GitHub repository from the main branch, and save it to your preferred folder. Install `NodeJS` from its official website before continuing with the process. Then, open a terminal in the folder where you saved the GitHub repository, and install the `Express Framework` via npm.

```zsh
$ npm install express --save
```

Open the `/assets/js/script.js` file with your preferred code editor, and replace the `http://Jean-Pauls-MacBook-Air.local:8080` value, with `http://<yourlocalipaddress>:8080`. To get your local ip adress, open a terminal instance and run the `hostname` (MacOS and Linus) or `ipconfig` (Windows) command. You can also use your hostname, which should look something like this: `<computername>.local`.

Open a new terminal in the main folder, and run one of the following commands.

```zsh
npm run start
```

```zsh
npm node index.js
```

This should initialize the server, and you should be able to access the game from any computer or phone on your local network at `http://<yourlocalipadress>:8080` or at `http://<computername>.local:8080`.

To terminate your server just press `Control` + `C`.