# PyJiggler: The Python Mouse Jiggler 🐭

A simple, lightweight Python script that keeps your computer awake by periodically "jiggling" the mouse cursor.

This is perfect for preventing your computer from going to sleep or activating the screensaver during long downloads, presentations, or when you need to stay "active" on communication platforms like Teams or Slack.



## Features ✨

-   **Keeps PC Awake**: Simulates small, periodic mouse movements to prevent sleep mode and away statuses.
-   **Smart Detection**: The script automatically stops when you move the mouse yourself, so it never gets in your way.
-   **Lightweight**: Uses minimal system resources and has only one dependency (`pyautogui`).
-   **Customizable**: Easily adjust the jiggle interval, movement distance, and stop sensitivity at the top of the script.

---

## How It Works

The script checks your mouse position every few seconds. If the mouse hasn't been moved by the user, it moves the cursor by a tiny, random amount. If it detects that you've moved the mouse, it immediately stops running.

---

## Setup & Usage 🚀

### Step 1: Clone the Repository
```bash
git clone [https://github.com/pri-sin/mouse-jiggler.git]
cd mouse-jiggler
```

### Step 2: Install Dependencies
This script requires the `pyautogui` library. It's best practice to use a virtual environment.

1.  Create a `requirements.txt` file and add the following line:
    ```
    pyautogui
    ```
2.  Install the requirement:
    ```bash
    pip install -r requirements.txt
    ```

### Step 3: Run the Script
Execute the script from your terminal.

```bash
python mouse.py
```
You will see the message `Mouse jiggler running... Move your mouse to stop it.`

### Step 4: Stop the Script
To stop the jiggler, **simply move your mouse**. The script will detect your movement and exit automatically with the message `Mouse movement detected. Exiting.`
