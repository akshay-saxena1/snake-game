
# Snake Game Using Python
-----
# Retro Snake Game 🐍

A classic arcade-style Snake game built using Python's standard `turtle` graphics library. Navigate the snake, eat the food to grow, and try to beat your high score without hitting the walls or your own tail\!

## 🎮 Game Features

  * **Classic Gameplay:** Simple, addictive movement mechanics.
  * **Dual Controls:** Supports both **WASD** and **Arrow Keys**.
  * **Score Tracking:** Real-time scoring and High Score tracking (for the current session).
  * **Dynamic Difficulty:** The game speed increases slightly every time you eat food.
  * **Clean UI:** minimalist design with a retro lime-green snake on a black background.

## 📋 Prerequisites

You need **Python 3.x** installed on your computer.

**Note:** This game uses the `turtle`, `time`, and `random` modules, which are included in the standard Python library. **No external pip installations are required.**

## 🚀 How to Run

1.  **Save the Code:**
    Save your Python script as `snake_game.py`.

2.  **Run the Script:**
    Open your terminal or command prompt, navigate to the folder containing the file, and run:

    ```bash
    python snake_game.py
    ```

3.  **Play:**
    A window will open. The game starts immediately (the snake is stationary until you press a key).

## 🕹️ Controls

| Action | WASD Keys | Arrow Keys |
| :--- | :---: | :---: |
| **Move Up** | `W` | `↑` |
| **Move Down** | `S` | `↓` |
| **Move Left** | `A` | `←` |
| **Move Right** | `D` | `→` |

## 🧠 How It Works

For those interested in the code logic:

1.  **Screen Setup:** Initializes a 600x600 window and turns off automatic screen updates (`wn.tracer(0)`) to allow for smooth custom animation.
2.  **The Snake:** The head is a turtle object. The body is a list (`segments`) of turtle objects.
3.  **Movement Logic:**
      * The "Head" moves in the current direction.
      * The body segments move in reverse order: the last segment moves to the position of the second-to-last, and so on, until the first segment moves to where the head was.
4.  **Collision Detection:**
      * **Wall:** Checks if coordinates exceed ±290.
      * **Self:** Checks if the head distance to any body segment is less than 20 pixels.
5.  **Game Loop:** A `while True` loop handles movement, collisions, and screen updates continuously.

## 🛠️ Troubleshooting

  * **Window closes immediately:** Ensure you are running the script from a terminal/IDE that keeps the process alive. The code includes `wn.mainloop()`, which should keep the window open.
  * **"No module named tkinter":** On some Linux distributions, `tkinter` (required for Turtle) is not installed by default. You can install it via:
      * Ubuntu/Debian: `sudo apt-get install python3-tk`

## 📝 License

This is an open-source project for educational purposes. Feel free to modify and share\!

-----


