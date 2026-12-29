# LaserHarp — Virtual laser harp for the browser and VST3

Hold the mouse button and sweep across the laser beams, touch a string or play the keyboard row shown on screen. Change the scale and root to try a new voicing.

**[Play in your browser](https://bb82dabn.github.io/laserharp/)** · [Download VST3 for Windows or Linux](https://github.com/bb82dabn/laserharp/releases/latest) · [Build the plug-in](plugin/README.md)

[![Hold and sweep across the beams](docs/play-guide.svg)](https://bb82dabn.github.io/laserharp/)

Other instruments by Brian Bouchard · [Ricochet](https://github.com/bb82dabn/ricochet) · [Theremouse](https://github.com/bb82dabn/theremouse)

## Features  
- **Static file server** serving the laser harp web interface on port 4049  
- **Interactive UI** rendered in `public/index.html` with:  
  - Bottom neon HUD featuring:  
    - Waveform selector buttons  
    - Scale selector buttons  
    - Root key selector  
    - Reverb and delay mix sliders  
  - Canvas-based laser harp visualization and interaction  
  - Bottom key hints for user guidance  
- **Left-click or touch hold** for mouse/touch beam playing  
- **Keyboard beam input** with `a s d f g h j k l ; q w e r t`  
- **Right-click modulation** while holding left click for tremolo, detune, brighter filtering, and boosted ambience  
- **Settings persistence** for scale, key, waveform, reverb, and delay  
- **Custom fonts and styling** for a sleek dark-themed digital instrument look  
- **Audio playback support** for multiple audio formats (wav, mp3, ogg) as indicated by MIME types  
- **Dockerized deployment** for easy container-based hosting
- **Single HTTP server** implemented in `server.js` serving all static assets securely with directory traversal protection
- **VST3 plugin** in [`plugin/`](plugin/) built with JUCE + CMake for Windows and Linux

## VST3 Plugin

A native VST3 plugin source tree lives in [`plugin/`](plugin/) and is built with JUCE + CMake. See [`plugin/README.md`](plugin/README.md) for full build instructions. The plugin provides 13 string voices, mouse-beam and MIDI note triggering, root-key scale snapping, waveform selection, filter, reverb, delay, and right-click modulation.

## Tech Stack  

| Technology | Role                          |
|------------|-------------------------------|
| Node.js    | HTTP static file server        |
| JavaScript | Server-side scripting          |
| HTML5      | User interface markup          |
| CSS3       | UI styling and layout          |
| Docker     | Containerization and deployment|
| HTTP       | Protocol for serving assets    |

## Architecture  
The project consists of a single Node.js HTTP server (`server.js`) that serves static files from the `public/` directory. The client-side UI is a single-page application contained in `public/index.html` with embedded CSS styles. The server listens on port 4049 and handles requests by mapping URLs to files within the `public/` folder, enforcing security by preventing directory traversal. The Dockerfile builds a lightweight Node.js Alpine Linux container image, exposing port 4049, which is mapped to port 4051 on the host via `docker-compose.yml`.

## Prerequisites  
- Node.js 20.x (tested with Node 20-alpine base image)  
- Docker (for containerized deployment)  
- Docker Compose (for multi-service orchestration, though only one service here)  

## Installation & Setup  

1. Clone the repository:  
   ```bash
   git clone https://github.com/bb82dabn/laserharp.git
   cd laserharp
   ```

2. Install dependencies (none explicitly listed, so no `npm install` needed)  

3. To run locally without Docker, use the start script:  
   ```bash
   npm start
   ```

## Running  

### Development / Local  
Run the server directly with Node.js:  
```bash
npm start
```
This starts the HTTP server on `http://localhost:4049`. Hold left click or touch a beam to play with the pointer, or use the keyboard row shown at the bottom of the instrument.

### Production / Docker  
Build and run the Docker container:  
```bash
docker build -t laserharp .
docker run -p 4051:4049 --name laserharp --restart unless-stopped laserharp
```

Or use Docker Compose:  
```bash
docker-compose up -d
```
This runs the container named `laserharp` exposing port 4051 on the host mapped to 4049 in the container.

## Docker  
- Build image:  
  ```bash
  docker build -t laserharp .
  ```  
- Run container:  
  ```bash
  docker run -p 4051:4049 --name laserharp --restart unless-stopped laserharp
  ```  
- Using Docker Compose:  
  ```bash
  docker-compose up -d
  ```  
- Stop container:  
  ```bash
  docker-compose down
  ```

## API Overview  
This project does not expose a REST API or backend routes beyond static file serving. The HTTP server serves files from the `public/` directory:  
- `/` → serves `index.html`  
- `/[filename]` → serves static assets such as CSS, JS, images, audio files  

## Environment Variables  

| Variable | Description                    | Required |
|----------|-------------------------------|----------|
| (none)   | No environment variables used | No       |

---

**Note:** The server port is hardcoded to `4049` in `server.js`. To change it, modify the `PORT` constant in the source code.
