<div align="center">
   <h1> KeyLogger ⌨️ </h1>

   <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge" />
   <img src="https://img.shields.io/badge/PyQt-41CD52?style=for-the-badge" />
   <img src="https://img.shields.io/badge/Keyboard-blue?style=for-the-badge" />
   <img src="https://img.shields.io/badge/Utility-Keylogger-BF616A?style=for-the-badge" />
</div>

## 📌 Overview

**KeyLogger** is a modern, professional keystroke capture application built with Python and PyQt providing a distraction-free live feed while accurately logging session data for diagnostic or authorized monitoring purposes.

## 🎯 Objectives

- **Real-Time Capture:** Intercept and display keystrokes instantly in a clean UI.
- **Secure Logging:** Store session data with precise timestamps in a persistent text format.
- **System Compatibility:** Ensure seamless operation on Linux environments requiring elevated permissions.

## 🛠 Features

- **Clean Live Feed:** Intelligently handles special keys like `CAPS LOCK`, `BACKSPACE`, and `DELETE` to keep the visual display clutter-free.
- **Accurate Logging:** Automatically captures session activity to [`capture.txt`](capture.txt) with entry and exit markers.
- **Numpad Optimized:** Full support for dedicated numpad keys, ensuring accurate character registration.
- **Custom Frameless Window:** A modern design featuring custom title bars, shadows, and smooth drag-move functionality.

## 🎨 Color Palette Reference (Nord Theme)

| Palette  | Background                                                                                                         | Foreground                                                                                                         | Accents                                                                                                                                                                       | Status                                                                                                                                                                        |
| :------- | :----------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nord** | ![#2e3440](https://img.shields.io/badge/-2e3440-2e3440)<br>![#3b4252](https://img.shields.io/badge/-3b4252-3b4252) | ![#d8dee9](https://img.shields.io/badge/-d8dee9-d8dee9)<br>![#eceff4](https://img.shields.io/badge/-eceff4-eceff4) | ![#81a1c1](https://img.shields.io/badge/-81a1c1-81a1c1)<br>![#88c0d0](https://img.shields.io/badge/-88c0d0-88c0d0)<br>![#5e81ac](https://img.shields.io/badge/-5e81ac-5e81ac) | ![#a3be8c](https://img.shields.io/badge/-a3be8c-a3be8c)<br>![#ebcb8b](https://img.shields.io/badge/-ebcb8b-ebcb8b)<br>![#bf616a](https://img.shields.io/badge/-bf616a-bf616a) |

## 📁 Project Structure

```text
.
├── assets/                     # Application branding and window icons
├── results/                    # Performance plots, UI screenshots and demo video
├── app.bin                 # The Python built binary
├── capture.txt                 # Output file for all captured keystrokes
├── main.py                     # Core application logic and UI
├── requirements.txt            # Python package dependencies
└── README.md                   # Project documentation
```

## 🚀 Working

1. **Initialization**  
   The application initializes the PyQt GUI and calculates the system scaling for a frameless display.

2. **System Hooking**  
   Utilizes the `keyboard` library to create a global system hook for intercepting keystrokes across all applications.

3. **Event Processing**  
   Processes raw key events to translate modifiers (Shift/Caps) and map special keys (Numpad, Function keys) for the live feed.

4. **Live Display & Logging**  
   Emits signals to the main UI thread to update the text area and simultaneously appends formatted data to [`capture.txt`](capture.txt).

## ⚙️ Installation & Usage

### 1 Clone the repository

[![Git](https://img.shields.io/badge/Git-F05032?style=plastic)](https://git-scm.com/downloads)
[![Project](https://img.shields.io/badge/Project-Repository-blue?style=plastic)](https://github.com/akshatjasrotia85/keylogger)

```bash
git clone https://github.com/akshatjasrotia85/keylogger.git
cd keylogger
```

### 2 Install dependencies

#### Create a virtual environment

[![Python](https://img.shields.io/badge/Python-3776AB?style=plastic)](https://www.python.org/downloads/)

```bash
python -m venv venv
```

#### Activate it

```bash
# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate
```

#### Install Libraries

[![Pip](https://img.shields.io/badge/pip-install-blue?style=plastic)](https://pip.pypa.io/en/stable/installation/)
[![PyQt](https://img.shields.io/badge/PyQt-41CD52?style=plastic)](https://pypi.org/project/PyQt5/)
[![Keyboard](https://img.shields.io/badge/Keyboard-blue?style=plastic)](https://pypi.org/project/keyboard/)

```bash
pip install -r requirements.txt
```

### 3 Run the Application

```bash
# Windows
python main.py

#Linux/macOS
sudo venv/bin/python main.py
```

### 4 Build Standalone Executable

[![Nuitka](https://img.shields.io/badge/Nuitka-blue?style=plastic)](https://nuitka.net/)

```bash
nuitka --onefile --enable-plugin=pyqt5 --include-data-dir=assets=assets --remove-output main.py -o app.bin
```

- `--onefile` builds a standalone executable
- `--enable-plugin=pyqt5` enables the PyQt plugin
- `--include-data-dir=assets=assets` includes the assets directory
- `--remove-output` removes the intermediate files
- `main.py` is the entry point
- `-o app.bin` sets the output filename to [`app.bin`](app.bin)

Run the application:

```bash
#Windows
app.bin

#Linux/macOS
sudo ./app.bin
```

## 📽️ Visuals & Results

### 🏠 Main Interface

<img src="results/ui.png"></img>

### 🎬 Demo Video

[results/video.mp4](results/video.mp4)

## 🔮 Future Improvements

> Real-time capturing of keystrokes of computer where the application is runned and displaying it to another computer.

## 👤 Author

[![Email](https://img.shields.io/badge/Email-D14836?style=plastic)](mailto:akshatjasrotia85@gmail.com)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=plastic)](https://youtube.com/@akshatjasrotia85)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=plastic)](https://instagram.com/akshatjasrotia85)
[![X](https://img.shields.io/badge/X-000000?style=plastic)](https://x.com/akshatj85)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=plastic)](https://linkedin.com/in/akshat-jasrotia-6b4445418)
[![Unstop](https://img.shields.io/badge/Unstop-1C4980?style=plastic)](https://unstop.com/u/skenatwz97640)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=plastic)](https://leetcode.com/u/akshatjasrotia85/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=plastic)](https://github.com/akshatjasrotia85)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=plastic)](https://hub.docker.com/u/akshatj85)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF6B35?style=plastic)](https://akshatjasrotia85.github.io/akshatjasrotia85/)
