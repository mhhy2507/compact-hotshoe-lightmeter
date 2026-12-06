# Firmware Flashing Guide

Flash your Compact Hotshoe Lightmeter firmware directly from [the Lumyter web flasher](https://lumyterfirm.netlify.app/).

Firmware installation is provided through the website. This folder contains the flashing guide and screenshots; firmware source code and offline binaries are not distributed here.

## Before you start

- Use Google Chrome or Microsoft Edge on a computer.
- Connect your device to the computer with a USB data cable.

## 1. Select the firmware version

Open [https://lumyterfirm.netlify.app/](https://lumyterfirm.netlify.app/) and go to **Flash ESP32**. In the **Flash Tool** panel, select the firmware version that matches your device from the dropdown menu.

The screenshots below show an earlier product label. Choose the firmware for your lightmeter's ESP32-C3 hardware.

![Step 1: Select the firmware version](./images/01-select-firmware.png)

## 2. Connect your device

Click **Connect Device**. In the browser's serial port dialog, select the correct COM port for your device, then click **Connect**.

The screenshot shows **USB JTAG/serial debug unit (COM11)** as an example. Your COM port number may be different.

![Step 2: Select the correct COM port and click Connect](./images/02-connect-device.png)

## 3. Flash the firmware

Wait until the **Flash Tool** status shows **Connected** and the log confirms the connection. Then click **Flash Firmware**.

![Step 3: Confirm the connection and click Flash Firmware](./images/03-flash-firmware.png)

Keep the device connected and wait for flashing to finish. When the log shows **Firmware written successfully!**, wait for the device to restart before unplugging it.

## Troubleshooting

- If no port appears, check that the USB cable supports data transfer and try another USB port.
- Close serial monitors or other applications that may be using the device's COM port, then connect again.
- If connection stalls, try holding the board's **BOOT** button while connecting, then release it once connected.
- Reload the page and reselect the correct device port if necessary.

After flashing, check the display and controls, then follow the [metering accuracy check](../README.md#checking-metering-accuracy).

## License

The original guide and project-created screenshots are covered by the repository's [documentation license](../LICENSE). This does not grant a license to the firmware served by the website.
