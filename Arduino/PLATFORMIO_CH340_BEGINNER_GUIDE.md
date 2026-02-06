# Using PlatformIO with Your Arduino (CH340) — Beginner Guide

This guide walks you through **Option 2**: writing and uploading Arduino code using **VS Code** and **PlatformIO**, and making sure your board (which uses a **CH340** USB chip) is detected. Every step is explained as if you’ve never done this before.

**This guide supports both Windows and Linux (Debian).** Where a step differs by OS, you’ll see clear **Windows** and **Linux (Debian)** sections. Follow the one that matches your machine.

---

## Assumptions

| | Windows | Linux (Debian) |
|---|--------|-----------------|
| **You have** | A PC running Windows 10/11, with admin rights to install software and drivers. | A Debian-based system (e.g. Debian VM), with `sudo` and a normal user (not only root). |
| **CH340 “driver”** | You must install a separate USB serial driver (e.g. CH341/CH340 installer). The board will show up as a **COM port** (e.g. COM3). | No installer. The kernel already has the driver. You only add your user to the **`dialout`** group so you can use `/dev/ttyUSB0`. |
| **Port name** | `COM3`, `COM4`, etc. (check in Device Manager). | `/dev/ttyUSB0`, `/dev/ttyUSB1`, etc. (check with `ls /dev/ttyUSB*`). |
| **VS Code** | Install from [code.visualstudio.com](https://code.visualstudio.com/) (download the Windows installer). | Install via `apt` (see Step 1). |

---

## What You’re Going to Do

1. Install **VS Code** (Windows: download installer; Linux: apt / Microsoft repo).
2. Install the **PlatformIO** extension inside VS Code (same on both).
3. **CH340 setup**: **Windows** — install the CH340/CH341 driver; **Linux** — kernel + `dialout` group (no installer).
4. Create a **PlatformIO project** for Arduino Uno (same on both).
5. Write a simple **Blink** program and **upload** it to the board (same on both).

At the end you’ll have a workflow: edit code in VS Code, click Upload, and see the Arduino’s LED blink.

---

## Step 1: Install VS Code

VS Code is a free code editor. Install it for your OS:

### Windows

1. Go to [https://code.visualstudio.com/](https://code.visualstudio.com/).
2. Click **Download for Windows** (64-bit or ARM as appropriate).
3. Run the downloaded `.exe` installer.
4. Accept the defaults (e.g. “Add to PATH”) and finish. Open **VS Code** from the Start menu when done.

### Linux (Debian)

**Option A — From Microsoft’s repo (recommended):**

```bash
# Install dependencies and add Microsoft’s GPG key and repo
sudo apt update
sudo apt install -y curl gpg
curl -sSL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | sudo tee /usr/share/keyrings/packages.microsoft.gpg > /dev/null
echo "deb [arch=amd64,arm64 signed-by=/usr/share/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" | sudo tee /etc/apt/sources.list.d/vscode.list

# Install VS Code
sudo apt update
sudo apt install -y code
```

Then start VS Code from the menu or run `code` in a terminal.

**Option B — From Debian (if available):**

```bash
sudo apt update
sudo apt install -y code
```

If `code` isn’t in your Debian repos, use Option A.

You don’t need to configure anything else in VS Code for now.

---

## Step 2: Install the PlatformIO Extension

PlatformIO is an extension that runs inside VS Code. It knows how to build and upload code for the Arduino (and many other boards).

1. In VS Code, click the **Extensions** icon in the left sidebar (four squares, or **View → Extensions**).
2. In the search box, type: **PlatformIO IDE**.
3. Find **“PlatformIO IDE”** by PlatformIO (official one).
4. Click **Install** and wait until it finishes. It may take a minute and might ask to reload VS Code — click **Reload** if so.

When it’s done, you may see a new icon in the left sidebar (alien/ant head) and a “PlatformIO” item in the bottom status bar. That’s normal.

---

## Step 3: CH340 — Get the Board Detected

Your Arduino Uno R3 clone uses a **CH340** (or CH341) chip for USB. What you do next depends on your OS.

---

### Windows: Install the CH340/CH341 driver

Windows does **not** include a driver for CH340. You must install it once.

1. **Download the driver**  
   - Go to [WCH CH341 driver page](https://www.wch.cn/downloads/CH341SER_EXE.html) (or search **“CH340 driver Windows”** and use a trusted source).  
   - Download the **CH340/CH341 USB serial driver** (e.g. `CH341SER.EXE` or an installer zip).

2. **Plug in the Arduino** with the USB cable so Windows can see the device.

3. **Run the installer**  
   - Run the downloaded file (e.g. `CH341SER.EXE`).  
   - If Windows asks for administrator rights, allow it.  
   - Click **Install** (or “Install” then “Done”).  
   - If you see “Pre-installation successful” or “Driver installed”, you’re good.

4. **Unplug the Arduino**, wait a few seconds, then **plug it back in**.

5. **Check the port**  
   - Press **Win + X** → **Device Manager** (or search “Device Manager” in Start).  
   - Expand **Ports (COM & LPT)**.  
   - You should see something like **“USB-SERIAL CH340 (COM3)”** — note the **COM number** (e.g. COM3, COM4). You’ll use this in Step 5.  
   - If you see a yellow warning on the device, the driver didn’t install correctly; try running the installer again or try another CH340 driver package.

---

### Linux (Debian): No installer — kernel + `dialout` group

On Linux there is **no separate CH340 installer**. The driver is in the kernel. You only need to ensure the device appears and that your user can access it.

**3.1 — Plug in the Arduino and check that the kernel sees it**

Plug in the board, then in a terminal run:

```bash
lsusb
```

Look for a line with **CH340**, **CH341**, or **1a86** (WCH’s vendor ID), e.g.:

```text
Bus 001 Device 005: ID 1a86:7523 QinHeng Electronics CH340 serial adapter
```

Then check that the serial device exists:

```bash
ls -l /dev/ttyUSB*
```

You should see something like **`/dev/ttyUSB0`**. That path is what PlatformIO will use as the port. (Optional: run `dmesg | tail -20` after plugging in to see kernel messages like `ch341 ... ttyUSB0`.)

**3.2 — Load the kernel module if the device doesn’t appear (rare)**

If `/dev/ttyUSB0` doesn’t appear after plugging in:

```bash
sudo modprobe ch341
```

Unplug and replug the Arduino, then run `ls /dev/ttyUSB*` again. For some clones, try `sudo modprobe cp210x` instead.

**3.3 — Add your user to the `dialout` group (required)**

Your user must be in the **`dialout`** group to use the serial port without root:

```bash
sudo usermod -a -G dialout $USER
```

Then **log out and log back in** (or reboot) so the new group is applied. Verify with:

```bash
groups
```

You should see **dialout** in the list. Unplug and replug the Arduino once more. You’re done on the “driver” side.

---

## Step 4: Create a New PlatformIO Project for Arduino Uno

You’ll create a **project** — a folder with your code and PlatformIO’s config. PlatformIO will set it up for the Arduino Uno.

1. In VS Code, open the **PlatformIO icon** in the left sidebar (home icon, or **View → Explorer** and then the PlatformIO “home” at the bottom of the sidebar).
2. Click **“Open”** → **“PIO Home”** if you’re not already there, then click **“New Project”** (or **Create New Project**).
3. Fill in:
   - **Name**: e.g. `arduino-blink` (no spaces).
   - **Board**: type **“Arduino Uno”** and select **“Arduino Uno”** (not Mega or Nano).
   - **Framework**: leave **“Arduino”**.
   - **Location**: choose a folder (e.g. your MyAcademy folder or Desktop).
4. Click **Finish**.  
   PlatformIO will create the project and open it. It may take a moment the first time (downloading toolchain).

You’ll see a project layout similar to:

- `src/` — your code goes here  
- `platformio.ini` — board and settings  
- `lib/` — for libraries later  

That’s your project.

---

## Step 5: Check the Board and Port

Before uploading, we make sure PlatformIO is set for **Arduino Uno** and that it sees your **port** (the CH340).

1. **Board**:  
   - Open **`platformio.ini`** in the project (root of the project).  
   - You should see something like:
     ```ini
     [env:uno]
     platform = atmelavr
     board = uno
     framework = arduino
     ```
   - If you see `board = uno`, you’re set. If not, change it to `board = uno` under `[env:uno]`.

2. **Port**:  
   - **Plug in the Arduino** with the USB cable.  
   - In the bottom **blue status bar** of VS Code, look for **“uno”** (or “Arduino Uno”) and a **port**.  
   - If a port appears, you can use it as-is. If not, set it by hand in **platformio.ini** as below.

   **Windows** — Port is a **COM port** (e.g. COM3, COM4). You found it in Step 3 (Device Manager → Ports). Add to **platformio.ini** (use your actual COM number):

   ```ini
   [env:uno]
   platform = atmelavr
   board = uno
   framework = arduino
   upload_port = COM3
   monitor_port = COM3
   ```

   **Linux (Debian)** — Port is **`/dev/ttyUSB0`** (or ttyUSB1, etc.). Check with `ls /dev/ttyUSB*` (Step 3). Add to **platformio.ini** (use the device you see):

   ```ini
   [env:uno]
   platform = atmelavr
   board = uno
   framework = arduino
   upload_port = /dev/ttyUSB0
   monitor_port = /dev/ttyUSB0
   ```

   If you still don’t see a port: unplug/replug the cable; on Windows re-check Device Manager and the CH340 driver; on Linux ensure you’re in the `dialout` group and have logged out and back in.

Save **platformio.ini** after any change.

---

## Step 6: Write the Blink Code

You’ll replace the default code with a simple “blink” so we know the board is running our program.

1. In the project, open **`src/main.cpp`**.
2. **Delete everything** in that file.
3. **Paste** this exactly:

```cpp
#include <Arduino.h>

#define LED_BUILTIN 13

void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(500);
  digitalWrite(LED_BUILTIN, LOW);
  delay(500);
}
```

4. **Save** the file (**Ctrl+S** or **Cmd+S**).

This uses the small LED that’s already on the Arduino (pin 13). No wiring needed.

---

## Step 7: Upload to the Board

“Upload” means: compile the code and send it to the Arduino so it runs there.

1. Make sure the **Arduino is plugged in** and the **port** appears in the status bar (Step 5).
2. In the **bottom blue status bar**, click the **→ Upload** button (right-pointing arrow),  
   **or** click the **check mark (✓)** first to **Build**, then click **→ Upload** after it succeeds.
3. Wait. The first upload can take 10–30 seconds. You’ll see output in the terminal at the bottom (e.g. “Compiling…”, “Uploading…”, “Success”).
4. When it says **“SUCCESS”** (or similar), the program is running on the board.

Look at the Arduino: the **small LED next to pin 13** should be **blinking** about once per second (half second on, half second off). If it does, **Option 2 is working**: you’re using PlatformIO and your CH340 board.

---

## If Upload Fails

- **“Port not found” / “Could not open port” / “Permission denied”**  
  - **Windows**: Install (or reinstall) the CH340/CH341 driver (Step 3). In Device Manager → Ports (COM & LPT), confirm the board appears (e.g. “USB-SERIAL CH340 (COM3)”). In **platformio.ini** set `upload_port = COM3` (or your actual COM number). Try another USB port or cable.  
  - **Linux (Debian)**: Run `ls /dev/ttyUSB*` with the Arduino plugged in — the port must exist. Add yourself to `dialout`: `sudo usermod -a -G dialout $USER`, then **log out and log back in** (or reboot). In **platformio.ini** set `upload_port = /dev/ttyUSB0` (or what `ls /dev/ttyUSB*` shows). If the device doesn’t appear, run `sudo modprobe ch341` and unplug/replug the board.

- **“Board not found” / wrong board**  
  - In **platformio.ini** set `board = uno` and `platform = atmelavr` under `[env:uno]`.

- **Upload starts but then error**  
  - Right when it says “Uploading…”, **press the small reset button** on the Arduino once. Some CH340 boards need this timing.  
  - Close any other program that might be using the port (e.g. Arduino IDE Serial Monitor, another terminal).

- **LED doesn’t blink after “SUCCESS”**  
  - Press the **reset** button on the board once; the sketch runs again from the start.  
  - Confirm **`src/main.cpp`** has the blink code and you saved the file before uploading.

---

## Next Steps

- **Serial Monitor**: To print messages from the Arduino, add `Serial.begin(9600);` in `setup()` and `Serial.println("Hello");` in `loop()`, then click **Plug** icon in the status bar (Serial Monitor) and set baud rate to **9600**.
- **Your kit**: Use the same project (or duplicate it) and add code for LEDs, buttons, DHT11, etc. from [ARDUINO_R3_LEARNING_PATH.md](ARDUINO_R3_LEARNING_PATH.md) and the [projects](projects/) folder.
- **Libraries**: In PlatformIO you add libraries via **PlatformIO: Libraries** or by editing **platformio.ini** (e.g. `lib_deps = ...`). For DHT11 you’d add the DHT library there.

You’re set up: **Option 2 = VS Code + PlatformIO + CH340**. The same workflow (edit → Build → Upload) works on both **Windows** and **Linux (Debian)**; only the way you install VS Code and set up the CH340 port (COM vs `/dev/ttyUSB0`) differs. Use this doc as the “how do I do Option 2” reference whenever you need it.
