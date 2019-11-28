# Welcome to the GenetisAI wiki!
This is a personnal project to train myself in developpement, and to play with Neural networks.
I develop it in my little freetime, and as I progress, I have a tendency to recode parts entirely, so it doesn't progress at a tremendous pace.
I volontarily doesn't use any library, because this is a learning project. When i need a new functionnality, i have to think how I want it to work, and face the difficulties to write a functionnal code,and that's how i progess.

This projet is made from 3 main parts:
    - A set of editors to create and edit all the configurations and terrains;
    - A simple phyics engine, that can be unsynchronized with the renderer to run faster
    - A generic interface to implement different brain architecture (currently only NeuralNets)

# The editors
There is 3 main editors: - The environnement editor
                         - The AI editor
                         - The simulation configurator

## Environnement editor
The environnement editor allow for creation of simple environnements to trains the brains.
You can create terrains of custom sizes, place points of interest and obstacles

### Points of interest
These points are placed on the terrain in the terrain editor.
They are used as starting point or goal point in simulation.
A terrain can have more than 2 points, but in the simulation configurator, you will have to choose which is the start an the the goal.

A point have a collision radius, which is the tolerance for the goal.

### Obstacles
There are currently only two types of obstacles : a circle and a straight rectangle, but more can easily be added in the future.
During the simulation, a Dot will die when touching an obstacle or the limits of the terrain.

## AI Editor
The AI editor if a simple container which show and manage all available AI configurator.
The only available AI configurator if from the neural_brain package, and is used to configure the brain internal layers and inputs.
It is also used to set some physics properties of the Dot using the brain, as a brain is trained for certain phisical capabilities.

## Simulation configurator
This interface let you configure the properties of the population (selection,mutation,brain type) and environnement.
The simulator allow for cycling through multiple terrains and variations, so this window allow for selection of terrains and edition of terrainVariations.

Once a simulation is setup, (I advise to save it first), You can click on the "Start simulation" button, and the simulation will launch with the displayed properties.

# The simulator
The simulator allow for fitness measure, selection and mutation of a population.
The physics engine is a separate thread from the render engine (awt) to allow the computing as fast as possible of the simulation. You can cycle through the limiters in the menu or by pressing f4.
The simulation is a cycle between 300 steps and a selection with a change of environnement.
Each variation keep in memory the fitness of the best Dot, and the next environnement is selected by the lowest maw fitness. To allow a recall of all the terrains regularly, all memorized fitness is decreased by 5% each time a terrain is selected.
I have in objective to be able to save in a file either a full population of some Dots, once an objective is reached or by user input, to use them later.

# The interface
This project has been developped in the most generic way I thought was possible (I'v recoded many parts to be more generic multiples times). The obstacles system and the brain system are the most generic things, because I thought I didn't want to modify any code when adding new obstacles of new brains.
The obstacles are the less generic of the two (rework planned), as you have to add the linkage to yout newly added obstacles in some part of the code.
The brain system is extremely simple: A package containing a configurator (extends BrainConfigPanel), a template (extends BrainTemplate) and a data object(implements BrainData) is just added, and the only change is to add an entry in BrainType.java.

I have in my mind some future upgrades, like multithreading the physics engine to perform faster, especially on heavily multithreaded hardware. The effectiveness of that will be great to simulate larger populations.
Another upgrade I will attempt at some point will be an implementation of the Matrix (or more) using openCL, to use bigger brains, and train more generic behaviors.