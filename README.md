# Odyssey Passthrough for Unity

See the real room, and use your bare hands, in a **Samsung Odyssey** (Windows Mixed Reality) headset inside Unity. It only uses the headset's two tracking cameras.

> A small side project, made for fun. It is an experiment, not a finished product.

![Headset view: the real desk seen through the cameras, with virtual objects and hand tracking on top](Media/headset-demo.gif)

[Full video, 20 seconds (MP4)](Media/headset-demo.mp4)

## What it does

- **Passthrough:** shows the headset's two black and white cameras in stereo, kept steady when the head moves.
- **Depth (experimental):** measures the distance of real surfaces from the two pictures, so real objects can hide virtual ones.
- **Hand tracking (experimental):** pinch to grab, or point with a ray, without controllers.
- **Settings panel in VR:** every option can be changed while wearing the headset.

## Requirements

- Windows PC and a Samsung Odyssey headset
- SteamVR with the Oasis driver, camera enabled in _SteamVR Settings > Camera_
- Unity 6000.3.24f1 (URP, OpenXR)

## Try it

1. Open the project in Unity, then open `Assets/Scenes/PassthroughScene.unity`.
2. Press Play.
3. **P** or a right thumbstick click turns the passthrough on and off.
4. **C** or a left thumbstick click opens the settings panel.

## Known limits

- The cameras run at 30 images per second, in black and white, with no depth sensor.
- Hands seen end-on are often missed, and hands are about 35 to 55 ms late.
- Tested on one headset only.

How it works, every setting and the measurements: [Assets/OdysseyPassthrough/README.md](Assets/OdysseyPassthrough/README.md).

---

Rémi Ansel · [remiansel.com](https://remiansel.com)
