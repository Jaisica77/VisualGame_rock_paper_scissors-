# ✋ AI Rock Paper Scissors using Hand Gestures

A real-time **Rock Paper Scissors** game built using **Computer Vision** and **MediaPipe**, where the player competes against an AI using **hand gestures detected via webcam**.

This project demonstrates real-time video processing, gesture recognition, and interactive game logic.

---

## 🚀 Features
- 🎥 Real-time hand gesture detection using webcam
- ✋ Gesture-based Rock / Paper / Scissors recognition
- 🤖 AI opponent with random move selection
- 🧮 Score tracking for player and AI
- ⏱ Timer-based round system
- 🖥 Interactive UI using OpenCV

---

## 🛠 Tech Stack
- **Python 3.10**
- **OpenCV**
- **MediaPipe**
- **NumPy**

---

## 📁 Project Structure
├── rps_hand_ai_main.py
├── README.md
├── .gitignore


---

## ▶️ How to Run the Application (Step-by-Step)

Follow the steps below to successfully run the project on your system.

---

### 1️⃣ Prerequisites
- Python **3.10.x** (recommended)
- Webcam enabled
- Git installed
- VS Code (recommended)

Check Python version:
python --version
## ▶️ Steps to Run the Project (Step-by-Step)

### 1️⃣ Clone the Repository

git clone https://github.com/Jaisica77/VisualGame_rock_paper_scissors-.git


### 3️⃣ Create a Virtual Environment

python -m venv venv

### 4️⃣ Activate the Virtual Environment
for Windows

venv\Scripts\activate


for Linux / macOS

source venv/bin/activate

### 5️⃣ Upgrade pip (Recommended)
python -m pip install --upgrade pip

### 6️⃣ Install Required Libraries one by one:

pip install opencv-python

pip install mediapipe

pip install numpy

### 7️⃣ Run the Application

python rps_hand_ai_main.py

# Common Error & Fix (MediaPipe Issue)

If you encounter the following error:

AttributeError: module 'mediapipe' has no attribute 'solutions'


## Follow these steps to fix it:

🔧 Fix Steps

Ensure there is no file or folder named mediapipe inside the project directory.

### 1.Completely uninstall MediaPipe:(2 times)

pip uninstall mediapipe -y

pip uninstall mediapipe -y


### 2.Clear pip cache:

pip cache purge


### 3.Install a stable MediaPipe version:

pip install mediapipe==0.10.9


### 4.Verify the installation:

python -c "import mediapipe as mp; print(mp.solutions.hands)"


If this command prints a valid output, MediaPipe is installed correctly.

### 5.Then run the application again:

python rps_hand_ai_main.py

## 🎮 How to Play the Game

- Make sure your **webcam is enabled**
- A window titled **“AI Rock Paper Scissors”** will open
- Show your hand clearly in front of the camera

### Hand Gestures
- ✊ **Rock** → All fingers down  
- ✋ **Paper** → All fingers up  
- ✌ **Scissors** → Index and middle fingers up  

The AI will automatically choose its move, and the winner will be displayed on the screen along with updated scores.

---

## 🛑 How to Stop the Game

You can stop the application safely using **any one** of the following methods:

### ✅ Method 1: Keyboard (Recommended)
- Press **Q** while the game window is open

### ✅ Method 2: Terminal
- Click on the terminal and press **Ctrl + C**

The webcam will be released properly and all windows will close automatically.



