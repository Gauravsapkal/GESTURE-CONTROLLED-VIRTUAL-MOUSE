# Gesture Controlled Virtual Mouse

[![Python](https://img.shields.io/badge/Python-3.8-blue.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows-green.svg)](#)
[![License](https://img.shields.io/badge/License-GPL--3.0-orange.svg)](LICENSE)

Gesture Controlled Virtual Mouse is a Python computer-vision project that lets you control common mouse and system actions with hand gestures. It uses a webcam, OpenCV, MediaPipe hand tracking, PyAutoGUI, and Windows audio/brightness APIs to convert recognized hand positions into cursor movement, clicks, scrolling, drag-and-drop, volume control, and brightness control.

The project also includes a simple voice assistant named Proton. Proton can start or stop gesture recognition, search the web, open locations in Google Maps, navigate local files, copy and paste text, and report the current date or time.

## Project Highlights

- Webcam-based hand detection using MediaPipe.
- Gesture-only mode for direct virtual mouse control.
- Voice-assistant mode with a small Eel web interface.
- Cursor movement, left click, right click, double click, scrolling, drag-and-drop, and multi-select gestures.
- Pinch gestures for volume and brightness adjustment.
- Optional gloved-hand controller implementation in `src/Gesture_Controller_Gloved.py`.
- Windows-focused automation through PyAutoGUI, PyCAW, pywin32/comtypes, and screen-brightness-control.

## Demo Gestures

| Gesture | Preview | Action |
| --- | --- | --- |
| Neutral palm | <img src="demo_media/palm.gif" width="260" alt="Neutral palm gesture"> | Stops or pauses the current gesture action. |
| Move cursor | <img src="demo_media/move%20mouse.gif" width="260" alt="Move cursor gesture"> | Moves the pointer using the tracked fingertip position. |
| Left click | <img src="demo_media/left%20click.gif" width="260" alt="Left click gesture"> | Performs a single left click. |
| Right click | <img src="demo_media/right%20click.gif" width="260" alt="Right click gesture"> | Performs a single right click. |
| Double click | <img src="demo_media/double%20click.gif" width="260" alt="Double click gesture"> | Performs a double click. |
| Scroll | <img src="demo_media/Scrolling.gif" width="260" alt="Scrolling gesture"> | Controls horizontal and vertical scrolling with pinch movement. |
| Drag and drop | <img src="demo_media/drag%20and%20drop.gif" width="260" alt="Drag and drop gesture"> | Holds and drags items on screen. |
| Multi-select | <img src="demo_media/multiple%20item%20selection.gif" width="260" alt="Multiple item selection gesture"> | Selects multiple items. |
| Volume | <img src="demo_media/Volume%20control.gif" width="260" alt="Volume control gesture"> | Raises or lowers system volume. |
| Brightness | <img src="demo_media/Brigntness%20Control.gif" width="260" alt="Brightness control gesture"> | Raises or lowers display brightness. |

## Voice Commands

Use `python Proton.py` from the `src` folder to run the voice assistant. Commands are triggered with the wake word `Proton`.

| Command | What it does |
| --- | --- |
| `Proton launch gesture recognition` | Starts webcam-based gesture recognition. |
| `Proton stop gesture recognition` | Stops gesture recognition. |
| `Proton search <query>` | Opens a browser search for the query. |
| `Proton find a location` | Asks for a place and opens it in Google Maps. |
| `Proton list files` | Lists files from the configured root directory. |
| `Proton open <number>` | Opens the listed file or folder with that number. |
| `Proton go back` | Moves to the parent directory in file navigation. |
| `Proton date` | Speaks the current date. |
| `Proton time` | Speaks the current time. |
| `Proton copy` | Sends `Ctrl+C`. |
| `Proton paste` | Sends `Ctrl+V`. |
| `Proton bye` | Puts Proton to sleep. |
| `Proton wake up` | Wakes Proton again. |
| `Proton exit` | Exits the assistant. |

## Tech Stack

- Python
- OpenCV
- MediaPipe
- PyAutoGUI
- pynput
- SpeechRecognition
- pyttsx3
- Eel
- PyCAW
- screen-brightness-control

## Requirements

- Windows
- Python 3.8 is recommended for the most predictable dependency support.
- Webcam
- Microphone for voice assistant mode
- Internet connection for Google speech recognition, web search, maps, and Wikipedia features

## Installation

Clone this repository:

```bash
git clone https://github.com/Gauravsapkal/GESTURE-CONTROLLED-VIRTUAL-MOUSE.git
cd Gesture-Controlled-Virtual-Mouse
```

Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

If PyAudio or pywin32 installation fails through pip on Windows, install them through Conda:

```bash
conda install pyaudio
conda install pywin32
```

## Usage

Run gesture control only:

```bash
cd src
python Gesture_Controller.py
```

Run the Proton voice assistant and GUI:

```bash
cd src
python Proton.py
```

To stop gesture recognition, press `Enter` in the OpenCV webcam window or use the command `Proton stop gesture recognition` when running Proton.

## Project Structure

```text
Gesture-Controlled-Virtual-Mouse/
|-- demo_media/                  # Gesture and voice-command preview media
|-- src/
|   |-- Gesture_Controller.py    # Main MediaPipe gesture controller
|   |-- Gesture_Controller_Gloved.py
|   |-- Proton.py                # Voice assistant command loop
|   |-- app.py                   # Eel GUI launcher
|   `-- web/                     # Frontend files for the assistant UI
|-- requirements.txt
|-- LICENSE
`-- README.md
```

## Notes

- The current implementation is designed primarily for Windows.
- Some features control real mouse, keyboard, volume, and brightness state. Run the app in a comfortable test environment first.
- Good lighting and a clearly visible hand improve gesture recognition accuracy.
- The main gesture controller mirrors the x-axis for natural user-facing cursor movement.

## Author

Maintained by [Gaurav Sapkal](https://github.com/Gauravsapkal).
