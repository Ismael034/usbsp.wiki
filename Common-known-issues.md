# Common Known Issues

  ## Index

  - [Unable To Claim The USB Interface](#unable-to-claim-the-usb-interface)
  - [Windows Shows Code 28 Or No Compatible Driver](#windows-shows-code-28-or-no-compatible-driver)
  - [Device Does Not Appear In Chrome](#device-does-not-appear-in-chrome)
  - [WebUSB Is Not Supported](#webusb-is-not-supported)
  - [Linux Permission Denied](#linux-permission-denied)

  ## Unable To Claim The USB Interface

  This issue usually appears as:

  ```text
  Unable to claim the USB interface
  ```

  Chrome has found USBsp , but it could not take control of the WebUSB interface.

  Start with the simple checks:

  1. Close any other Chrome tab that may be using USBsp .
  2. Close other tools that may have opened the device.
  3. Unplug USBsp and plug it back in.
  4. Try connecting again.

  If this only happens on Windows, check whether the WebUSB interface is using the WinUSB driver.

  ## Windows Shows Code 28 Or No Compatible Driver

  In Device Manager, Windows may show an error like:

  - No drivers are installed for this device. Code 28
  - No compatible drivers are available for this device

  This means Windows detected the USBsp interface, but did not associate it with WinUSB.

  Check it in Device Manager:

  1. Open Device Manager.
  2. Find USBsp .
  3. Open the WebUSB/vendor-specific interface.
  4. Go to the Driver tab.
  5. Check whether the driver is WinUSB.

  If it is not using WinUSB, use Zadig:

  1. Open Zadig.
  2. Enable Options > List All Devices.
  3. Select the USBsp WebUSB/vendor-specific interface.
  4. Select WinUSB.
  5. Click Install Driver or Replace Driver.
  6. Unplug and reconnect USBsp .
  7. Try connecting from Chrome again.

  Do not replace the CDC/log interfaces. The WebUSB interface is MI_02.

  ## Device Does Not Appear In Chrome

  When opening the browser device picker, Chrome may show no matching devices or the selection may be cancelled.

  This usually means Chrome did not find a matching USBsp device.

  Check:

  1. USBsp is connected.
  2. You are using a compatible Chromium based browser.
  3. The site is opened over HTTPS or localhost.

  ## WebUSB Is Not Supported

  Some browsers or environments do not expose the WebUSB API. In that case the website may show an error similar to:

  WebUSB is not supported by this browser
  Cannot read properties of undefined (reading 'requestDevice')

  Use a browser/environment that supports WebUSB:

  - A Chromium-based desktop browser.
  - HTTPS or localhost.

  Firefox and Safari do not support WebUSB.

  ## Linux Permission Denied

  On Linux, permission problems usually appear as browser or USB access errors such as:

  Access denied
  Permission denied
  Failed to open USB device

  This normally means the browser can see USBsp, but your user does not have permission to open the USB device.

  Create this file manually:

  /etc/udev/rules.d/50-usbsp.rules

  With this content:
  
  ```
  SUBSYSTEM=="usb", ATTR{idVendor}=="1209", ATTR{idProduct}=="cd00", MODE="0660", GROUP="plugdev", TAG+="uaccess"
  ```

  Then reload udev:

  sudo udevadm control --reload-rules
  sudo udevadm trigger

  Unplug and reconnect USBsp, then try again.