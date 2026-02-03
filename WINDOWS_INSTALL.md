# Windows 11 Installation and Usage Guide for QCSuper

This guide provides step-by-step instructions for installing and using QCSuper on Windows 11. It covers prerequisites, installation, phone preparation, and basic usage.

## 1. Prerequisites

Before installing QCSuper, ensure you have the following software installed on your Windows 11 machine.

### 1.1 Python 3.12+
QCSuper requires Python.
1. Download the latest Python 3 installer from [python.org](https://www.python.org/downloads/windows/).
2. Run the installer.
3. **Important:** Check the box **"Add Python to PATH"** before clicking "Install Now". This is crucial for running Python from the command line.

### 1.2 Git for Windows
You need Git to download the QCSuper source code.
1. Download Git from [git-scm.com](https://git-scm.com/download/win).
2. Run the installer and follow the prompts (default settings are usually fine).

### 1.3 Wireshark
QCSuper uses Wireshark to analyze captured packets.
1. Download Wireshark from [wireshark.org](https://www.wireshark.org/download.html).
2. Run the installer.
3. During installation, ensure **USBPcap** is selected if prompted (though QCSuper mainly uses ADB/Diag, USBPcap is useful for USB troubleshooting).

### 1.4 Drivers (Crucial Step)
You need two types of drivers:

**A. ADB Drivers:**
1. Allows your PC to communicate with your Android phone.
2. If you have a specific phone brand (Samsung, Xiaomi, etc.), download their specific USB drivers.
3. Alternatively, use the [Universal ADB Driver](https://adb.clockworkmod.com/).

**B. Qualcomm Diag Drivers:**
1. Required if you are connecting via USB Diag mode directly (not just ADB).
2. Search for "Qualcomm USB Driver" or "Qualcomm HS-USB QDLoader 9008 Driver" specific to your phone model on XDA Developers forums.

**C. libusb-win32 (Filter Driver):**
1. Required for QCSuper to access the USB device directly.
2. Download `libusb-win32-devel-filter-1.2.6.0.exe` (or latest) from [SourceForge](https://sourceforge.net/projects/libusb-win32/files/libusb-win32-releases/).
3. Run the "Filter Wizard" (install-filter-win.exe).
4. Select "Install a device filter".
5. Locate your phone in the list (it might appear as "Samsung Android", "Xiaomi", or a Qualcomm device).
6. Click "Install".
   *Note: You might need to do this *after* putting your phone in Diag mode.*

## 2. Phone Preparation

### 2.1 Enable Developer Options & USB Debugging
1. Go to **Settings > About Phone**.
2. Tap **Build Number** 7 times until it says "You are now a developer".
3. Go back to **Settings > System > Developer Options**.
4. Enable **USB Debugging**.

### 2.2 Root Access (Recommended)
QCSuper works best with a rooted device to automatically switch modes.
- If your phone is not rooted, you will need to manually enable Diag mode (see below).
- Rooting instructions are specific to your phone model; check [XDA Developers](https://forum.xda-developers.com/).

### 2.3 Diag Mode (Diagnostic Mode)
If not rooted, or if automatic switching fails, you must manually enable Diag mode.
- Dial `*#*#717717#*#*` (Xiaomi) or `*#0808#` (Samsung) or similar codes.
- Select "RNDIS + DM + Modem" or "DM + Modem + ADB".
- Connect to PC.
- Open **Device Manager** (Win+X > Device Manager).
- Look for a device under "Ports (COM & LPT)" or "Other Devices" typically named "Qualcomm HS-USB Diagnostics 90xx".
- If it has a yellow triangle, you need to install the Qualcomm drivers mentioned in step 1.4.B.

## 3. Installation

1. Open **PowerShell** or **Command Prompt** (Terminal).
2. Navigate to where you want to install QCSuper (e.g., `cd Documents`).
3. Clone the repository:
   ```powershell
   git clone https://github.com/P1sec/QCSuper.git
   cd QCSuper
   ```
4. Install Python dependencies:
   ```powershell
   pip install --upgrade pyserial pyusb crcmod https://github.com/P1sec/pycrate/archive/master.zip https://github.com/pyocd/libusb-package/archive/master.zip
   ```
   *Note: If `pip` is not recognized, ensure you added Python to PATH in Step 1.1 or use `py -m pip install ...`.*

## 4. Usage

### 4.1 Verify ADB Connection
1. Connect your phone via USB.
2. In the QCSuper folder, verify ADB sees your device:
   ```powershell
   # Use the bundled adb if you don't have it installed globally
   .\src\inputs\external\adb\adb_windows.exe devices
   ```
3. Look for your device ID and "device". If it says "unauthorized", check your phone screen and allow debugging.

### 4.2 Run QCSuper
There are two main ways to run it:

**Method A: ADB Mode (Rooted Phones)**
This is the easiest method. QCSuper will try to switch your phone to Diag mode automatically.
```powershell
python qcsuper.py --adb --wireshark-live
```

**Method B: USB Modem Mode (Manual Diag Mode)**
If you manually enabled Diag mode and have the drivers installed (and libusb filter applied):
1. Find your device's COM port or USB ID.
2. Run:
   ```powershell
   python qcsuper.py --usb-modem auto --wireshark-live
   ```
   *Or specify the COM port if known:*
   ```powershell
   python qcsuper.py --usb-modem COM3 --wireshark-live
   ```

## 5. Troubleshooting

- **"Module not found" error:**
  Ensure you ran the `pip install` command successfully. Check for any red error messages during installation.

- **"Device not found" (ADB):**
  Check your USB cable, try a different port, and ensure USB Debugging is on. Install Universal ADB Drivers.

- **"Access Denied" (USB):**
  This usually means the `libusb-win32` filter is not correctly installed for your device. Re-run the filter wizard and ensure you select the correct device (the Diag interface).

- **Wireshark not opening:**
  Ensure Wireshark is installed and in your PATH, or manually open the generated `.pcap` file located in the QCSuper directory.

- **"Input/Output Error":**
  Try reconnecting the device. Some phones are finicky about USB 3.0 ports; try a USB 2.0 port or a hub.
