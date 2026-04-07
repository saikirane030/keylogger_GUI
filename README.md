#  Keylogger Project Using Python

##  Overview
This project is a Python-based keylogger application that captures keyboard inputs and stores them in both text and JSON formats. It also includes a simple graphical user interface (GUI) to control the keylogging process.

---

##  Objectives
- To understand keyboard event handling in Python
- To capture keystrokes using a library
- To store data in structured (JSON) and unstructured (text) formats
- To design a simple GUI using tkinter
- To integrate multiple modules into one application

---

##  Technologies Used
- Python
- tkinter (for GUI)
- pynput (for capturing keyboard input)
- json (for structured data storage)

---

##  Features
- Start and Stop keylogging using GUI buttons
- Captures both key press and key release events
- Stores logs in:
  - Text file (`key_log.txt`)
  - JSON file (`key_log.json`)
- Formats special keys (Enter, Space, Backspace)
- Simple and user-friendly interface

---

##  How It Works
1. The user clicks the **Start** button.
2. The keylogger starts listening to keyboard inputs.
3. Every key press and release is captured.
4. Data is stored:
   - As readable text in `key_log.txt`
   - As structured events in `key_log.json`
5. The user clicks **Stop** to end logging.
