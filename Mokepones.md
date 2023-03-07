A Mokepon is a custom object type representing a mythical creature with various attributes. This code defines a JavaScript script for creating and managing Mokepons. 

The `Mokepon` class is a blueprint for creating instances of virtual creatures known as "Mokepons." It has a constructor method that initializes instances of the class with the following properties:

# Properties
* `id` (Number): A unique identifier for the Mokepon instance. It is set to null by default.
* `name` (String): The name of the Mokepon instance.
* `image` (String): The image file path for the Mokepon instance.
* `lives` (Number): The number of lives the Mokepon instance has.
* `attacks` (Array): An array that holds the available attacks for the Mokepon instance. It is initially empty.
* `width` (Number): The width of the Mokepon instance on the canvas. Set to 40 by default.
* `height` (Number): The height of the Mokepon instance on the canvas. Set to 40 by default.
* `x` (Number): The x-coordinate position of the Mokepon instance on the canvas. Set to a random value between 0 and map.width - this.width.
* `y` (Number): The y-coordinate position of the Mokepon instance on the canvas. Set to a random value between 0 and map.height - this.height.
* `mapImage` (Image): A HTML Image object that represents the Mokepon instance's image on the canvas.
* `speedX` (Number): The speed of the Mokepon instance in the x-axis. Set to 0 by default.
* `speedY` (Number): The speed of the Mokepon instance in the y-axis. Set to 0 by default.

# Methods
## drawMokepon()
It is a method that draws the Mokepon instance on the canvas using the canvas.drawImage method.

### Example Usage
```js
const myMokepon = new Mokepon("Pikachu", "images/pikachu.png", 3, "images/map.png", 1)
myMokepon.drawMokepon()`
```

# Implementation
To create a new Mokepon, we use the Mokepon class using a given syntax with the necessary attributes.

## Syntax
The syntax used to create a new Mokepon is describes as follows.

```js
let mokeponName = new Mokepon(name, imagePath, level, attackImagePath)
```

`name` is the name of the Mokepon.
`image` is the path to the Mokepon's sprite.
`lives` represent the starting lives of the Mokepon.
`mapImage` is the path to the image of the Mokepon's attack animation.

## Attack List
To assign attacks to a Mokepon, create an array of attack objects with the following structure:

```js
const attackList = [
    {name: 'attackName', id: 'button-id'},
    ...
]
```

* `attackName` is the name of the attack.
* `id` is the id of the corresponding button for the attack.

After creating the attack list, add it to Mokepon's attack list with the following syntax:

```js
mokeponName.attacks.push(...attackList)
```

## Example
In the code below, three Mokepons are created: Hipodoge, Capipepo, and Ratigueya. Attack lists are created for each Mokepon and added to their corresponding Mokepon object.

```js
let hipodoge = new Mokepon('Hipodoge', 'assets/img/webp/mokepon_hipodoge.webp', 5, 'assets/img/webp/hipodoge.webp')
let capipepo = new Mokepon('Capipepo', 'assets/img/webp/mokepon_capipepo.webp', 5, 'assets/img/webp/capipepo.webp')
let ratigueya = new Mokepon('Ratigueya', 'assets/img/webp/mokepon_ratigueya.webp', 5, 'assets/img/webp/ratigueya.webp')

const hipodogeAttacks = [
    {name: '💧', id: 'button-water'},
    {name: '💧', id: 'button-water'},
    {name: '💧', id: 'button-water'},
    {name: '🔥', id: 'button-fire'},
    {name: '🪨', id: 'button-earth'}
]

const capipepoAttacks = [
    {name: '🪨', id: 'button-earth'},
    {name: '🪨', id: 'button-earth'},
    {name: '🪨', id: 'button-earth'},
    {name: '💧', id: 'button-water'},
    {name: '🔥', id: 'button-fire'}
]

const ratigueyaAttacks = [
    {name: '🔥', id: 'button-fire'},
    {name: '🔥', id: 'button-fire'},
    {name: '🔥', id: 'button-fire'},
    {name: '💧', id: 'button-water'},
    {name: '🪨', id: 'button-earth'}
]

hipodoge.attacks.push(...hipodogeAttacks)

capipepo.attacks.push(...capipepoAttacks)

ratigueya.attacks.push(...ratigueyaAttacks)

mokepones.push(hipodoge, capipepo, ratigueya)
```