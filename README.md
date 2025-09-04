# rock-paper-scissors

- Created at: 2025-09-04
- Created by: `🐢 Arun Godwin Patel @ Code Creations`

## Table of contents

- [Setup](#setup)
  - [System](#system)
  - [Running the code](#running-the-code)
- [Walkthrough](#walkthrough)
  - [Code Structure](#code-structure)
  - [Tech stack](#tech-stack)
  - [Build from scratch](#build-from-scratch)
    - [1. Create your script](#1-create-your-script)
    - [2. Run the game](#2-run-the-game)

## Setup

### System

This code repository was tested on the following computers:

- Windows 11
- macOS Sonoma

At the time of creation, this code was built using `Python 3.13.7`.

### Running the code

```bash
python main.py
```

## Setup

### Code Structure

```
rock-paper-scissors
│   main.py
│   README.md
```

- main.py → contains the full game logic.
- README.md → provides an overview of the project, setup instructions, and other relevant information.

### Tech stack

**Language**

- `Python 3`

**Libraries**

- `random` (built-in)

### Build from scratch

#### 1. Create your script

```python
import random

print("🎮 Welcome to Rock, Paper, Scissors!")
print("Type 'rock', 'paper', or 'scissors' to play. Type 'quit' to stop.\n")

choices = ["rock", "paper", "scissors"]

while True:
    user_choice = input("Your choice: ").lower()

    if user_choice == "quit":
        print("👋 Thanks for playing! Goodbye.")
        break

    if user_choice not in choices:
        print("❌ Invalid choice. Please choose rock, paper, or scissors.\n")
        continue

    computer_choice = random.choice(choices)
    print(f"💻 Computer chose: {computer_choice}")

    if user_choice == computer_choice:
        print("🤝 It's a tie!\n")
    elif (
        (user_choice == "rock" and computer_choice == "scissors")
        or (user_choice == "paper" and computer_choice == "rock")
        or (user_choice == "scissors" and computer_choice == "paper")
    ):
        print("✅ You win!\n")
    else:
        print("😢 You lose!\n")
```

#### 2. Run the game

```bash
python main.py
```

This completes your first Python script!

## Happy coding! 🚀

```bash
🐢 Arun Godwin Patel @ Code Creations
```
