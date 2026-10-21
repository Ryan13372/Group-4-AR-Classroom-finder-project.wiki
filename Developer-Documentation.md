# Developer Documentation

Welcome to the Developer Guide for **AR Classroom Finder**. This document gives a high-level overview of how the app works behind the scenes and how the software is structured.

---

## 🎯 High-Level Purpose

The core goal of this app is to take indoor navigation data (map routes and room coordinates) and overlay it onto a live camera feed using Augmented Reality (AR). This helps users visualize real-time directions on their phone screen.

---

## 🧠 System Overview & Architecture

The app is built around three primary systems working together:

1. **User Interface (UI):**
   * Handles user inputs like searching for room numbers, displaying landing screens, and showing status alerts.

2. **Routing & Map Logic:**
   * Takes the user's current location and selected destination room to calculate the shortest path through campus hallways.

3. **AR & Camera Engine:**
   * Accesses the device's camera and motion sensors to anchor 3D directional arrows onto the real-world view in real time.

---

## 💡 Key Development Guidelines

* **Code Organization:** Keep UI elements, helper functions, and AR logic separated into distinct folders for clean maintenance.
* **Performance First:** AR rendering can be resource-heavy. Ensure camera streams and 3D overlays run smoothly without draining device battery excessively.
* **Testing:** Always test AR features on actual mobile devices, as desktop simulators cannot fully mimic real-world camera movement and indoor positioning.