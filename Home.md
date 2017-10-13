# Table of Contents  
[[History and Acknowledgement|Home#History and Acknowledgement]] 
[[Brief Introduction of the engine|Brief Introduction of the engine]] 

<a name="History and Acknowledgement"/>
# History and Acknowledgement

In the year 2009 I start to play with 3D programming using the JMonkey Engine.

After some years I have a rough port of Blood’s first level but I have some issues with the first person control, enemy controls and moving objects (ie. enemies passing through moving objects).

I don’t find a way to avoid they and almost give up the project.

At that point (2016 I think) I found the ThinMatrix’s tutorials and this give me the opportunity of create an engine from scratch.

The swept sphere collision detection system is based on Kasper Fauerby’s Improved Collision detection and Response paper (pointed out by who else but ThinMatrix in one of his videos).

The collada parser and the skeleton animation system is based on the Collada Tutorial at http://www.wazim.com/ (now ThinMatrix has also a tutorial series on that subject).

<a name="Brief Introduction of the engine"/>
# Brief Introduction of the engine

Basically the engine is a main loop that runs a game state.

The game state has entities, particle systems, text, guis, …

# Game States

Game states are way to group related things together.

There are some specialized types of game states (ie. menu game states, loading and background loading game states).

The game states are notified of some events such as atachedToMainGameLoop or detachedFromMainGameLoop
