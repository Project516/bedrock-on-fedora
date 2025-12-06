# The "It Works" Guide: Minecraft Bedrock on Linux (Waydroid Method)

This method runs the Android version of Minecraft inside a container (Waydroid). It is compatible with Xbox Live and Realm servers.

### Prerequisites

  * **OS:** Linux (Fedora, Ubuntu, Arch, etc.)
  * **CPU:** Intel or AMD (x86\_64)
  * **RAM:** 8GB+ recommended
  * **GPU:** Waydroid requires a GPU (Intel/AMD/Nvidia) that supports OpenGL/Vulkan.

-----

### Phase 1: Install & Configure Waydroid

Waydroid is the engine that runs Android.

1.  **Install Waydroid:**
      * **Fedora:** `sudo dnf install waydroid`
      * **Ubuntu/Debian:** `sudo apt install waydroid`
2.  **Initialize Android (The GUI Method):**
      * Launch "Waydroid" from your app menu.
      * When asked for settings, input these **Base URLs** (do not paste full long links):
          * **System OTA:** `https://ota.waydro.id/system`
          * **Vendor OTA:** `https://ota.waydro.id/vendor`
      * **Android Type:** Select **GAPPS** (Required for Xbox Login).
      * Click **Download/Install**.
3.  **Start Waydroid:**
      * Once installed, run: `waydroid show-full-ui`

-----

### Phase 2: The "Intel Hack" (Libhoudini)

Your computer speaks "x86," but Minecraft speaks "ARM." You need a translator, or the app will crash immediately.

1.  **Install Script Dependencies:**
    Open your terminal and run:
    ```bash
    sudo dnf install git lzip python3-pip  # Use apt on Ubuntu
    ```
2.  **Download the CasualSnek Script:**
    ```bash
    cd ~
    git clone https://github.com/casualsnek/waydroid_script
    cd waydroid_script
    ```
3.  **Install Python Requirements:**
    ```bash
    sudo pip3 install -r requirements.txt --break-system-packages
    ```
4.  **Install the Translator:**
    ```bash
    sudo python3 main.py install libhoudini
    ```
    *(Select "Android 11" if asked. Wait for "Completed" message).*

-----

### Phase 3: The Right Game File (Critical\!)

Most Linux users fail here. You cannot use just any APK.

1.  **Do NOT Download:**
      * ❌ `x86_64` versions (often broken/missing libraries).
      * ❌ "Bundle" or "Split" APKs (hard to install).
2.  **DO Download:**
      * ✅ **Architecture:** `armeabi-v7a` (32-bit ARM).
      * ✅ **Version:** 1.21.x (or latest).
      * ✅ **Type:** Standard APK (usually \~200MB - 700MB).

-----

### Phase 4: Install and Play

1.  **Install the APK:**
    With Waydroid running, open your terminal:
    ```bash
    waydroid app install /path/to/your/download/minecraft.apk
    ```
2.  **Launch:**
    Open the Waydroid window. You will see Minecraft in the app drawer. Click it\!
3.  **Xbox Login:**
    Because you installed the **GAPPS** version of Waydroid, you can sign in to your Microsoft account and play on Realms/Servers.

-----

### Troubleshooting Common Issues

**1. Mouse looking around is weird?**
Waydroid acts like a tablet. To play Minecraft like a PC game (mouse lock), you might need a script like `waydroid-extras` to force landscape/mouse capture, or simply accept that touch controls are simulated.

  * *Note:* This is why many people prefer the **Native Launcher** (mcpelauncher), but Waydroid is often more stable to set up.

**2. "App not installed" error?**
You downloaded the 64-bit (arm64-v8a) APK. Go back and get the 32-bit (armeabi-v7a) version.

**3. "System OTA" Errors during setup?**
You likely pasted a specific JSON file link instead of the base URL. Only use `https://ota.waydro.id/system` and `https://ota.waydro.id/vendor`.

**Enjoy your blocks\!**
