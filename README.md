# LunarLander Q-Learning Agent & Gridworld MDP

This repository explores Reinforcement Learning (RL) and Markov Decision Processes (MDP) through two distinct environments: a simple Gridworld and the complex, continuous LunarLander environment.

## Projects Overview

### 1. Gridworld MDP (Policy Iteration)

A 4x4 gridworld environment formulated as a Markov Decision Process.

- **States:** 16 discrete cells with terminal states at the top-left (0,0) and bottom-right (3,3).
- **Actions:** Up, Down, Left, Right.
- **Algorithm:** Implemented **Iterative Policy Evaluation** and **Policy Iteration** from scratch to compute the optimal policy and value function.

### 2. LunarLander-v3 (Tabular Q-Learning)

An implementation of Tabular Q-Learning to solve the continuous LunarLander environment from Gymnasium.

- **State Discretization:** The 8-dimensional continuous observation space is discretized into predefined bins to allow for tabular Q-Learning.
- **Algorithm:** Uses an $\epsilon$-greedy exploration strategy and Bellman updates.
- **Results:** The agent learns to successfully land the spacecraft softly and horizontally, significantly outperforming a random baseline agent.

## Performance & Learning Curve

![Learning Curve](learning_curve.png)

The training process shows the agent moving from high-variance negative returns (crashes/fly-offs) to stable, higher returns as $\epsilon$ decays and the Q-table converges.

## Project Structure

- `lunar_lander_rl.ipynb`: The main Jupyter Notebook containing the implementation of the Gridworld MDP, state discretization, Q-Learning loop, and video recording utilities.
- `report_AI_P03.pdf`: A comprehensive Persian report detailing the MDP formulation, Q-Learning implementation, and qualitative/quantitative analysis of the agent's behavior.

## ⚙️ Installation & Usage

**1. Install Dependencies:**
Ensure you have Python installed, then run:

```bash
pip install requirements.txt
```

**2. Run the Notebook:**
Launch Jupyter Notebook or Jupyter Lab:

```bash
jupyter notebook lunar_lander_rl.ipynb
```

Follow the cells sequentially to build the environments, train the Q-Learning agent, plot the learning curve, and generate gameplay videos.
