Thirtysixstudios-Style Animated Website

An immersive, animation-driven React experience built using GSAP, Locomotive Scroll, HTML Canvas, and Tailwind CSS.
This project recreates the dynamic floating-image aesthetic and color-transition interactions inspired by Thirtysixstudios.

🌟 Features
🎥 1. Canvas-based Frame Animation

Each floating element is rendered using an HTML <canvas> that loops through 150 sequential image frames, creating smooth motion sequences.
Images are defined in canvasimages.js. 

canvasimages

Canvas elements animate using GSAP and scale according to DPI for crisp rendering. 

Canvas

🎨 2. Click-Triggered Color Transition + Page Reveal

Clicking the large heading triggers:

A red expanding circle animation (growing span)

Body background + text color transitions

Reveal/hide of the canvas animation layers

All powered by GSAP transitions.


App

🌀 3. Smooth Scrolling with Locomotive Scroll

The site initializes a Locomotive Scroll instance for buttery scrolling.


App

📦 4. Structured Canvas Layouts from Data

Each page section maps through data.js, which defines multiple canvas configurations:

Position

Size

Z-index

Number of frames

Scroll speed

data

This makes the system extendable and easy to customize.

🧭 5. Clean & Modern UI

Includes:

A minimalist navbar

Hero section with headline + paragraph

Scroll indicator

About section with large typography and an embedded image

Styled completely with Tailwind CSS.

🛠️ Tech Stack
Technology	Purpose
React	Component structure & UI
GSAP	Animations, canvas sequencing, transitions
Locomotive Scroll	Smooth scrolling
HTML Canvas	Rendering animated frames
Tailwind CSS	Styling
Vite	Build tool & dev environment
📁 Project Structure
src/
│ App.jsx              # Main UI + color transition logic
│ Canvas.jsx           # Canvas animation renderer
│ canvasimages.js      # 1000+ image URLs used for animation
│ data.js              # Canvas layout configuration
│ index.css            # Tailwind + custom styling
│ main.jsx             # React entry point

▶️ Running the Project
1. Install dependencies
npm install

2. Start the development server
npm run dev

3. Open in browser
http://localhost:5173

🧩 How the Animation Works (High-Level)
Canvas Rendering Loop

Each <Canvas /> component:

Tracks the current frame using GSAP’s tween system

Loads high-resolution images from canvasimages.js

Draws them onto HTML Canvas using DPI-scaled rendering

Repeats forever with a linear easing animation

Canvas

Page Reveal Mechanism

Clicking the huge “Thirtysixstudios” text:

Sets the click location as origin for the expanding circle

Animates body colors (black ↔ red)

Toggles visibility of the canvas layers