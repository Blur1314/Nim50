# Welcome to Nim50 👋

The **Nim** project is a reinforcement learning AI challenge from Harvard's **CS50's Introduction to Artificial Intelligence with Python** where an agent teaches itself to play the classic game of Nim through self-play. Starting with zero prior strategy and an empty Q-table, the AI plays thousands of simulated games against itself, updating state-action values using temporal-difference Q-learning and $\varepsilon$-greedy exploration. Once trained, it evaluates available moves in real time so you can test your strategy head-to-head against the AI in the terminal.

## ✨ Key Features

- **Q-Learning Updates (`update` & `update_q_value`):** Updates `Q(state, action)` values using learning rate `alpha`, immediate/future rewards, and best estimated next-state rewards so winning and losing outcomes propagate backward across turns.
- **Future Reward Estimation (`best_future_reward`):** Inspects all legal `(pile, count)` moves in a given game state and returns the highest known Q-value (defaulting to `0` for unseen pairs or terminal states).
- **$\varepsilon$-Greedy Action Selection (`choose_action`):** Balances exploration (random legal moves when `epsilon=True` with probability `self.epsilon`) and exploitation (choosing the highest-value action).
- **Self-Play Training & Interactive Play (`train` & `play`):** Simulates thousands of training games automatically and drops you straight into an interactive match against the trained agent.

## 📁 Project Structure

```text
nim/
├── nim.py          # Game logic (Nim), RL agent (NimAI), training loop, and CLI match runner
└── README.md       # Project overview and usage guide
🚀 Getting Started
Prerequisites
Python 3.10+ (CS50 AI targets Python 3.10–3.12; no third-party packages are required beyond Python's standard library).

Installation
Bash
git clone [https://github.com/ZayedSheikh/cs50ai-nim.git](https://github.com/ZayedSheikh/cs50ai-nim.git)
cd cs50ai-nim
🎮 Usage
Run play.py (or nim.py, depending on your entry script) to train the agent via self-play and start a game:

Bash
python play.py
Example terminal flow:

Plaintext
Playing training game 1
Playing training game 2
...
Playing training game 10000
Done training
Piles:
Pile 0: 1
Pile 1: 3
Pile 2: 5
Pile 3: 7
AI's Turn
AI chose to take 1 from pile 2.
Author
👤 Zayed Sheikh

LinkedIn: @zayed-sheikh-trizform

Show your support
Give a ⭐️ if this project helped you!
