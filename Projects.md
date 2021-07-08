# Models of biological neurons and networks
## Model identification for a biological neuron

## Surrogate modeling of neural dynamics

## How network topology influence oscillations

## Control network oscillations by neuromodulation

## Spike times coding


References:
1. Izhikevich, E. M. (2006). Polychronization: computation with spikes. Neural computation, 18(2), 245-282.

# Neuromorphic control
## Basic:
### Continuous CartPole
1. First, make our cartpole a bit more complex. 
Create custom CartPole environment such that the control action is not binary Left/Right decision, but the continuous thrust. You may just copy cartpole.py into your working folder, rename and modify it. See function `step`, line 107 in the source code:
https://github.com/openai/gym/blob/master/gym/envs/classic_control/cartpole.py
2. Then create neurocontroller that provides continuous control. The control may be encoded by the firing frequency
3. Tune the parameter of the controller such that it can balance the pole
4. Now the goal is not only balance the pole, but also push the cart at the setpoint x and then balance. Modify your controller such that it receives the setpoint and steers the car there.
### Bipedal walking


# Learning
## Pattern recognition by oscillations

### References:
1. Hoppensteadt, F. C., & Izhikevich, E. M. (2000). Pattern recognition via synchronization in phase-locked loop neural networks. IEEE Transactions on Neural Networks, 11(3), 734-738.
2. Hoppensteadt, F. C., & Izhikevich, E. M. (2001). Synchronization of MEMS resonators and mechanical neurocomputing. IEEE Transactions on Circuits and Systems I: Fundamental Theory and Applications, 48(2), 133-138.
 
