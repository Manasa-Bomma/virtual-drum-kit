# Virtual Drum Kit 🥁

## Project Overview
The *Virtual Drum Kit* is an interactive web application that transforms a user's keyboard or mouse into a full percussion suite. This project focuses on high-performance event handling and low-latency audio playback to simulate a real-world musical experience.

## Why I Built This
This project was a deep dive into *Asynchronous JavaScript* and *Higher-Order Functions*. I wanted to master how the browser handles multiple simultaneous inputs (keyboard triggers + mouse clicks) and how to map specific key codes to unique audio files dynamically.

## Key Features
* *Dual-Mode Interaction:* Fully functional via mouse clicks and keyboard shortcuts (W, A, S, D, J, K, L).
* *Dynamic Audio Mapping:* Uses a JavaScript switch statement to efficiently route different inputs to their respective high-quality drum sounds.
* *Visual Feedback System:* Implemented "active state" animations that provide instant visual cues when a drum is triggered, mimicking a physical strike.
* *Optimized DOM Performance:* Utilizes efficient event listeners to ensure zero lag between input and sound output.

## Technical Skills Applied
* *JavaScript (DOM Manipulation):* Extensive use of addEventListener and the Audio() constructor.
* *HTML5 Audio API:* Managed multiple audio streams for simultaneous playback.
* *CSS3:* Advanced button styling, transitions, and shadow effects for "pressed" states.

## How to Run
1. Clone the repository.
2. Open index.html.
