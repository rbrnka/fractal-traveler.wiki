### v1.9
Coming

### v1.8
- Fully asynchronous animations
- Improved controls (new hotkeys)
- Allows switching between Mandelbrot and Julia sets, matching each other (Y)
- Dev: Added full documentation
- Dev: Improved logging
- Bugs fixed:
  - URL presets with zero value params now work properly
  - Animation collisions are no longer happening
  - Normalized rotation
  - Keyboard controls now consider zoom depth and affect the properties proportionally

### v1.7
- Julia dives added (super smooth, detailed animated c-transitions)
- Num hotkeys support for presets and dives
- Arrow hotkeys pan in Mandelbrot mode
- Bugs fixed:
  - Centering after resize

### v1.6
- Improved Julia coloring
- Improved Julia demo
- Proper defaulting of pan and centering on init
- Preparation for improved Julia color randomization
- Hotkeys Q-T to rotate, reset, and randomize colors
- Arrow hotkeys to smoothly animate the Julia set
- Default Julia state changed to more appealing and less detailed in the mobile version
- Disabled graphics of sliders during Julia demo
- Demo active color to make it more visible
- GL performance optimizations
- Dev: FTP upload in prod deploy using .env
- Bugs fixed: 
  - Off-center after screen resize
  - Aspect ratio on high DPR devices

### v1.5
- Julia set support
- Presets with transitions
- Sliders to control the Julia fractal were added and updated to change the set
- Screenshot adds fractal coords and settings into watermark
- Responsive header height

### v1.4
- Screenshot button added
- Touch device optimizations for simultaneous pan, zoom, and rotate
- Added demo mode that takes you through all the Mandelbrot presets in a loop
- Added support for rotating the fractal
- Stops current animation when a new one is invoked
- CSS minification on prod build
- Nicer buttons
- Bugs fixed:
  - Double initialization of event listeners
  - infoText not updating properly
  - Header closing on click

### v1.3
- This version contains the directory and build structure; previous versions were simple PoCs
