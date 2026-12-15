# blackjack-agent

A blackjack game in C with an agent that teaches itself to play using **Q-learning**. There are no dependencies beyond the standard library.

![Blackjack agent running in a terminal](docs/screenshot.png)

## Quick start

```bash
git clone https://github.com/briannguyen03/blackjack-agent.git
cd blackjack-agent
gcc -O2 blackjack.c -o blackjackAgent
./blackjackAgent
```

Choose a mode from the menu:

- **`E`**: play blackjack yourself, starting with $100
- **`A`**: train the agent, then print its results and some sample decisions

Any other key quits.

## How it works

The agent learns a value for each action (stand or hit) in each state. A state has three parts:

- the player's total
- the dealer's face-up card
- whether the player holds a usable ace

It chooses actions with an epsilon-greedy policy, exploring less as training goes on. After a hit that doesn't end the hand, it updates its estimate with:

```
Q(s, a) ← Q(s, a) + α [ r + γ max Q(s', a') − Q(s, a) ]
```

When a hand ends there is no next state, so the target is just the reward: +1 for a win, 0 for a tie and −1 for a loss.

## Results

With the default settings (100,000 hands), the agent wins about **40.6%** of its training hands. That figure includes the random moves it makes while exploring.

After training, the full Q-table is written to `Qtablelog.txt`.

## Tuning

The hyperparameters are at the top of `startTrain()` in `blackjack.c`:

| Parameter | Default | Meaning |
|---|---|---|
| `alpha` | 0.1618 | Learning rate |
| `gamma` | 0.899 | Discount factor |
| `epsilon_start` | 0.314 | Starting exploration rate |
| `epsilon_end` | 0.02718 | Final exploration rate |
| `episodes` | 100,000 | Number of training hands |

To see the agent's decision in other situations, edit the states in `print_strategy_sample()`.

## Simplifications

- The agent can only hit or stand, with no doubling down or splitting.
- Hitting to exactly 21 counts as an immediate win in training, even if the dealer could also reach 21. This makes the win rate slightly optimistic.
- The deck is reshuffled before every hand, so card counting doesn't apply.
