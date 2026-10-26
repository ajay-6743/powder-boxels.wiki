# Architecture & Codebase

* 🛠️ Technical StackLanguage: Vanilla JavaScript (ES6+), HTML5, and CSS3.   
Rendering: HTML5 Canvas API with direct pixel manipulation (ImageData and 32-bit typed arrays for maximum performance).   
* Data Structures: Typed arrays (Uint16Array, Float32Array, Uint8Array) are used for memory efficiency and high-speed grid updates across thousands of pixels.   
* State Persistence: Utilizes browser localStorage combined with run-length encoding (RLE) compression to efficiently store and load custom sandbox saves.   
* ⚙️ Core LoopInput Handling: Pointer events track user brush strokes and stamping.   
Simulation Step (step): Iterates through the grid (alternating scan directions to prevent directional bias) to update movement, gravity, thermal diffusion, and reactions.  
* Explosion Queue (boom): Handles deferred explosive blast radiuses and environmental destruction.   
* Rendering (draw): Translates element IDs and temperatures into pixel colors with real-time thermal tinting before blitting to the canvas. 