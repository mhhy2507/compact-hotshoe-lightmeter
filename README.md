# Compact Hotshoe Lightmeter

Compact Hotshoe Lightmeter is a compact reflected-light meter designed for film cameras. It uses a VEML7700 sensor, displays readings on a 0.96-inch OLED, and mounts directly on a camera hot shoe.

This repository contains the hardware files, assembly documentation, and instructions for installing firmware through the [Lumyter web flasher](https://lumyterfirm.netlify.app/). Firmware installation is provided through the website; firmware source code and offline binaries are not distributed in this repository.

![Compact Hotshoe Lightmeter mounted on a camera](./z7702231088366_2e43bcccb29781f7fe609af6a80b631d.jpg)

![Compact Hotshoe Lightmeter held in hand](./z7702231093483_2ba8797bc4476bf68e22b9881fd131a8.jpg)

## Key specifications

| Specification              | Value                                   |
| -------------------------- | --------------------------------------- |
| Metering type              | Reflected-light metering                |
| Sensor                     | VEML7700                                |
| Display                    | 0.96-inch OLED                          |
| ISO range                  | 12–3200                                |
| Aperture range             | f/1.4–f/48                             |
| Shutter speed range        | 1/8000–30 seconds                      |
| Exposure compensation (EV) | -3 to +3                                |
| Microcontroller            | ESP32-C3 Super Mini                     |
| Battery                    | LiPo with protection circuit            |
| Battery life               | Approximately 4 hours of continuous use |
| Camera mount               | Hot shoe                                |

Specifications and battery life may vary depending on components, sensor calibration, and battery condition.

## Parts list

Check component dimensions and PCB footprints before ordering. The assembly guide shows the component placement and wiring for the included hardware.

| Part                    | Notes                                                                   | Purchase link                                    |
| ----------------------- | ----------------------------------------------------------------------- | ------------------------------------------------ |
| ESP32-C3 Super Mini     | Microcontroller board                                                   | [ESP32-C3](https://s.shopee.vn/8AYE4zX2Xo)        |
| VEML7700 sensor         | Light sensor                                                            | [VEML7700](https://s.shopee.vn/1153XuJGRo)        |
| Sensor lens             | Choose a lens that fits the sensor and case design                      | [lens Xs Max X2](https://s.shopee.vn/3VmOWakIHT)  |
| 0.96-inch OLED          | Check the interface and dimensions before purchasing                    | [Oled 0.96 I2C](https://s.shopee.vn/AAJISxIDwW)   |
| Resistors size 1208 SMD | 103 (R4, R5, R6), 100 (R11, R12), 472 (R1, R2)                          |                                                  |
| Potentiometer           | Refer to the circuit diagram                                            | [W16X2 - 103](https://s.shopee.vn/7VIXI8UgeS)     |
| Push buttons            | MODE and ISO buttons                                                    | [6x6 push button](https://s.shopee.vn/AAJIT7Jkjh) |
| Switch                  | Power switch                                                            | [SS12D07](https://s.shopee.vn/7pvNgxSuUL)         |
| LiPo charging board     | Choose one compatible with the battery and circuit                      | [TP4056](https://s.shopee.vn/6fjQIsrOHC)          |
| Capacitor 0805 SMD      | 0.1uF (C14), 10uF (C24)                                                 |                                                  |
| LiPo battery            | Choose a voltage and size compatible with the case and charging circuit | [701230 Lipo](https://s.shopee.vn/50bCJv8a03)     |

## Hardware files

| File | Contents and use |
| ---- | ---------------- |
| [Assembly and wiring guide](./Hardware/wiring.pdf) | Illustrated soldering and wiring instructions in Vietnamese, including the charging module, battery-voltage divider, OLED, sensor, and button connections. |
| [PCB manufacturing files](./Hardware/PCB/compact-hotshoe-lightmeter-pcb-v3.rar) | Gerber layers and drill files for PCB fabrication. Extract the archive to review the layers and prepare the files required by your PCB manufacturer. |
| [Case print project (.3mf)](./Hardware/CAD/case_V1_noncutleft___1_fn.3mf) | Bambu Studio project containing the case parts. The saved profile uses PETG, a 0.4 mm nozzle, and 0.12 mm layers; adapt it to your printer and material. |
| [Case CAD model (.STEP)](./Hardware/CAD/case_V1_fn.STEP) | Case geometry for inspection or modification in a compatible CAD program. |

## Assembly instructions

Use the [illustrated assembly and wiring guide](./Hardware/wiring.pdf) together with the parts list. Verify the pinout of your exact ESP32-C3 Super Mini, OLED, and sensor modules before soldering.

1. **Gather the parts** listed above and check the actual dimensions of the display, battery, switch, and board.
2. **Print the case** from [`case_V1_noncutleft___1_fn.3mf`](./Hardware/CAD/case_V1_noncutleft___1_fn.3mf). Check the fit with your components before final assembly.
3. **Assemble the circuit** following the [assembly and wiring guide](./Hardware/wiring.pdf). It includes a battery-voltage divider made from two 10 kOhm resistors. Carefully check battery polarity and power connections before applying power.
4. **Align the sensor and lens** with the metering window in the case. Make sure glue or case parts do not obstruct the sensor.
5. **Install the OLED, push buttons, rotary control, and switch** in their corresponding case openings.
6. **Flash and test the circuit before closing the case:** follow the [firmware flashing guide](./Firmware/README.md), then confirm that the display and controls work. Test battery operation after checking the charging-module and battery connections.
7. **Close the case and test the hot-shoe fit.** Do not force or overtighten parts that do not fit correctly.

Do not use a swollen, punctured, or damaged battery. Use a charging board compatible with your LiPo battery, and do not leave the battery charging unattended.

The illustrated guide shows a modified OLED module. Check the pictured connections against your module before soldering; the required modification may depend on its layout.

## Flashing firmware in your browser

Install firmware using [lumyterfirm.netlify.app](https://lumyterfirm.netlify.app/) in Chrome or Edge on a computer, with a USB cable that supports **data transfer**.

Follow the **[firmware flashing guide with screenshots](./Firmware/README.md)** to select the firmware version, connect the correct COM port, and flash your device.

## User guide

### Buttons and rotary control

- **Right-side rotary control:** adjusts aperture or shutter speed, depending on the mode.
- **Left MODE button:** changes modes; press and hold to switch modes or enter/exit EV adjustment.
- **Right button (ISO):** adjusts ISO; in EV mode, it changes the EV value.
- **A on the display:** aperture-priority mode.
- **S on the display:** shutter-priority mode.

### Mode A — Aperture priority

1. Turn on the meter. It starts in Mode A.
2. Confirm that **A** appears in the upper-right corner of the display.
3. Turn the right-side rotary control to select an aperture.
4. Read the recommended shutter speed.
5. Press the right-side ISO button to set the ISO of the film you are using.

### Mode S — Shutter-priority

1. Press and hold the left MODE button for about **1 second** to switch to Mode S.
2. Confirm that **S** appears in the upper-right corner of the display.
3. Turn the right-side rotary control to select a shutter speed.
4. Read the recommended aperture.
5. Press the right-side ISO button to set the ISO of the film you are using.

### Exposure compensation (EV)

1. Press and hold MODE for about **4 seconds** until EV adjustment appears.
2. Use the right-side ISO button to change the EV value within the range of **-3 to +3**.
3. Press and hold MODE for about **4 seconds** again to exit. The meter returns to the previous A or S mode.

## Checking metering accuracy

Compare the assembled meter with a reliable reflected-light meter, or a camera with a known-good exposure meter. Use a uniform target that fills both meters' metering areas. This checks agreement with the reference; it does not establish a certified accuracy specification. A phone app or an incident-light reading alone is not an equivalent reference for this test.

### Test setup

1. Use a large, matte, uniformly lit gray card or neutral surface. Keep it free of shadows and reflections, and make sure it completely fills both meters' metering areas.
2. Position both meters close together and aim at the same part of the target from the same angle. Keep your body from shading the target.
3. Set the same ISO and aperture on both meters, select **Mode A** on Compact Hotshoe Lightmeter, and set exposure compensation to **0** on both devices.
4. Use steady lighting. Let each reading settle, then record at least five paired shutter-speed readings without changing the setup.
5. Repeat in dim, medium, and bright light. Record the firmware version, ISO, aperture, lighting, reference meter, and battery state with the results.

### Compare the readings

At the same ISO and aperture, calculate the exposure difference in stops:

```text
Difference (EV) = log2(reference exposure time / Compact Hotshoe Lightmeter exposure time)
```

Use exposure times in seconds: for example, 1/125 means 0.008 seconds. A positive result means Compact Hotshoe Lightmeter recommends a shorter exposure than the reference; a negative result means it recommends a longer exposure.

The following are calculation examples, not measured results from this project:

| Reference shutter speed | Compact Hotshoe Lightmeter shutter speed | Difference |
| ----------------------- | ---------------------------- | ---------- |
| 1/125 s | 1/125 s | 0 EV |
| 1/125 s | 1/160 s | Approximately +0.36 EV |
| 1/125 s | 1/250 s | +1 EV |

For each lighting level, report the average difference and the spread of the repeated readings. Allow for the reference meter's own uncertainty and the rounding of displayed shutter speeds. This repository does not claim a tested accuracy tolerance.

### Interpret the results

- **A consistent offset across lighting levels:** recheck ISO and exposure compensation. If you use EV adjustment to compensate, repeat the comparison to confirm the direction and amount of correction.
- **An offset that changes with brightness:** check sensor/lens alignment, shading, the target size, and the reference meter's metering area. One EV correction may not correct the full range.
- **Readings that fluctuate on a static target:** repeat with steady daylight or a non-flickering light source, then inspect power and sensor connections.

Check repeatability again after closing the case, since the lens position and metering window can affect the result. Save the measured results with the hardware and firmware versions when reporting an issue.

## Repository structure

```text
compact-hotshoe-lightmeter/
├── Firmware/
│   ├── README.md                 # Web flashing guide
│   └── images/                   # Flashing screenshots
├── Hardware/
│   ├── CAD/
│   │   ├── case_V1_fn.STEP
│   │   └── case_V1_noncutleft___1_fn.3mf
│   ├── PCB/
│   │   └── compact-hotshoe-lightmeter-pcb-v3.rar
│   └── wiring.pdf                # Illustrated assembly and wiring guide
├── LICENSES/                     # Full license texts
├── LICENSE                       # License scope and attribution
├── README.md
├── z7702231088366_2e43bcccb29781f7fe609af6a80b631d.jpg
└── z7702231093483_2ba8797bc4476bf68e22b9881fd131a8.jpg
```

## Contributing

Contributions are welcome for assembly documentation, translations, compatible component information, and metering comparison results. Include your hardware revision, firmware version, and test conditions when reporting a problem.

## License

Original CAD and PCB design files in `Hardware/CAD/` and `Hardware/PCB/` are licensed under **[CERN-OHL-P-2.0](./LICENSES/CERN-OHL-P-2.0.txt)**. Original documentation and project-created images, including the assembly guide, are licensed under **[CC BY 4.0](./LICENSES/CC-BY-4.0.txt)**.

These licenses allow commercial reuse subject to their notice and attribution requirements. See [LICENSE](./LICENSE) for the scope and attribution details. Firmware served by the web flasher is outside the scope of these repository licenses.
