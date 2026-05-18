# Metro Heartbeat
## Real-Time Visualization of Urban Movement

**Created by:** Tyson Cheung 
**Institution:** University of Maryland
**Semester:** Spring 2026
**Course:** Senior Capstone

---

## Project Description

Metro Heartbeat is a real-time data visualization installation that transforms the Washington Metro system into a living, breathing computational artwork. The project visualizes every active train moving through the DC Metro network, translating the movements of thousands of commuters into cascading patterns of GPU-simulated particles, light, and color.

The installation combines live API data from WMATA with particle physics simulation and 3D geographic rendering to reveal the invisible choreography of urban infrastructure.

---

## Quick Start

### Requirements
- **Software:** TouchDesigner 2023.11760 or newer
- **Hardware:** NVIDIA RTX 3070+ GPU, 16GB+ RAM
- **Network:** Active internet connection for WMATA API
- **Display:** HD projector or 4K monitor

### How to Run
1. Ensure internet connection is active
2. Open `mta_viz.toe` in TouchDesigner
3. Wait 30-60 seconds for project initialization
4. Press spacebar to start playback
5. Navigate to `/PROJ/MTA_VIZ/DISPLAY/final_output`
6. Right-click → View → Create Viewer to display output
7. Press F11 for fullscreen

---

## Project Structure

```
Metro_Heartbeat_Final/
├── 01_Project_Build/
│   └── Metro_Heartbeat.toe (main TouchDesigner project file)
├── 02_Source_Files/
│   ├── custom_shaders/ (GLSL shader code)
│   ├── python_extensions/ (API polling scripts)
│   └── assets/ (texture files, reference images)
├── 03_Documentation/
│   ├── photos/ (installation and detail shots)
│   ├── videos/ (screen recordings, walkthroughs)
│   └── diagrams/ (system architecture diagrams)
├── 04_Process/
│   ├── early_prototypes/
│   ├── user_testing_notes/
│   └── iteration_screenshots/
├── 05_Presentation_Materials/
│   ├── poster.pdf
│   ├── one_sheet.pdf
│   └── qr_code_documentation.png
├── 06_Setup_Instructions/
│   └── installation_guide.md
├── 07_Artist_Statement/
│   ├── artist_statement.md
│   ├── technical_description.md
│   └── reflection.md
└── README.md (this file)
```

---

## System Components

### WMATA Data Pipeline
- Polls WMATA API every 3-5 seconds
- Fetches live train positions, routes, and arrival predictions
- Stores data in synchronized DAT tables

### Particle Simulation Engine
- 2.1 million GPU-simulated particles
- GLSL feedback loops for position, velocity, density
- Real-time force calculations based on train positions
- Color-coded by Metro line (red, blue, orange, silver, green, yellow)

### 3D Station Renderer
- Geographic positioning of all Metro stations
- Active train visualization as glowing points
- Interactive camera navigation

---

## Known Issues

- **Performance:** System requires RTX 3070 or higher for stable 60fps
- **API Dependency:** Requires active internet; no offline mode available
- **Color Calibration:** May require adjustment for different projector models
- **3D Integration:** Station rendering and particle system are visually parallel rather than fully integrated

---

## External Links

- **WMATA API Documentation:** https://developer.wmata.com/

---

## Credits

**Primary Developer:** Tyson Cheung

**Software:**
- TouchDesigner by Derivative
- Python 3.9+

**Data Source:**
- Washington Metropolitan Area Transit Authority (WMATA) Open API

---

## License

This project is created for educational purposes as part of a senior capstone requirement.

---

**Last Updated:** May 2026