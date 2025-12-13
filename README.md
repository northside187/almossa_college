# Advanced Emergency Simulator - First Aid and CPR Test (Single File Version)

## 📋 Project Description

This project is an interactive **First Aid and CPR Test** developed for the Almoosa College of Health Sciences, now implemented in a single, self-contained `index.html` file. It provides a comprehensive assessment tool for testing knowledge of emergency medical procedures.

## ✨ Features

### 🎯 Core Features
- **20 Comprehensive Questions**: Covering essential first aid and CPR topics.
- **Interactive Quiz Interface**: User-friendly design with immediate feedback.
- **Progress Tracking**: Visual progress bar showing quiz completion.
- **Detailed Results**: Comprehensive score breakdown with answer review.

### ⏱️ Digital Timer (NEW)
- **10-Minute Countdown**: Test duration is limited to 10 minutes.
- **Real-Time Display**: Shows remaining time in MM:SS format.
- **Color Indicator**: Timer turns red when 1 minute or less remains.
- **Auto-Submit**: Test automatically submits when time runs out.
- **Restart Capability**: Timer resets when you restart the quiz.

## 📁 Project Structure

```
├── index.html             # Main quiz application (HTML, CSS, and JavaScript in one file)
├── .gitignore             # Git ignore rules
├── README.md              # This file
```

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No installation required - it's a pure HTML/CSS/JavaScript application

### How to Use

1. **Open the Application**
   ```bash
   # Simply open the HTML file in your browser
   open index.html
   ```

2. **Take the Test**
   - Read each question carefully.
   - Select your answer from the provided options.
   - Click "Next" to proceed to the next question.
   - The timer will count down from 10:00 minutes.
   - Complete all questions before time runs out.

## ⏱️ Timer Configuration

### Timer Features
- **Duration**: 10 minutes (600 seconds)
- **Display Format**: MM:SS (Minutes:Seconds)
- **Color Changes**:
  - Initial color is set in the HTML style.
  - Red when ≤ 1 minute remains.
- **Auto-Submit**: Automatically submits the test when time expires.
- **Reset**: Timer resets to 10:00 when you click "Restart".

### Timer Customization
To change the timer duration, search for `TIME_LIMIT_SECONDS` in the `index.html` file and change the value (e.g., change `600` to `300` for 5 minutes).

## 💻 Technical Stack

- **HTML5**: Semantic markup and structure.
- **CSS3**: Modern styling (embedded in `<style>` tags).
- **JavaScript (ES6+)**: Interactive functionality and timer logic (embedded in `<script>` tags).
- **Font Awesome**: Icon library for visual elements (via CDN).

## 👥 Credits

This project is based on the work of the Almoosa College of Health Sciences development team.

## ⚠️ Disclaimer

This application is provided for **health education purposes only** and is **not a substitute for certified first aid training**. For emergency situations, always contact professional emergency services immediately.

---

**Last Updated**: December 2025
**Version**: 3.0 (Single File with Digital Timer)
