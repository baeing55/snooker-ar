# Snooker AR

A first WebXR prototype that places a 3D snooker table on a real horizontal surface using the phone camera.

## Run on Android

1. Publish this repository with GitHub Pages (Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save).
2. Open the published HTTPS URL in Google Chrome on an ARCore-supported Android phone.
3. Allow camera access, tap **เปิดกล้อง AR**, slowly scan a horizontal surface, then tap when the green reticle appears.
4. Use **วางโต๊ะใหม่** to move the table. Switch between compact and full-size dimensions before placing it.

## Requirements and limitations

- WebXR immersive AR and hit-test support are required.
- The page must be served over HTTPS.
- Android device and Google Play Services for AR (ARCore) support are required.
- This is the first placement prototype: balls and table are 3D objects, but cue aiming, ball movement, collision physics, and scoring are not implemented yet.
- Three.js is loaded from jsDelivr, so the first version needs an internet connection.

## Next milestones

1. Add touch-to-aim and cue animation.
2. Add ball collision and cushion physics.
3. Add snooker rules, turn tracking, and score display.
