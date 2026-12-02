# 👑 Emotion Detector – Facial Expression Intelligence

<p align="center">   <img src="https://img.shields.io/badge/AI-Facial%20Expression%20Detection-8A2BE2?style=for-the-badge" />   <img src="https://img.shields.io/badge/JavaScript-Vanilla-yellow?style=for-the-badge&logo=javascript" />   <img src="https://img.shields.io/badge/HTML5-Frontend-orange?style=for-the-badge&logo=html5" />   <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge" /> </p>

<p align="center">   **An AI-powered facial expression detection and analytics platform that brings real-time facial expression intelligence directly to your browser.** </p>

---

## 📌 About The Project

**Emotion Detector** is a browser-based AI facial expression detection and analytics application designed to identify and analyze facial expressions using webcam input and uploaded video files.

The application uses face-api.js and pre-trained facial expression recognition models to detect faces, estimate expression categories, track multiple faces, and visualize expression-related data through interactive dashboards.

Built with a premium royal-inspired interface featuring dark purple backgrounds, elegant gold accents, and modern glass-style components, the platform combines AI technology with an interactive analytics experience.

The application performs facial detection and expression inference locally in the browser without requiring a dedicated backend server.

## ✨ Key Features

### 🎭 1. Real-Time Facial Expression Detection

- Live webcam-based face detection.
- Real-time facial expression predictions.
- Multiple face detection and tracking.
- Facial bounding boxes with expression labels.
- Confidence percentage visualization.
- Live FPS and detected-face indicators.

### 🧠 2. Seven Expression Categories

The application recognizes seven facial expression categories:

| Expression  | Description                 |
| ----------- | --------------------------- |
| 😊 Happy    | Happy facial expression     |
| 😢 Sad      | Sad facial expression       |
| 😠 Angry    | Angry facial expression     |
| 😲 Surprise | Surprised facial expression |
| 😨 Fear     | Fearful facial expression   |
| 🤢 Disgust  | Disgusted facial expression |
| 😐 Neutral  | Neutral facial expression   |

### ⚙️ 3. Custom Detection Settings

- Enable or disable individual expression categories.
- Adjustable detection sensitivity.
- Fast detection mode (224).
- Balanced detection mode (320).
- Precise detection mode (416).
- Optional voice feedback.
- Optional prediction history recording.

### 🔊 4. Voice Feedback

- Browser-based speech synthesis.
- Automatic voice announcements for detected expression changes.
- Manual voice feedback testing.
- Adjustable feedback through the voice toggle.

### 📸 5. Screenshot Capture

- Capture the live webcam detection screen.
- Download screenshots in PNG format.
- Preview recently captured screenshots.
- Save visual detection results with timestamps.

### 📊 6. Emotion Analytics Dashboard

The analytics dashboard provides:

- Total prediction count.
- Dominant expression category.
- Average prediction confidence.
- Current detected-face count.
- Expression distribution doughnut chart.
- Live expression stream chart.
- Percentage-based expression analysis.
- Session, daily, and all-time history ranges.

### 🕘 7. Expression History

- Automatically record predictions when history saving is enabled.
- Store records in browser localStorage.
- Filter records by expression category.
- View timestamps and confidence values.
- Export history as CSV.
- Clear previously stored history.

### 📅 8. Daily Expression Reports

- Generate reports for selected dates.
- Calculate total predictions.
- Identify the dominant expression.
- Calculate average confidence.
- Identify peak activity hours.
- Display expression distribution.
- Visualize hourly activity.
- Download reports as HTML.
- Print reports or save them as PDF through the browser.

### 🎞️ 9. Video Analysis

- Upload MP4, WebM, and MOV videos.
- Drag-and-drop video uploading.
- Analyze video frames at configurable intervals.
- Detect multiple faces in video frames.
- Display expression predictions.
- Show video emotion distribution.
- Generate expression timelines.
- View frame-by-frame analysis results.
- Export video analysis results as CSV.
- Cancel an ongoing analysis.

---

## 🛠️ Technologies Used

| Technology           | Purpose                                   |
| -------------------- | ----------------------------------------- |
| HTML5                | Application structure                     |
| CSS3                 | Styling and responsive interface          |
| JavaScript           | Application logic                         |
| face-api.js          | Face detection and expression recognition |
| Tiny Face Detector   | Lightweight face detection                |
| Face Expression Net  | Facial expression classification          |
| Chart.js             | Interactive analytics charts              |
| Web Speech API       | Voice feedback                            |
| Browser localStorage | Local prediction history                  |
| HTML Canvas API      | Webcam rendering and screenshot capture   |

## 🏗️ Project Architecture

```text
Emotion-Detector/
│
├── emotion-detector.html
│
└── README.md
```

The application is implemented as a standalone HTML file containing its CSS, JavaScript, interface components, and application logic.

External libraries and AI model files are loaded through CDN resources.

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Google Chrome recommended).
- Webcam access for real-time detection.
- Internet connection to load external libraries and AI models.
- Python installed (for running a local HTTP server).

### Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/Emotion-Detector.git
```

**Step 2: Navigate to the project folder**

```bash
cd Emotion-Detector
```

**Step 3: Start a local server**

```bash
python -m http.server 8000
```

**Step 4: Open the application**

Visit:

```text
http://localhost:8000/emotion-detector.html
```

**Step 5: Start detecting**

1. Allow webcam permission.
2. Click Start Camera.
3. Wait for AI models to load.
4. Observe the detected faces and expression predictions.
5. Explore Dashboard, History, Daily Report, and Video Analysis.

## 🔍 How It Works

The application follows a browser-based AI processing workflow:

```text
       Webcam / Video Upload
                |
                v
         Video Frame Input
                |
                v
          Face Detection
                |
                v
      Facial Expression Model
                |
                v
       Expression Probabilities
                |
                v
       Category Normalization
                |
                v
        Expression Prediction
                |
       +--------+---------+
       |        |         |
       v        v         v
    Live UI   History   Analytics
       |        |         |
       v        v         v
   Face Box   CSV      Charts
   + Label   Reports   Dashboard
```

## 🔐 Privacy & Data Handling

Privacy is an important part of the application design.

- Webcam processing takes place inside the browser.
- Video files are processed locally using browser-based models.
- The application does not implement a backend upload endpoint.
- Prediction history is stored in browser localStorage.
- Users can clear their stored history.
- Screenshots and reports are downloaded directly through the browser.

**Important:** External CDN resources, fonts, and AI model files are downloaded when the application loads. The application does not transmit webcam footage to its own backend, but external resource requests still require an internet connection.

## ⚠️ Limitations

- Facial expression predictions are estimates, not definitive measurements of a person's actual emotional state.
- Detection quality can vary depending on lighting, camera quality, face position, and image conditions.
- AI models and external libraries require internet access to load.
- Webcam access generally requires HTTPS or localhost.
- Browser localStorage is device- and browser-specific.
- Processing speed depends on the device and browser.
- Video analysis performance depends on video duration and selected frame interval.

## 🔮 Future Enhancements

Potential improvements for future versions:

- Advanced expression analytics.
- More detailed historical visualizations.
- Cloud synchronization with user authentication.
- Database integration.
- Improved face tracking.
- Advanced reporting and export options.
- Additional model support.
- More configurable video analysis.

## 👨‍💻 Developer

**Ebinezer Jeba Samuel**

Aspiring Software Engineer | AI & ML Enthusiast | Web Developer

- GitHub: [https://github.com/Ebinezer-cloud](https://github.com/Ebinezer-cloud)
- LinkedIn: [https://www.linkedin.com/in/ebinezer-n-ab8b61392/](https://www.linkedin.com/in/ebinezer-n-ab8b61392/)
- LeetCode: [https://leetcode.com/u/6UPtksX3aM/](https://leetcode.com/u/6UPtksX3aM/)

## 📄 License

No license is currently specified. Add a LICENSE file to define the permissions for using, modifying, and distributing this project.

---

<p align="center">
  **👑 Emotion Detector**
  <br/>
  *Bringing Facial Expression Intelligence to Your Browser.*
</p>
