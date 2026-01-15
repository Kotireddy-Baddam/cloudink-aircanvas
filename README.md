

## CloudInk

### Introduction

CloudInk is a prototype interactive virtual smartboard that enables touchless writing and interaction using hand gestures captured through a webcam. The project explores gesture-based human–computer interaction by replacing traditional input devices with real-time computer vision techniques.

The system is implemented in Python and processes live video input to detect hand movements and fingertip positions, which are mapped to actions on a digital canvas.

---

### What this project solves

Most digital whiteboards require physical input such as touchscreens, styluses, or a mouse. CloudInk investigates an alternative approach where users can write and interact with a virtual board using only hand gestures in free space.

The project focuses on:

* Touchless interaction with a digital canvas
* Gesture-driven writing and board control
* Real-time vision-based input without external hardware

---

### What to expect

* Real-time hand detection and fingertip tracking
* Gesture-based interaction with a virtual canvas
* Core actions supported:

  * Writing on the board
  * Erasing content
  * Moving or clearing the canvas
* Gesture-triggered screenshot capture
* Experimental AI-assisted question answering using a local FastAPI server and a language model API

---

### Project status

This is a **working prototype** developed for research and learning purposes. The emphasis is on interaction design and system integration rather than production-level reliability or deployment.

---

### Limitations

* Performance is sensitive to lighting conditions and background clutter
* Interaction is primarily designed for single-hand use
* Gesture recognition relies on predefined landmark rules and thresholds
* AI integration is optional and experimental
