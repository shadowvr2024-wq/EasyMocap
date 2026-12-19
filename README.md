# EasyMocap

A simple VR motion capture tool that runs in your headset's browser. Record your head and hand movements, then import them into Blender.

**Try it:** https://shadowvr2024-wq.github.io/EasyMocap/

## What it records

- Headset (head position and rotation)
- Left and right controllers
- Finger joints, if you're using hand tracking

## How to use

1. Open the link in your Quest browser (or PC Chrome/Edge with Quest Link).
2. Hit **Enter VR**.
3. Record:
   - **A / X**: start or stop recording (3-second countdown by default)
   - **B / Y**: replay your last take as a ghost in front of you
   - **Left-hand pinch**: start or stop when using hand tracking
4. Exit VR. Your takes show up in the list.
5. Download a take as **.glb** for Blender, or **.json** for the raw data.

Takes are saved in your browser, so they survive a refresh. Nothing gets uploaded anywhere.

## Importing into Blender

1. **File → Import → glTF 2.0** and pick the .glb.
2. You'll get animated empties: `Head`, `Hand_L`, `Hand_R` (plus finger joints if you used hand tracking).
3. To attach a model: select the model, Shift+click the empty, then press **Ctrl+P → Object**.
4. Set your scene FPS to match the FPS you exported at.

To export the animation elsewhere later, select your models and use **Object → Animation → Bake Action** with "Visual Keying" checked.

## Notes

- VR in a browser needs an **https** link, so opening the file straight from storage on a Quest won't work. Use the link above, or run it on PC through Quest Link.
- Click **Make demo take** to test the Blender import without a headset.
- Built with [three.js](https://threejs.org/).
- This tool IS made with Claude.
  
UPDATES
-12/18/2026 Mic support added, mp3 export
