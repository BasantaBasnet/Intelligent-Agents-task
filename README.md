# Connect Four – Adversarial Search

## 1. Project Overview

This project implements the Connect Four game using Artificial Intelligence techniques from adversarial search.

The game is played on a 6 × 7 board. Two players take turns dropping their coloured discs into columns. The first player to connect four discs horizontally, vertically, or diagonally wins the game.

This project demonstrates how an AI agent can make decisions using Minimax and Alpha-Beta Pruning algorithms.

## 2. Features

- 6 × 7 interactive Connect Four board.
- Human vs Human gameplay.
- Human vs AI gameplay.
- Minimax algorithm with depth-limited search.
- Alpha-Beta Pruning to reduce unnecessary search.
- Heuristic evaluation function to estimate board positions.
- Centre-column preference for better strategic moves.
- Interactive visualisation using Matplotlib.

## 3. Technologies Used

- Python 3.11
- NumPy
- Matplotlib
- ipympl
- Jupyter Notebook

## 4. AI Algorithms

### Minimax Algorithm
Minimax is used to select the best possible move by considering the opponent's possible responses.

- Red player (+1): Maximising player.
- Yellow player (-1): Minimising player.

### Alpha-Beta Pruning
Alpha-Beta Pruning improves Minimax by skipping branches that cannot influence the final decision. This reduces the number of nodes explored during the search.

### Heuristic Evaluation
The heuristic function evaluates board positions based on:
- Potential four-disc winning combinations.
- Number of connected discs.
- Opportunities to complete a winning line.
- Centre-column preference.

## 5. Project Structure

```text
task/
│
├── Adversarial_Search.ipynb
├── environment.yml
└── README.md
```

## 6. Installation and Setup

### Step 1: Clone or download the project

Open the project folder in VS Code.

### Step 2: Create the Conda environment

```bash
conda env create -f environment.yml
```

### Step 3: Activate the environment

```bash
conda activate task
```

### Step 4: Open the notebook

Open `Adversarial_Search.ipynb` in VS Code.

Select the Python environment and run the notebook cells in order.

## 7. How to Play

### Human vs Human
- Two human players take turns.
- Select a column to drop a disc.
- The first player to connect four discs wins.

### Human vs AI
- The human player selects a column.
- The AI calculates its move using the search algorithm.
- The game continues until a player wins or the board is full.

## 8. How to Run

Run all notebook cells in order, starting from the environment setup and board initialisation sections.

Use the interactive game interfaces provided in the notebook to play.

## 9. Learning Outcomes

Through this project, the following concepts are demonstrated:

- Adversarial search.
- Game-tree exploration.
- Minimax decision-making.
- Alpha-Beta Pruning.
- Heuristic evaluation.
- Intelligent agent behaviour.

## 10. Author
Basanta Basnet


