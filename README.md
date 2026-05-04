# IT3040 – Assignment 1 (Transliteration Accuracy Testing)

## 📌 Objective

This project tests the accuracy of the Chat Sinhala transliteration system:
https://www.pixelssuite.com/chat-translator

The goal is to identify incorrect transliterations using automated test cases.

---

## 📂 Project Structure

* `Assignment 1 - Test cases.xlsx` → Contains 50 negative test cases
* `test_automation/` → Playwright automation scripts
* `README.md` → Instructions to run the project

---

## ⚙️ Requirements

* Python 3.x
* Playwright

---

## 🛠️ Setup Instructions

### 1. Install dependencies

```bash
pip install playwright
playwright install
```

---

### 2. Run the automation

```bash
py test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator"
```


