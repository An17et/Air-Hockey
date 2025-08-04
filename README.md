# 🏑 Air Hockey

A real-time, webcam-driven air hockey game built with Python, NumPy, and OpenCV.  
Use your hands (detected via simple color segmentation) to control two paddles and compete against yourself or a friend!

---

## 🎮 Features

- **Hand‐tracking paddles**  
  Calibrate two color ranges to map your hand positions (left/right) to on-screen paddles.
- **Physics‐based ball**  
  The puck moves with speed and bounces off walls and paddles realistically.
- **Collision handling**  
  Detects and responds to paddle–puck collisions, changing ball direction and speed.
- **Score keeping**  
  Tracks goals for each side and displays live score.
- **Easy calibration**  
  Interactive trackbars let you tune HSV color thresholds until your hands are reliably detected.

---

## 🛠️ Installation

1. **Clone the repo**  
   ```bash
   git clone https://github.com/An17et/Air-Hockey.git
   cd Air-Hockey
    ```

2. Install1 required packages
```bash
pip install numpy opencv-python
```

## 🚀 Usage
1. Run the game
```bash
python main.py
```
2. Calibrate your hand colors
- A window with six trackbars will open.
- Use the sliders to set H_min, H_max, S_min, S_max, V_min, V_max so that your hand region shows up as white in the mask view.
- Close the calibration window when you’re happy with detection.
3. Play
- Place your left‐hand (or colored object) in view to control the blue paddle on the left.
- Place your right‐hand (or another colored object) to control the green paddle on the right.
- Try to hit the puck past your opponent’s goal line.
- Press q to quit.

## 📂 Project Structure
```bash
Air-Hockey/
├── main.py                 # Entry‐point: sets up capture, game loop, rendering
└── utils/
    ├── Ball.py             # Ball class: movement, drawing, wall bounces
    ├── Paddle.py           # Paddle class: position, drawing
    ├── Ball.py             # Puck behavior and reset on goal
    ├── collision.py        # handle_collision(ball, paddles, frame)
    ├── constants.py        # WIDTH, HEIGHT, paddle offsets, colors
    ├── Score.py            # Score class: incrementing & displaying score
    └── hand_detection.py   # HandDetection: color thresholding + trackbars
```

🤝 Contributing
- Fork it ( https://github.com/An17et/Air-Hockey/fork ).
- Create your feature branch (git checkout -b feature/YourFeature).
- Commit your changes (git commit -m 'Add awesome feature').
- Push to the branch (git push origin feature/YourFeature).
- Open a Pull Request.
