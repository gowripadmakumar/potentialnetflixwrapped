# potentialnetflixwrapped
THE 2025 NETFLIX ARCHIVE
Internal Technical Overview This project is an immersive data visualization platform that transforms Netflix viewing history into a non-linear, spatial narrative. Unlike traditional vertical-scroll experiences, Redline utilizes a coordinate-based navigation system to simulate the "decryption" of a user's digital year.

TECHNICAL ARCHITECTURE
The core objective was to move away from standard UI patterns and explore 2D spatial navigation.

Engine: React 18 with TypeScript for strict type-safety across the data manifest.

Motion Design: Framer Motion was utilized to handle the scroll-jacking and horizontal translation. The "Film Strip" section is driven by a custom hook that maps vertical scroll velocity to X-axis displacement.

Visual Identity: A custom CSS-in-JS implementation handles the chromatic aberration and scanline filters. We implemented a global noise-grain overlay to break the digital perfection of the browser.

Logic: A centralized data-parsing utility takes raw JSON watch history and runs a "Personality Algorithm" to generate snarky, human-like roasts based on genre dominance.

LOCAL DEVELOPMENT DEPLOYMENT
Follow these steps to initialize the environment:

ENGINEERING CHALLENGES & SOLUTIONS
The Multidirectional Scroll Lock
One of the primary challenges was the transition between Scene 1 (Vertical) and Scene 2 (Horizontal). Implementing a smooth "lock-and-slide" required calculating the exact viewport height and using useTransform to hijack the scroll container without breaking the browser's native momentum.

The Decryption UI
To achieve the "hacker" aesthetic, We built a custom text-scrambler component. It uses a random character generator that iterates through ASCII symbols before settling on the actual data string. This ensures that every time a stat is revealed, it feels like a system bypass.

Aesthetic Choices
We intentionally avoided standard UI libraries for the primary data cards. Every card uses a 1px border with a high-contrast red glow and a background blur of 60px to maintain the "security monitor" grit while ensuring text remains legible over dynamic movie posters.

DEPLOYMENT STRATEGY
This project was iterated within the Lovable environment and deployed via a dedicated Vite pipeline. For optimal performance and visual fidelity, it is recommended to view the project in a Chromium-based browser with hardware acceleration enabled.

Project Leads: Gowri Padmakumar, Maanav K P

Documentation Version: 1.0.4

Status: Complete