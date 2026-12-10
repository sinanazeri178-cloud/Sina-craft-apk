# SINA CRAFT — Android APK

## Included gameplay
- Survival health and hunger meters, food collection and eating.
- Hostile zombie-like mobs that follow the player and cause non-graphic damage.
- Pickaxe / sword switching (Q on keyboard, TOOL on mobile) and melee combat (F / ATTACK).
- Rain, snow and clear weather cycle (R on keyboard; CHANGE WEATHER in pause menu).
- Existing world generation, biomes, animals, villagers, building, mining, save/load, and mobile touch controls.

## Build the APK
1. Extract this ZIP.
2. Upload **all files and folders inside the extracted ZIP** directly to the root of a new GitHub repository. Keep the hidden `.github` folder.
3. Open the repository's **Actions** tab.
4. Select **Build SINA CRAFT APK** and run the workflow, or push to `main` / `master`.
5. When the workflow finishes, open its run and download the **SINA-CRAFT-APK** artifact.

The GitHub workflow installs the required packages, creates the Android project, applies the launcher icons, syncs the game files, and builds `app-debug.apk`.

**Note:** Three.js is loaded from jsDelivr when the game runs, so the first launch needs an internet connection.
