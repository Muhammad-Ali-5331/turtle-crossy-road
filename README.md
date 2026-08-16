# Turtle Crossy Road

A Frogger-style arcade game built with Python's `turtle` module. Guide a turtle across a busy road without getting hit by oncoming cars — each level the cars get faster.

---

## Gameplay

- Move the turtle **up** using the `↑` arrow key
- Avoid the randomly colored cars coming from the right
- Reach the top of the screen to complete the level
- Each level cleared increases car speed — how far can you get?
- A collision ends the game and displays **GAME OVER**

---

## How It Works

**Game loop (`main.py`):**
- `time.sleep(cars.cars_speed)` controls the tick rate — lower value = faster game
- Each tick: a new car spawns (1-in-6 random chance), all cars move left, screen updates
- Collision detection checks if any car is within 20px of the player
- On finishing a level: player resets to start, car speed multiplied by `0.9` (10% faster)

**Classes:**

| Class | File | Responsibility |
|---|---|---|
| `Player` | `player.py` | Turtle shape, upward movement, finish line detection, reset to start |
| `CarManager` | `car_manager.py` | Spawning cars at random Y positions, moving them left, collision detection |
| `Scoreboard` | `scoreboard.py` | Displays and updates level counter, shows GAME OVER |

---

## Project Structure

```
turtle-crossy-road/
├── main.py          # Game loop — screen setup, event binding, win/lose logic
├── player.py        # Player class — movement and finish line check
├── car_manager.py   # CarManager class — car spawning, movement, collision
└── scoreboard.py    # Scoreboard class — level display and game over screen
```

---

## Setup

### 1. Clone & run

```bash
git clone https://github.com/Muhammad-Ali-5331/turtle-crossy-road.git
cd turtle-crossy-road
python main.py
```

`turtle` is part of the Python standard library — no extra install needed.

---

## Game Constants

| Constant | Value | Effect |
|---|---|---|
| Screen size | 600×600px | Fixed window |
| Player move distance | 10px per keypress | How far the turtle steps |
| Finish line Y | 280 | Top of the playfield |
| Starting car speed | `0.1s` sleep | Tick delay at level 1 |
| Speed multiplier | `×0.9` per level | 10% faster each level |
| Car spawn chance | 1 in 6 per tick | Controls traffic density |
| Collision radius | 20px | Distance threshold for a hit |
| Car colors | red, orange, yellow, green, blue, purple | Random per car |
