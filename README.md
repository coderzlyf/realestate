A. Project Overview

This project is a 360° virtual tour for real estate (interior and exterior).

It allows:

Smooth 360° rotation of exterior and interior images.

Day/Night toggle for exterior view.

Interactive markers inside rooms to navigate between rooms.

Minimap overlay showing camera position and rotating beam for orientation.

Grid overlay for the exterior to highlight apartments with info on hover.

Zoom in/out and left/right buttons for user control.

Tech stack: HTML, CSS, JS, Three.js (for 3D interiors), Canvas 2D (for exterior viewer).

B. Exterior Viewer

Canvas-based rendering for smooth performance.

Preloaded images for day and night modes (day/0.avif → day/119.avif).

Zooming & dragging: Users can zoom with mouse wheel or buttons, and drag to rotate.

Apartment grid overlay:

Each apartment has a floor and unit number.

Hovering highlights the apartment and shows a tooltip.

Clicking redirects to the interior view for that unit.

Data-driven approach: JSON file data.json defines apartments, floor, area, status, and target interior room.

C. Interior Viewer

Three.js panorama viewer: A sphere with interior image texture is rendered.

OrbitControls allow smooth rotation around the sphere.

3D markers inside panorama:

Each marker has an icon (walking-icon.png, tree-icon.png).

Clicking a marker loads another room.

Positions are mapped using THREE.Vector3.project(camera) for screen coordinates.

Minimap overlay:

Shows markers for all positions in the room.

Camera dot + rotating beam indicates current orientation and active marker.
