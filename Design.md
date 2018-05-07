# Page index
> [Narrative structure](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#narrative-structure)

> [Analysis of each level](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#analysis-of-each-level)

> [Spawns](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#spawns)

> [Neutral elements](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#neutral-elements)

> [Powerups](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#powerupse)

> [Level 1](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#level-1)

> [Level 2](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#level-2)

> [Level 3](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#level-3)

> [Level 4](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#level-4)

> [Level 5](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#level-5)

# Narrative structure

Last Resort's story takes us to a distant future, where humanity has made a large number of technical advancements that have allowed the colonization of space. A large space station is built, but once finished, a mysterious virus infected by the central computer that controls this colony, heavily armed, and takes control of all the offensive and defensive forces of that station. In addition, its occupants have taken the side of the computer in their intention to invade the planet Earth. While humanity, aware that it faces a tough threat, launches two combat ships in order to reach the powerful computer and destroy it.

![Gameplay](http://www.culturaneogeo.com/reviews/last%20resort/333.jpg)

# Analysis of each level

We've used all the avaliable names we found on the manual and we created reference names for the ones that weren't made public.
The hitpoints have been calculated using the basic shot, without any powerups or unit support.
The images are just a reference to better explain which element are we mentioning, they aren't in the original size.

## Enemies & enemy spawns

In order of appearance.

| Image | Reference name  | Hit points | Score value | Description & behaviour | Appears in levels |
| :---: | --- | --- | --- | --- | --- |
| ![Enemy01](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy01.png) | Basic enemy  | 1  | 100 | The most basic type of enemy. Moves in a straight path from the right to the left of the screen. It does not shot. | 1, 2 |
| ![Enemy02](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy02.png)| Iron craw  | 50  | 1000  | It spawns at the bottom of the screen, then moves to the center. It attacks by dropping 4 rotating balls directed to you. | 1 |
| ![Enemy03](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy03.png)| Oscillatory  | 5  | 500  | This enemy moves by describing a simple harmonic pattern, from the right to the left. Similar to other enemies es in the game, it doesn't shoot, instead it can kill you by colliding with you. |  1, 2, 4, 5 |
| ![Enemy04](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy04.png)| Dropper  | 1  | 100  | It moves in a straight line, oscillating slightly. They drop a powerup. | 1, 2, 3, 4, 5 |
| ![Enemy05](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy05.png)| Lamella  | 1  | 100  | They spawn from a smoke cloud. Then they all go to the same direction. They usually appear in groups forming different patterns. |  1, 3, 4, 5 |
| ![Enemy06](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy06.png)| Tank  | 80  | 2000  | It moves on the ground. It can shoot two type of projectiles. | 1 |
| ![Enemy07](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy07.png)| Metal bee  | 6  | 300 | It moves towards you and shoots small orange balls. In level 4 they start dropping bombs.  |  1, 2, 3, 4, 5  |
| ![Enemy08](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy08.png)| Brucken  | 50 | 5000  | [Description of the boss in the level 1 description](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#level-1) | 1 |
| ![Enemy09](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy09.png)| Shielded Lamella | 10  | 300  | It normally spawns while in boss fights. It appears on the right border on the screen and moves towards you.  |  1, 2, 3, 4, 5  |
| ![Enemy10](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy10.png) | Needle  | 1  | 100  | You can see them through the background before they spawn in front of you and rush in a straight line to the left. | 2 |
| ![Enemy11](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy11.png) | Spam  | 1  | 100  | They come from the spam spawner and attack you. | 2 |
| ![Enemy12](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy12.png) | Gustav  | 75*  | 1000  | It emerges from the water, and it moves slowly towards you. Sometimes it stays still to later charge towards you.  | 2 |
| ![Enemy13](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy13.png) | Barrel | 2  | 300  | It moves slightly up and down. Inside it there is a pilot that shoots at you. | 2 |
| ![Enemy14](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy14.png) | Turret  | 7  | 200  | It is a turret that can be attached to the ceiling or the ground and it shoots you small round orange projectiles. | 2 |
| ![Enemy15](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy15.png) | Caterpillar  | 17 | 500 | They can be on the floor or on the ceiling. They move in the x-axis and shoot missiles.  | 2, 3 |
| ![Enemy16](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy16.png) | Assist boss lvl 2  | -  | -  | They pass momentarily in front of you, before getting to the sides of the lvl 2 boss. It's destroyed when the boss does. It cannot be destroyed individually.  | 2 |
| ![Enemy17](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy17.png) | Tyrannical  | 60  | 5000  | [Description of the boss in the level 2 description](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#level-2)  | 2 |
| ![Enemy18](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy18.png) | Jumping mech  | 1  | 100  | It comes from the enemy spawner and jumps up. While in the air it chases you while it shoots red rays  | 3 |
| ![Enemy19](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy19.png) | Bat  | 1  | 100  | It moves from the right side of the screen to the left, moving slightly up and down. | 3, 4, 5 |
| ![Enemy20](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy20.png) | Ship turret  | 5  | 200  | It is located on top of a ship and shoots small round orange projectiles.  | 3 |
| ![Enemy21](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy21.png) | Stalkers  | 2  | 200  | They take off from the ground and go towards you while they release small orange balls.  | 3 |
| ![Enemy22](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy22.png) | Middle boss lvl 3  | 135  | 2000  | Before you're faced with it, you can see it coming from the background. It moves to the right, left center and repeats this pattern until you defeat it or you reach the level 3 boss. It shoots shoot red rays from the its top and bottom.  | 3 |
| ![Enemy23](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy23.png) | Cold machine  | 70*  | 5000  | [Description of the boss in the level 3 description](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#level-3)  |  3  |
| ![Enemy24](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy24.png) | Walking Dropper  | 1  | 100  | It is similar to the dropper, but it walks until it jumps and flies away. If you kill it, it will drop a powerup. | 4 |
| ![Enemy25](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy25.png) | Redbug  | 1  | 200 | It moves from one side to the other in a platform, ground or ceiling. It shoots three orange balls which describe a curve.  | 4 |
| ![Enemy26](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy26.png) | Shell  | 2 (each part)  | 500 (each part)  | It doesn't move. It opens and closes. While it is open it can shoot lasers which go in a straight line. | 4 |
| ![Enemy27](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy27.png) | Rotating turrets  | 50*  | 200 |This enemy appears in group of 8, rotating around "Meat ball" and shooting rays.  | 4 |
| ![Ball](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Ball.png) | Meat ball | 50* | 1000 | This is the ball which the rotating turrets orbit around. | 4 |
| ![Enemy28](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy28.png) | Slasher  | 75  | 500 (each part) | It moves with the Big Slasher. It shoots rays vertically. You can damage it just the same way as the Big slasher  | 4 |
| ![Enemy29](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy29.png) | Big slasher  | 75  | 900 | It moves by a rail. It is on the ground or on the ceiling, it shoots rays vertically. You can damage it shooting to its glass part or hitting it with the unit. If you kill the big slasher, the slashers next to it will die too. | 4 |
| ![Enemy30](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy30.png) | Dusky  | 80*  | 5000  | [Description of the boss in the level 4 description](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#level-4)  | 4 |
| ![Enemy31](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy31.png) | Spaceship turret  | 12  | 300  | It appears in a group of 5 on the spaceship. It shoots 3 round projectiles. If you destroy all the group the part of the ship where they hang will fall.  | 5 |
| ![Front ship turret](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/FrontPart.png) | Front ship turret| 50 | 300 | Shoots 4 round projectiles. | 5 |
| ![Enemy32](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy32.png) | Outdoor turret  | 15  | 300  | In the first section, they shoot lasers which at a given distance stop and change direction. In the second section, they shoot missiles that follow you.  | 5 |
| ![Enemy33](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy33.png) | Indoor turret missiles  | 7  | 300  | They shoot missiles. They are attached to the walls.  | 5 |
| ![Enemy33](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy33.png) | Indoor turret lasers | 7  | 300  | They shoot lasers. They are attached to the walls.  | 5 |
| ![Enemy34](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy34.png) | Mech  | 3  | 200  | They spawn from a door inside the ship. They move from one side to the other shooting round projectiles.  | 5 |
| ![Enemy35](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy35.png) | Intergalactic fighters  | 5  | 200  | They move in an arc while shooting lasers.  | 5 |
| ![Enemy36](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy36.png) | Propulsion turret  | 150  | 500 | It is attached to the back of the ship. It moves slightly from right to left. Shoots 4 bullets and reloads.  | 5 |
| ![Enemy37](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy37.png) | Armored enemy  | 1  | 300 | It spawns from the armored enemy spawn, located on the back of the ship. It chases you while it shoots. | 5 |
| ![Enemy38](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy38.png) | Missile  | 2 | 200  | They leave the back of the ship and move horizontally to the right. | 5 |
| ![Missile launcher](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Missile%20launcher.png) | Missile launcher | 35 | 3000 | It doesn't attack you. If you destroy it, all missiles will be destroyed with it. | 5 |
| ![Enemy39](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy39.png) | Small asteroid  | 1  | 100 | Appears from one of the edges of the screen and moves diagonally. When it reaches its limit position, it explodes. | 5 |
| ![Enemy40](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy40.png) | Medium asteroid  | 1  | 100 | It moves horizontally. When it reaches its limit position, it explodes. | 5 |
| ![Enemy41](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy41.png) | Big asteroid  | 5  | 100  | It moves horizontally. When it reaches its limit position, it explodes. | 5 |
| ![Enemy42](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy42.png) | Eye column  | 10  | 300  | When it is activated it shoots 3 fireballs. This is indicated by the blue color on their weak spot. It only takes damage when their weak spot is active. | 5 |
| ![Enemy43](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy43.png) | Assist final boss  | 3  | 200  | It is located on the floor and ceiling of the final boss room. It fires missiles which chase you. | 5 |
| ![Enemy44](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Enemy44.png) | King  | 60  | 3000 | [Description of the boss in the level 5 description](https://github.com/Dasanch/Project_1_JADY_UPC/wiki/Design#level-5)  | 5 |

* Aproximation. These enemies are intended to be killed with powerups, therefore to be killed without them your bullets are shot so fast that some or them aren't rendered.

## Spawns

These destructible elements spawn an enemy periodically.

| Image | Reference name  | Hit points | Score value | Description | Enemy they spawn | Appears in levels |
| :---: | --- | --- | --- | --- | --- | --- |
| ![Spawn Spam](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/SpawnEnemy.png)| Spawn Spam | 50 | 500 | It is located on top of some vertical buildings in level 2. | Spam |2 |
| ![Spawn jumping mech](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/SpawnJumpingEnemy.png) | Spawn jumping mech | 55 | 500 | It is located on top of a ship in level 3. The ship emerges from the water periodically and at that moment is when it spawns a jumping mech. | Jumping mech |3 |
| ![Spawn intergalactic fighters](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Spawn%20intergalactic%20fighters.png) | Spawn intergalactic fighters | 310 | 1000 | It is on the exterior of the ship, but you only destroy it from the inside, in the room where mechs spawn. | Intergalactic fighters |5 |
| ![Spawn armored enemy](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/SpawnArmoredEnemy.png) | Spawn armored enemy | 50 | 500 | It is located in the lower back part of the ship next to the missile launcher. | Armored enemy | 5 |

## Neutral elements

There is an element that can be destroyed but can't kill you.

| Image | Reference name  | Hit points | Score value | Description | Appears in levels |
| :---: | --- | --- | --- | --- | --- |
| ![Car](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/Car.png) | Car | 1 | 100 | It moves fro left to right on the roads behind you in level 1. | 1 |


## Powerups:

| Image | Reference name  | Description |
| --- | --- | --- |
| ![H](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/H.png) | Homing missile (H)| Allows the player to shoot homing missiles.|
| ![G](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/G.png) | Ground missile (G)| Allows the player to shoot ground missiles.|
| ![L](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/L.png) | Laser (L)| Allows the player to shoot lasers. |
| ![S+](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/S+.png) | Speed (S) | Increases your speed. |
| ![S-](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Enemies/S-.png) | De Speed (S) | Decreases your speed. |


## Level 1


- Collision layout:

In this level there aren't any collisions with the terrain.

- Boss:

The boss appears from a crater and grows large from the center of the screen to the right side.
The enemy remains in this position and does small jumps up constantly (bouncing). Every so often he pounces on the spaceship.

![Spawn Boss1](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss1/spawn.gif)

Its weak point is the brownish ball that it has at the height of the pelvis. This sphere has an eyelid that opens and closes in a "random" way (like an eye). When his metal lid is closed the attacks do not affect the monster.

![Weakness](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss1/weak%20spot.gif)

The main attack of the boss is to launch a large projectile, sometimes preceded by another, that comes from its weak point in a straight line. It also has an attack in which it stays still, with the eye exposed, opens its mouth and accumulates energy to shoot its cannon. These bullets, of blue color, fall in a parabola and they grow as they approach the ground. In addition, it also attacks us with some fine projectiles with the tail (like shooting stars) that go towards the position of the ship. These start from a white point that appears seconds before firing. As has already been mentioned, another of his attacks is pounces to the position of the ship.
If we are hit by one of his attacks we will die instantly.
This boss dies after receiving 48 normal shots and gives us 5000 points.


![Attack 1](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss1/main%20attack.gif?raw=true)

![Attack 2](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss1/attack%203.gif)

![Attack 3](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss1/attack%202.gif)

## Level 2


- Collision layout:

![CollLVL2](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/ColitionLayers/lvl2.png)

- Boss:

The enemy is composed of 3 ships, the main one and two secondaries located at the top and bottom of the screen. These ships are joined to the main one by energy beams which change their position according to the movements of each ship.
Its weak point is a red sphere hidden in a hatch in the front of the main structure. The sphere comes out and turns back from time to time, it also has a flamethrower that when is activated fills part of the screen with fire and vanishes after a while. At the top and bottom of the central ship, the boss has a cannon that fires a green laser in a wavy form. It also has a large cannon in the lower part that generates a static fireball.
The only attack with autotargeting is made by the secondaries ships which consist in a medium-green bomb that looks like an atom.
If the player collides with the boss it automatically dies.

![boss2](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss2/boss2.gif)

## Level 3

- Collision layout:

![CollLVL3](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/ColitionLayers/lvl3.jpg)

- Boss:

We are facing a giant robot that falls directly from the sky. We can only see his feet and what appears to be his chest.

![Spawn Boss3](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss3/Spawn.gif)

In the knee is its weak point, a mechanical eye. Under the eye, it has a hatch that after being opened shoots us with remote-controlled missiles. In addition, it also shoots us mini-bombs. These come from a mini-spaceship that the robot pulls out of the chest. This mini-ship launches mini-bombs from the highest point falling to the ground describing a slight parabola. The monster also shoots from the eye a flash that will destroy us.

![attacksphase1](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss3/attacksphase1.gif)

If we do a certain amount of damage we will break his legs, completing the first phase.
Now the robot levitates and moves to the left, throwing everything in its path. Once he reaches the end, and after attacking us with his weapons and without turning, he goes back. In this phase his weak point, the eye, is in his face, hiding and showing intermittently.

![phase1endattacksandmovs.](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss3/phase1endattacksandmovs.gif)

From the chest it launches a projectile, in a straight line above the ground, which leaves in its wake 5 static circles that turn and turn into ascending bullets. The guided missiles are now fired from the shoulder of the front. 

![attack2phase2](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss3/attack2phase2.gif)

In addition, from the back of the shoulder, when it goes back, shoots blue circles that seems shurikens. Any attack received or minimal contact with it will destroy us.

![shurikensphase2](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss3/shurikensphase2.gif)

## Level 4

- Collision layout:

![CollLVL4](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/ColitionLayers/lvl4.png)

- Boss:

In this case, the boss will appear in its closed form in the center of the screen and immediately begin to follow us. This enemy has a pattern that is constantly repeated. To defeat it we must destroy the two green hemispheres that it has on each side.

Its shape varies in this pattern. First, it is closed and while it is closed, he will begin to follow us and is immune to attacks. Then, he opens occupying the entire height of the room and the two hemispheres that have both sides (which are his weak point) change height according to the position of our ship. Finally, it returns to its closed form and the cycle is repeated.

![Boss 4 shapes](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss4/boss_4.png?raw=true)

Attacks also have their pattern when the boss's form is open. The first attack is always balls that will start to chase us. The amount of balls depends on how many cannons he has on the side of our ship. For example, if we are on the right side and there is only one cannon, only one ball will be fired. These cannons are regenerated from 0 to 4 in each pattern cycle.

![Attack1](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss4/attack1.gif?raw=true)

The second is random between two types of attacks that come out of their weak points. He can shoot us at once 5 small scattered bullets or 2 large horizontal shots.

![Attack2](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss4/attack2.gif?raw=true)

![Attack3](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss4/attack3.gif?raw=true)

Out of the pattern, regardless of whether its form is closed or open, he will throw us 6 balls, 3 up and 3 down, which disappear quickly and have random direction and sense.

![Attack4](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss4/attack4.gif?raw=true)

## Level 5

- Collision layout:

![CollLVL5](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/ColitionLayers/lvl5.png)

- Boss:

At the end of the level, we will find a room where the boss is sealed inside a metal structure and since he appears he keeps moving his inner mouth from top to bottom. After this structure breaks down progressively we will begin to attack together with the turrets of the roof and the ground.

The inner mouth is its weak point. The only difficulty is that it moves slightly because it does not have defenses to be indestructible like other bosses.
The turrets are endless, if they are destroyed they will appear after approximately 6 seconds.

This boss has only one type of attack, a kind of laser that begins to form in the mouth, then goes off to the left side of the screen to finally divide into 8 missiles that go in a straight line to all directions. It is accompanied by 12 turrets that fire from time to time missiles that pursue your position and are the real difficulty of the level. By defeating him they will give us 5000 points. (60 normal hits)

![Boss 5](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/Bosses/Boss5/boss5.gif?raw=true)

## Loop

Once you finish the game, you will get a message and the game will get back to level 1. From that point you will be able to play through the entire game with a higher difficulty.
If you finish the game a second time, you'll reach the true ending.

# Gameplay:

## Game rules

### Player's ship

You can move your ship in 8 directions. You can also shoot different kinds of projectiles depending on which powerup you've picked.

### Powerups

The powerups are dropped when you kill the following enemies:
- Dropper
- Walking dropper

You can upgrade your ship with up to 3 levels of each powerup, each level increases your firepower. Different powerups cannot be stacked. If you get a different powerup from the one you have, you will get to the first level of the powerup you've picked.
When a powerup is dropped by an enemy, it will change its color every second from red to blue. The color that it is when you pick it influences how the orbit will behave when you shoot it. If the capsule powerup was red, the unit will slide through the terrain when you shoot it, if it was blue, it will bounce on the terrain when you shoot it.

### Unit

The unit moves around the player's ship. By default, it will put itself in the opposing direction in which the player is moving, however, you can lock its position. When the player shoots, it also shoots a projectile which does as much damage as the player's basic shoot.

The unit cannot be destroyed. That is why you can use it to block hits or place it on an enemy to continuously deal damage to it. However, if the enemy touches your ship, you will lose a life.

### Health and death

Each time you get shot or an enemy touches you, you lose one life. When you lose a life, you restart the game from the last checkpoint you passed. Checkpoints are not a visible entity in this game. If you lose a life when you have 0 lives, you will go to a Continue screen (See UI for more information).

### Killing enemies & spawns

If one of the player's or unit's projectile collides with an enemy or a spawn, it will take out one hit point. If the enemy or spawn reaches 0 hit points, they will die.
If you collide with an enemy, your ship will be destroyed but it will also deal some damage to the enemy that you touched.

### Scoring

Each time you kill an enemy or spawn, your score will increase by that enemy's score value.

### Advancing stages

To clear a stage and advance to the next stage, you must kill that stage boss. You can kill the other enemies to get a higher score, however, that's not necessary to complete the level.

## Controls:

To play Last Resort we will use the movement keys/joystick and 2 action buttons (buttons 1 and 2).
With the joystick or movement keys, we can move the ship in 8 axes.
If you press 1 the ship shots. As faster is pressed, more bullets will shoot. If we keep pressing this button we will accumulate energy and we will throw the drone, if this reaches an enemy it will impact on him and it will inflict damage. After that, it will return to his starting position. If we press button 2 we can fix the position of the drone. When we press it again, we will unfix it.


|Action | Button |
| ----- | ----- |
|Move   | Joystick/movement keys|     
|Shoot| 1|
|Throw the drone |  Keep pressing 1|
|Block/unlock dron position | 2|	


![Controls](https://github.com/Dasanch/Project_1_JADY_UPC/blob/master/Wiki/Design/controlss.png)


# Sources
Powerups information, https://www.neogeokult.com/versus-us/last-resort-vs-r-type-leo-us/
Powerups information, https://en.wikipedia.org/wiki/Last_Resort_(video_game)

|[Previous page](General-analysis)|[Return to home](Home)|[Next page](UI)|
|---|---|---|