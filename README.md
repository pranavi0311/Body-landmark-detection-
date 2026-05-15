# Body-landmark-detection

* improvements matter for body measurement + virtual try-on:*

1. *Landmark Smoothing*  
Raw MediaPipe points jump around frame to frame due to camera noise. The `LandmarkSmoother` averages last 5 frames, so shoulder/waist points don’t flicker. This makes pixel distance calculations stable – important when you convert pixels to cm for height/waist.

2. *Lighting Enhancement – CLAHE*  
If light is uneven, MediaPipe misses hips or ankles. CLAHE boosts contrast in dark areas without overexposing bright areas. Better lighting = better landmark detection in real rooms, not just studios.

3. *Higher Confidence + Model Complexity*  
`model_complexity=2` + `min_detection_confidence=0.7` tells MediaPipe to be picky. It won’t guess a landmark unless it’s sure. This avoids wrong measurements when part of the body is cut off.

4. *Full Body Check*  
For height/waist/shoulder width, you need all key points. The code flags missing nose, shoulders, hips, ankles. In virtual try-on, if ankles aren’t visible, the dress won’t align properly. So this check prevents bad output.

5. *Noise Reduction – Gaussian Blur*  
Background clutter can confuse the model. A slight blur removes texture noise while keeping body edges sharp. Helps MediaPipe focus on you, not the wall behind.

*Real use*: All these tricks are exactly what VITON, fashion apps use before they “warp” clothes onto body. Clean, stable landmarks = clothes fit correctly in AR.

<img width="2888" height="1812" alt="IMG_20260515_142553" src="https://github.com/user-attachments/assets/32f120e8-d3c4-4260-83f4-7a9b54b4ec98" />
<img width="2868" height="1516" alt="IMG_20260515_142620" src="https://github.com/user-attachments/assets/77d04033-06de-4a31-8420-e89c5b911971" />
