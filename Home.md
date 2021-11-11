Asteroids

like the old 80s game, the space ship will fly around trying not to get hit by the asteroids that will spawn on all sides of the canvas.
it will have a gun that it can shoot at the asteroids and a points system that will clock up for every asteroid hit.
the movement will be 0 gravity and 0 friction, meaning you will have to stay moving or you will drift off the map and appear on the opposite side.
the amount of score will depend on what level you are on and boss levels will be in the game with alien's and asteroid showers.
it will be a black and white game or a colored game, haven't decided yet.

variables will be : 

set up variable

keys

    const UP_KEY = 87;

    const DOWN_KEY = 83;

    const LEFT_KEY = 65;

    const RIGHT_KEY = 68;

    const SPACE_key = 32

    var upPressed = false;

    var downPressed = false;

    var leftPressed = false;

    var rightPressed = false;

    var spacePresed = false;


player

    var pXpos = 390;

    var pYpos = 390;

    var pXspeed = 4;

    var pYspeed = 4;

    const P_SIZE = 20;


    var player = new Player(pXpos, pYpos, P_SIZE, P_SIZE, 'red', pXspeed, pYspeed);


enemy/asteroid

      var eSize = Math.floor(Math.random() * (20 - 10) + 20);

      var eYpos = eSize;

      var eXpos = Math.floor(Math.random() * (canvas.width - eSize));

      var eXspeed = Math.floor(Math.random() * (4 - 8) + 8);

      var eYspeed = Math.floor(Math.random() * (4 - 8) + 8);

      var enemy = new Enemy(eXpos, eYpos, eSize, eSize, 'purple', eXspeed, eYspeed);

      array for asteroids



bullet
var bXpos = player;

    var bYpos = player;

    var bXspeed = * by angle var;

    var bYspeed = * by angle var;

    const B_SIZE = smal;
     


functions:


key pressed

key released


mainloop


asteroid spawn point


create asteroid


bullet spawn point


create bullet


mouse position

direction of shoot
{use Pythagoras theorem to get the angle of the mouse compared to the ship/player

need 4 diferent func for each quadrant in i.e mouse y pos greater than player ypos ...}














# # ## ### 