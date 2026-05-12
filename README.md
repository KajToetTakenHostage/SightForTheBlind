# SightForTheBlind
Sight for the blind using a camera and Dual Tones

# BOM
- endoscope camera
- laptop

# Working
The endoscope camera, attached to a pair of glasses, streams the video to the laptop.
The laptop runs a Sobel Edge algorithm on the images, creating outlines. Next blob detection can do
an extra filter for unwanted objects (spickels). 
After that, each blob runs Dual Tone (DTMF) sound while the pixels are walked through with 
a floodfill algorithm. The Dual Tone sound resembles X and Y coordinates of each pixel.
Think of it as a sort of Laser Scanning Projector, but otherwise applied.
The blind individual goes through a learning traject where the person could for example
use a drawing application on a touchpanel that feeds the audio to the user.
This technique might work best with earplugs inserted with added use of a bone conduction
headphones, to filter out environmental sound. This could potentially be done with just one ear,
leaving the other for natural audio.
Additionally, this setup can be used for remote assistance. Also, the laptop can run AI models.
