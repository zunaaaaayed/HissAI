# HissAI

HissAI is a Reinforcement Learning project that trains an AI agent to play the classic Snake game using Deep Q-Learning. The project is implemented in Python, utilizing PyTorch for the neural network and Pygame for the game environment.

## Project Structure

- `Agent.py`: Contains the RL agent that interacts with the game environment, stores memory, and trains the model. Run this file to start the training process.
- `Game_AI.py`: The Snake game environment designed specifically for the AI agent to play and receive rewards/penalties.
- `Game.py`: A standalone, human-playable version of the Snake game.
- `Model.py`: Defines the Deep Q-Network (DQN) architecture and the Q-Trainer used to optimize the model.
- `Plotting.py`: Utility for plotting the AI's training progress (score and mean score) in real-time using matplotlib.

## Installation & Requirements

Ensure you have Python 3.x installed. Then, install the required dependencies:

```bash
pip install torch pygame numpy matplotlib ipython seaborn
```

*Note: Since the repository tracks model weights (`.pth`) and fonts (`.ttf`) with Git LFS (as configured in `.gitattributes`), make sure Git LFS is installed and initialized if you clone the repository.*

## Usage

### Training the AI
To start training the AI agent, simply run:

```bash
python Agent.py
```
A Pygame window will open showing the agent playing the game, alongside a matplotlib window plotting the real-time training progress. The best model weights will be saved automatically in a `model/` directory as `model.pth`.

### Playing Manually
If you want to play the game yourself, you can run the manual game script:

```bash
python Game.py
```
Use the `W`, `A`, `S`, `D` keys to control the snake.

## How it Works (Deep Q-Learning)

- **State**: The agent observes its environment using an 11-element array, checking for immediate dangers (straight, left, right), its current moving direction, and the relative location of the food.
- **Action**: The model outputs a move: `[straight, right turn, left turn]`.
- **Reward**: `+10` for eating food, `-10` for a collision (game over), and `0` for an otherwise normal step.
- **Model**: A feed-forward neural network with one hidden layer (256 nodes) that predicts the Q-values for the possible actions based on the current state.