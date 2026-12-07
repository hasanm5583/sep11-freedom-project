# Tool Learning Log

## Tool: **Phaser**

## Project: **Karate Player vs Player game**

---

### 10/19/26:
* cloned the phaser gitub into my ide to
and will fork it so I can learn the lessons as I go weekly since they are on github.  The first Lesson I looked at was animation and how to make animations with the spritesheets 
class Gamescene extends phaser.scene based on research done using phaser as a tool require a npm to include images and music into my game with index.html and CSS and javascript I need assitance getting the npm downloaded on my doe conputer I will come to tutoring and ask on slack and during class for assiatance.Based on my curret research on phaser I'm excited to see how it will handle the physics in my karate game/fight timer.
<script src="//cdn.jsdelivr.net/npm/phaser@3.86.0/dist/phaser.js"></script>
<script src="//cdn.jsdelivr.net/npm/phaser@3.86.0/dist/phaser.min.js"></script> found the CDN!


### 11/03/26:
* 
I learned how to animate a simple sprite from and make repeat on a ellipse and use physics with phaser to make objects bounce off each other. Which I'm sure will be very useful with launching  attacks at opponents in my game. 
class Example extends Phaser.Scene
    {
        preload ()
        {
            this.load.setBaseURL('https://cdn.phaserfiles.com/v385');

            this.load.image('sky', 'assets/skies/space3.png');
            this.load.image('logo', 'assets/sprites/phaser3-logo.png');
            this.load.image('red', 'assets/particles/red.png');
        }

        create ()
        {
            this.add.image(400, 300, 'sky');

            const particles = this.add.particles(0, 0, 'red', {
                speed: 100,
                scale: { start: 1, end: 0 },
                blendMode: 'ADD'
            });

            const logo = this.physics.add.image(400, 100, 'logo');

            logo.setVelocity(100, 200);
            logo.setBounce(1, 1);
            logo.setCollideWorldBounds(true);

            particles.startFollow(logo);
        }
    }

    const config = {
        type: Phaser.AUTO,
        width: 800,
        height: 600,
        scene: Example,
        physics: {
            default: 'arcade',
            arcade: {
                gravity: { y: 200 }
            }
        }
    };
Phaser.Actions.IncXY(myObjects, 4, 6, 1.25, 1.5);
Phaser.Actions.PlaceOnEllipse(myObjects, ellipse, Math.PI * 1.5, Math.PI * 0.5);
    const game = new Phaser.Game(config);
    var json = this.anims.toJSON();

    platforms = this.physics.add.staticGroup(); I can add the image to this code oh my karate teacher when I make it and edit the gravity and ellipse animations from the example from the examples shown on phaser as a guiding tool to then being able to preview it as a sprite of my karate teacher moving!
### 11/16/26:
const config = {
    type: Phaser.AUTO,
    width: 800,
    height: 600,

    physics: {
        default: "arcade",
        arcade: {
            gravity: { y: 0 },
            debug: true
        }
    },

    scene: {
        preload: preload,
        create: create,
        update: updateconst game = new Phaser.Game(config);

let player;
let cursors;

function preload() {
    this.load.image("player", "player.png");
} t

this is the code that once I  make the image of my karate teacher and me and up load the images will load the figure.

### 11/23/26:
how to make a chracter move with arrow keys 

this.#cursorkeys= this.imputkeyboard.createCursorKeys(); 

update()

if (this.cursorkey.left.isDown) {
this.#player.x-= 2;
} else if (this.cursorkey.right.isDown) {
this.#player.x+= 2;
}
As as both fighters healthbars being displayed 

function drawHealthBar(fighter, x, y) {
  const barWidth = 140;
  const barHeight = 12;

  ctx.fillStyle = '#333';
  ctx.fillRect(x, y, barWidth, barHeight);


### 11/30/26:
I will now make a background for my game using a function then adding a background image as instructed in phaser.

this.add image (400,300,sky)
 {
    background: rgba(0, 0, 0, 0.8);
    border: 2px solid #fbbf24;
    border-radius: 8px;
    padding: 25px;
    margin-top: 20px;
}
 {
    display: flex;
    flex-direction: column;
    gap: 10px;
}
using some of what we learned last year in sep10 css to make a simple black and gold background.

### 12/7/26:

For the next few learning logs I am going to stop the javascript phaser parts and start doing the index.html parts from SEP10 to get the html and CSS parts of my game done before applying visual interactive  javascripts

 <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Karate Fighting Game - Shian Allan vs Hasan Mahmud </title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="game-container">
        <div class="title-section">
            <h1>KARATE WARRIORS </h1>
            <p class="subtitle">Shian Allan vs Hasan Mahmud</p>
        </div>
          <canvas id="gameCanvas" width="1000" height="700" style="border: 4px solid #fbbf24; border-radius: 8px; display: block; margin: 20px auto; box-shadow: 0 0 20px rgba(251, 191, 36, 0.5);"></canvas>

        <div class="controls">
            <div class="status-info">
                <div class="status-message">Use Keyboard: ← → (Move) | SPACE (Jump) | X (Punch) | Y (Kick) | R (Restart)</div>
            </div>
        </div>
    </div>


                 
    
All this code does so far  is displays the name of my game and the name of my fighters while linking index.html with style.css displaying health bars and control commands