 🎯 3D Pose and Action Comparison using Mediapipe

This project leverages **MediaPipe's 3D pose estimation** to compare and analyze human actions from two different video sources. It calculates joint angles and visualizes key motion differences between subjects side by side.

📌 Features

- 🧍‍♂️ 3D Pose Estimation using MediaPipe
- 🔍 Frame-by-frame angle comparison of major joints
- 📐 Real-time angle difference visualization
- 🎥 Side-by-side output video for clear comparison
- 📊 Suitable for analyzing:
  - Sports performance
  - Rehabilitation posture
  - Action imitation and accuracy

🧠 Technologies Used

- Python 3
- OpenCV
- NumPy
- MediaPipe
- Google Colab

🚀 How It Works

1. Upload or provide paths to two input videos.
2. Detect keypoints using MediaPipe's 3D pose model.
3. Extract coordinates and calculate angles for key joint triplets:
   - Shoulders → Elbows → Wrists
   - Hips → Knees → Ankles
4. Compare angles from both videos and annotate frames.
5. Output a combined side-by-side video with:
   - Angles per joint
   - Angle difference overlays



