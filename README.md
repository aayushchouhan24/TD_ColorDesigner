<p align="center">
  <img src="docs/icon.png" width="128" alt="TD Color Designer icon">
</p>

<h1 align="center">TD Color Designer</h1>

<p align="center">
  Mix any colour with three RGB sliders and watch the whole screen turn into it.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/language-Java-ED8B00?logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/min%20SDK-23%20(Android%206.0)-blue" alt="Min SDK 23">
</p>

<p align="center">
  <img src="docs/demo.gif" width="300" alt="TD Color Designer in use: dragging the red, green and blue sliders changes the background colour live">
</p>

## What it does

TD Color Designer is a small colour mixer for Android. Drag the red, green and blue sliders and the
background becomes that colour as you move, so you see the real colour full screen instead of in a
tiny swatch.

- **Three vertical RGB sliders**, each 0 to 255, with the current value under each one
- **Full-screen live preview**: the whole background is the colour you are building
- **Hex code** of the colour at the bottom, ready to copy into a design or stylesheet
- **Preview mode**: tap the eye button to hide the sliders and see the colour alone

<p align="center">
  <img src="docs/screens.png" alt="Four screens: red, gold, blue and green colours with their slider positions and hex codes">
</p>

## Run it

Open the project in Android Studio and run it on a device or emulator (Android 6.0 or newer), or build
from the command line:

```bash
./gradlew assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`.

## How it works

Everything is in [`MainActivity.java`](app/src/main/java/com/techno/colordesigner/MainActivity.java).
Each `SeekBar` updates its channel and sets the background with `Color.argb(255, r, g, b)`. The sliders
are styled with the layer drawables in [`res/drawable`](app/src/main/res/drawable) (`red.xml`,
`green.xml`, `blue.xml`, `thumb.xml`).

## Project structure

```
app/src/main/
├── java/com/techno/colordesigner/MainActivity.java   slider logic and preview toggle
└── res/
    ├── layout/activity_main.xml                       screen layout
    ├── drawable/                                      slider tracks, thumb and icons
    └── font/                                          app font
```
