# Spatial Duo

Spatial Duo is a small, single-file web app for playing two YouTube videos and mixing their sound in an interactive stereo space. Use headphones for the best experience.

## Getting started

1. Download `Spatial-Duo.html`.
2. Open a terminal in the folder containing the file.
3. Start a local web server using Python:

   ```bash
   python -m http.server 8080
   ```

4. Open [http://localhost:8080/Spatial-Duo.html](http://localhost:8080/Spatial-Duo.html) in desktop Chrome or Edge.

## Using stereo mode

1. Paste a YouTube link into either player.
2. Click **Stereo verbinden** (Connect stereo).
3. Return to the main tab and click **Tab-Ton freigeben** (Share tab audio).
4. Select the corresponding video source tab in the browser's sharing dialog and enable tab audio.
5. Repeat for the second player. Keep both source tabs open.

Drag the video windows around the listener to change their sound positions. Use the individual or shared playback controls to play, pause, stop, or skip 10 seconds.

- **Rotate:** Moves both videos around the listener.
- **Switch-Sides:** Moves the videos back and forth along a straight line.

Both animations have adjustable speeds.

## How it works

The app captures audio from two separate browser tabs, suppresses their original audio output, and mixes each signal independently using the Web Audio API. Direct YouTube embeds alone do not support stereo panning. Local audio and video files are also supported.

Stereo mode requires browser support for tab audio capture and local audio suppression. Some YouTube videos may not allow embedding.

All application code is contained in the HTML file. No additional dependencies or build step are required.
