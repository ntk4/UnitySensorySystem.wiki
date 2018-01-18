![Sensor](https://github.com/ntk4/UnitySensorySystem/blob/master/Documentation/Screenshots/Sensor.png?raw=true)

# Sensory Systems in Game AI #
The purpose of a Sensory System in Game Artificial Intelligence is to provide Senses (Vision, Hearing etc.) to AI agents in order to perceive specific types of stimuli (hereafter signals) in the game world. 
The stimuli can be nearly anything that is perceivable by a set of senses, such as:

* Player or other agent (NPC) movement in an agent's field of vision
* Sounds of unexpected explosions
* Other NPCs calling for help.

The result of such process depends on the game logic, for example a player becoming visible to enemy NPCs would possibly lead them to attack.

For more information on Sensory Systems in general read these:

1. [Sensory System in Thief](http://www.gamasutra.com/view/feature/2888/building_an_ai_sensory_system_.php?print=1). Some of the ideas here and especially the terminology have been followed here for conformity reasons.
2. [Corbin Percy's blog entry on Thief system](http://pfhunk.blogspot.be/2012/12/introduction-to-sensory-systems-in-game.html)
3. [Sommeregger2013](http://theses.fh-hagenberg.at/system/files/pdf/Sommeregger13.pdf) Master's thesis by Bernd Sommeregger

# Overview #
This project is a modular sensory system for Unity, written in C#. For a guide how to use the system read [here](https://bitbucket.org/ntk4/unitysensorysystem/wiki/Scene%20set%20up) 

The purpose of the present system is:

1. To provide Scripts that can be attached to GameObjects and easily flexibly set up the sensory behavior 
2. Perform the complete sensory logic to evaluate the possible signals and inform the game logic via callbacks about the ones that need custom handling.
3. To serve as a system that can aid level and game designers build fast prototypes or use in actual games. However the "callbacks" are programming elements that need to be developed.

# Concepts #
1. ***Sense***: Vision and Hearing are supported.
2. ***Sensor***: Implementation of one sense as a script. For example a GameObject could have a Vision sensor and optionally another for Hearing. This script is where most of the system is set up. See more details later on.
3. ***Signal Object***: Implementation of a stimuli/signal as a script. Attaching this to a GameObject means that the game object will be evaluated automatically by the system. Each Signal Object refers to one sense, so we can have multiple if a GameObject produces visual signal as well as sound.
4. ***Sensor Manager***: A script that boostraps the system and performs all evaluations.
5. ***Sense Link***: As in the Thief design, the result of an Sensor evaluating nearby signals. This is the information passed to the game logic via the callbacks.
6. ***Awareness***: Defined as None-Low-Medium-High it's the level by which a Sensor has recognized a signal. For example we could set up a sensor in a way that the signals straight ahead result to High awareness, while the ones at the edge of her vision result to Low. Ultimately the awareness is only information passed as part of a Sense Link to the game logic. It's up to the game logic alone to handle it. The awareness also cools down by time, which is also configurable.
7. ***View Cone***: A field of vision of an NPC as it would be for a real person. An NPC can have more than one to indicate different levels of awareness. All view cones are set up as part of a Sensor.

# Demo scene #
Please open the sample scene included in the project. Read [here](https://bitbucket.org/ntk4/unitysensorysystem/wiki/Scene%20set%20up) how it's set up.

If you run it you'll notice two characters:

* The blue one is the PC, controllable with the arrows.
* The red one is the enemy NPC, who for the purpose of the demo scene is stationary.

By moving the player around the NPC log messages appear in the Unity console. The messages are e.g. "I see you! High awareness" when the player passes exactly in front, "I see you! Low awareness" when the player is at a very close distance and behind the NPC. 
![](https://github.com/ntk4/UnitySensorySystem/blob/master/Documentation/Screenshots/scene2.png?raw=true)


Next step: see [how to set up a sensory system in your project](https://bitbucket.org/ntk4/unitysensorysystem/wiki/Scene%20set%20up)