# Adaptive Curriculum Learning for Reinforcement Learning Agents

## Project Overview

This project trains a Proximal Policy Optimization (PPO) agent to solve
a custom MiniGrid MultiRoom environment. Instead of training directly on
the hardest environment, the agent learns through an adaptive
curriculum:

**2 rooms → 4 rooms → 6 rooms**

A Curriculum Manager monitors the agent's evaluation performance and
promotes it to the next room level when it achieves at least **8
successful episodes out of 10** at the current level.

The project uses the original Actor--Critic model structure and PPO
implementation from `torch-ac`, with an adaptive curriculum and a
room-progress reward wrapper added around the environment.

## Main Features

-   Custom MiniGrid MultiRoom environment with connected rooms and
    doors.
-   Actor--Critic neural network with a convolutional image encoder.
-   PPO training using `torch-ac`.
-   Adaptive curriculum with 2-, 4-, and 6-room difficulty levels.
-   Automatic promotion after reaching 8/10 evaluation successes.
-   Additional training reward for opening doors and reaching new rooms.
-   Periodic evaluation using the environment's original reward.
-   Training reward visualization.
-   Final demonstration of 10 episodes at each room level (30 episodes
    total).
-   Continuous animation of the demonstration episodes.
-   Model and training checkpoint saving.

## Technologies Used

-   Python
-   PyTorch
-   Gymnasium
-   MiniGrid
-   torch-ac
-   NumPy
-   Matplotlib
-   Pillow
-   Jupyter Notebook / IPython

## Repository Contents

``` text
.
├── Adaptive_CMR_PPO.ipynb
└── README.md
```

The notebook contains the environment implementation, model, curriculum
manager, training loop, evaluation, visualization, demonstration, and
model-saving code.

## Installation

Use Python with Jupyter Notebook or JupyterLab.

Install the required packages from a notebook cell:

``` python
%pip install minigrid==3.1.0 gymnasium torch torch-ac matplotlib numpy pillow ipython
```

If you install packages while Jupyter is already running, restart the
kernel if the notebook asks you to do so.

## How to Run

1.  Clone or download this repository.
2.  Open `Adaptive_CMR_PPO.ipynb` in Jupyter Notebook, JupyterLab, or VS
    Code.
3.  Run the notebook cells from top to bottom.
4.  The first cells install dependencies, import libraries, define the
    custom MultiRoom environment, and display a sample environment.
5.  The next cells define the Actor--Critic model, observation
    preprocessing, PPO settings, and adaptive curriculum components.
6.  Run the training cell. PPO trains at the current room level and
    evaluates the agent every 100 updates.
7.  When the agent reaches at least 8 successes out of 10 evaluation
    episodes, the Curriculum Manager promotes it to the next level.
8.  Review the training reward plot.
9.  Run the final demonstration cell to evaluate 10 episodes at each of
    the 2-, 4-, and 6-room levels and display the continuous animation.
10. Run the final save cell to save the trained model and curriculum
    information.

**Note:** Training can take time. The notebook is configured for up to
3,000 PPO updates per room level, but it can move to the next level
earlier when the promotion condition is met.

## Adaptive Curriculum Logic

The curriculum levels are:

  Level     Environment difficulty
  ------- ------------------------
  1                        2 rooms
  2                        4 rooms
  3                        6 rooms

At each evaluation checkpoint, the agent is tested for 10 episodes. If
it succeeds in at least 8 episodes, it is considered ready to advance.

The curriculum manager records the room level, number of successful
episodes, success rate, and promotion result in its history.

## Training Reward

During PPO training, the `RoomProgressReward` wrapper adds:

-   **0.05** for opening a previously unopened door.
-   **0.20** for reaching a new room.

These additional rewards encourage the agent to make progress through
the connected rooms. The original environment reward is retained and the
progress reward is added to it.

During evaluation and the final demonstration, the agent is tested in
the base environment without the additional progress-reward wrapper.
This keeps the reported evaluation reward based on the original
environment reward.

## Evaluation and Demonstration

The training evaluation records:

-   Number of successful episodes.
-   Success rate.
-   Mean episode reward.
-   Mean number of steps.

The final demonstration runs 10 episodes for each room level, using
separate seed values from the training evaluation. It prints the
individual episode results and average reward and steps for each level,
then displays one continuous animation.

The demonstration results depend on the trained model and the generated
environment layouts; results may vary between training runs.

## Output Files

After running the notebook, the following files are saved in the
notebook's current working directory:

  -------------------------------------------------------------------------
  File                                  Purpose
  ------------------------------------- -----------------------------------
  `adaptive_curriculum_checkpoint.pt`   Recovery checkpoint saved during
                                        training at evaluation checkpoints

  `adaptive_curriculum_ppo.pt`          Final saved model state and
                                        curriculum/training information
  -------------------------------------------------------------------------

The final checkpoint includes the model state dictionary, curriculum
history, training evaluation history, final curriculum level, frames
seen, success threshold, room levels, training completion status, and
memory setting.

## Reproducibility Notes

-   The notebook sets the random seed to `42` for NumPy and PyTorch.
-   Training evaluation and final demonstration use their own seed
    ranges.
-   Exact results may vary depending on package versions, hardware, and
    environment randomness.
-   The notebook selects CUDA when available; otherwise, it uses the
    CPU.
-   The final saved checkpoint contains the model state dictionary and
    experiment metadata. The notebook's model and environment
    definitions are needed to reconstruct and use the model.

## Project Goal

The goal is to investigate how an adaptive curriculum can help a
reinforcement-learning agent learn progressively harder navigation tasks
by advancing difficulty based on measured performance.
