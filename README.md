# 🛡 CyberShield AI - Phishing Detection System

CyberShield AI is a Machine Learning based phishing URL detection system built using Flask, Python, and a Chrome Extension.

It scans URLs in real-time and detects whether a website is Safe or Phishing using extracted URL features and an ML model.

---

# 🚀 Features

✅ Machine Learning phishing detection  
✅ Real-time URL scanning  
✅ Flask Web Dashboard  
✅ Chrome Extension Support  
✅ Minimal Cybersecurity UI  
✅ Confidence Score Detection  
✅ URL Feature Extraction  
✅ Modern Cybersecurity Project

---

# 📁 Project Structure

```bash
phishing-detector/
│
├── app.py
├── run.py
├── train_model.py
├── requirements.txt
│
├── model/
│   └── phishing_model.pkl
│
├── dataset/
│   └── urls.csv
│
├── utils/
│   ├── feature_extractor.py
│   └── scanner.py
│
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
└── extension/
    ├── manifest.json
    ├── popup.html
    ├── popup.js
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
