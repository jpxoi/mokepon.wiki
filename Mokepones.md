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
`const myMokepon = new Mokepon("Pikachu", "images/pikachu.png", 3, "images/map.png", 1)
myMokepon.drawMokepon()`