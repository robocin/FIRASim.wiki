Here, it is presented the main parameters used in the simulation:
#Args
## -H
Headless, for hiding the graphic interface.

##-atkfault
It sets for the arbiter to consider the atkfault

## -xlr8
For trainning mode, it uses a quicker function to update ODE simulation.
# GAME
## Field
There are two options. Division A corresponds to 3x3 field size. Division B corresponds to 5x5 field size.

## Number of Players
Usually 3 or 5.

# PHYSICS / WORLD
## DesiredFPS
When is going to be trained (and so it's necessary an accelerated environment and with no graphic show) set the value to **800**. If the purpose is just to test the environment, set to **60**.

**Important**: When used the graphic interface the maximum FPS is automatically set to 60.

## Synchronize SimStep with python
It sets a boolean that determinates that the simulation only will be updated whether received a command packet(or overcrossa limit timeout). In trainning mode, set this to **True**. When uses the graphic interface, set this to **False**, or the visualization becomes bugged.

## DeltaTime
It sets the step size, in seconds, for each update. For trainning mode, the value used is **0.03**. For Real mode, the value used is **0.016**. In real mode, the desired behavior is 1 sec in Sim = 1 sec in Real World. So, for 1 sec in Real World, it passes FPS*StepSize(60*0.016 = 1), 1 sec in Simulation.

# Communication
## Vision multicast address
It sets the IP from simulation to catch the vision package. For Deep Code, it is used "127.0.0.1". When used more than one team connected to Vision, use "224.5.23.2".
  



