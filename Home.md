We proposed a hybrid EEG/Gaze brain-computer interface.

There are two parts of this project:
1. Inferring the target from the past gaze trajectories. We used a hidden-Markov-model-based algorithm to model the gaze trajectories;
    The goal of the user is to use a joystick to control the cursor to the target (number) while avoid hitting the obstacles (letters).
    To infer the target, we proposed a hidden-Markov-model-based algorithm to model the gaze trajectories. The input of this model it the current cursor position and gaze location.
    The demo of this work can be found in https://youtu.be/NiK--MTHbA4. 
    A Two-Stage Model for Inference of Target Identity during 2D Cursor Control from Natural Gaze 
    Trajectories, [EMBC 2015](https://ieeexplore.ieee.org/document/7318402)

2. Fuse the decision from EEG signal and eye gaze by Bayesian integration.


