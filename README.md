# MAZ Monitor (companion app)

Small floating FPS + temperature badge for the MAZ module.

## Build the APK
**On a phone (no PC):** create a GitHub repo, upload this folder, open the
*Actions* tab -> "Build MAZ Monitor APK" -> Run workflow. Download `app-debug.apk`
from the run's artifacts and install it.
**On a PC:** open this folder in Android Studio and run *Build > Build APK(s)*
(or `gradle assembleDebug`).

## Use
1. Install the APK (package `com.maz.hud`). Grant root to it when asked.
2. In MAZ, edit a game and turn **Floating monitor** on.
3. Open the game: the badge slides in, then rests half-hidden at the screen edge.
   Touch it to pop it out; drag it to either side; after 3 s it dims and hides again.

FPS needs root (SurfaceFlinger frame timestamps). Temperature is the battery
temperature (no root needed). The overlay permission is granted by MAZ automatically.
