Install this librabry:

- pip install opencv-python mediapipe numpy
How It Works:
- MediaPipe Hand Landmarks
- MediaPipe detects 21 hand landmarks.
![alt text](image.png)
![alt text](image-1.png)

Important points:
| Landmark | Description       |
| -------- | ----------------- |
| 4        | Thumb Tip         |
| 8        | Index Finger Tip  |
| 12       | Middle Finger Tip |
| 16       | Ring Finger Tip   |
| 20       | Pinky Tip         |


Click Detection:

Distance between:

Thumb Tip (4)
Index Tip (8)

is calculated:

distance = math.hypot(x2-x1, y2-y1)

If:

distance < 35

then key press occurs.

Future Improvements

You can extend this project with:

1. Shift Key
2. Caps Lock
3. Number Keyboard
4. Emoji Keyboard
5. Voice Typing
6. Predictive Text using NLP
7. AI Auto Completion using BERT/LLM
8. Gesture-based Delete Entire Word
9. Virtual Mouse + Keyboard Combined
10. PyAutoGUI Integration to type directly into Notepad/Word

This is the same style of virtual keyboard frequently used in advanced Computer Vision and Human-Computer Interaction projects.