THE WELLBORE FLUID RACE
Oil, gas and pressure inside production tubing

OPEN IN GODOT

1. Extract the complete ZIP to a folder.
2. In Godot 4.7, choose Import in the Project Manager and select project.godot.
3. Open the project and press F5. Godot imports the assets on first open.
4. Choose Manual race to operate the well, or Guided race to watch the
   approximately 100-second exhibition demonstration.

تشغيل اللعبة

١. فك ضغط ملف ZIP بالكامل.
٢. افتح Godot 4.7 واضغط Import واختر ملف project.godot.
٣. اضغط F5 للتشغيل.
٤. اختَر «العربية» من أسفل اللعبة لتبديل الواجهة والترجمة.

CONTROLS

Before starting, choose an initial fluid state: Undersaturated, At bubble point,
or Below bubble point, then set the illustrative bubble-point pressure (Pb).
Undersaturated starts above Pb with no free gas; At bubble point shows the
onset after pressure falls; Below bubble point begins with free gas. In Manual
race, use Drop pressure to lower pressure in steps and watch the gas bubbles
grow gradually. Drop pressure again at the default choke opening to show the
illustrative slug-flow regime. Adjust the choke opening to explore the model's
flow response. Restore pressure to return to the selected initial state. The
HUD and subtitles switch between English and Arabic.

Space     Start a manual race from idle
D         Drop pressure during a manual race
P         Pause or resume
R         Reset the race
Left/Right or right-drag    Turn the camera
C         Reset the camera view
F11       Toggle fullscreen

SCIENCE AND AUDIO

The simulation is a qualitative teaching example. Its pressure and
superficial velocity readings use illustrative values. Free-gas volume is
estimated using an idealized inverse-pressure relationship. Choke response
and flow-regime thresholds are specific to this example. The characters'
race illustrates gas and liquid motion. Their speeds are stylized.

The project includes English character recordings and narration, Arabic and
English subtitles, original procedural sound effects, and an original music
loop. The on-screen names are Oily and Gazo. Existing recordings still say
the previous names, Olly and Gizmo, where spoken. It runs
offline once downloaded. The Python scripts
under tools/ regenerate audio assets. Voice regeneration needs edge-tts
and FFmpeg. Music regeneration needs FFmpeg. Running the game needs Godot.
Font notices are in assets/fonts/NOTICE.txt.
