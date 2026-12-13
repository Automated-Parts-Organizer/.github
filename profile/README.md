# Automated Parts Organizer

**University of Michigan · EECS 373 · Fall 2026**

Select a bin on the keypad and an XY plotter brings it to the pickup station. When you return the bin, an NFC reader identifies it so the plotter can put it back in its assigned slot.

[Motion control and RFID](https://github.com/Automated-Parts-Organizer/XY-Plotter-RFID) · [User interface and audio](https://github.com/Automated-Parts-Organizer/Keypad-LCD-Speaker) · [3D parts](https://github.com/Automated-Parts-Organizer/3D-Parts)

## Project Demo

[![Automated Parts Organizer Demo](https://img.youtube.com/vi/jcin6KNcXl4/maxresdefault.jpg?v=3)](https://youtu.be/jcin6KNcXl4)

▶ Click the image above to watch the full demonstration.



## Reaching the back row

The organizer stores six bins in two rows. The hook needs a clear path to reach the rear row, so a request can involve moving more than one bin.

| Storage layout | Left | Center | Right |
| --- | :---: | :---: | :---: |
| Rear | 1 | **2** | 3 |
| Front | 4 | **5** | 6 |

For example, if you request **bin 2** while **bin 5** is in front of it, the plotter temporarily moves bin 5 aside, retrieves bin 2, then restores bin 5. If bin 5 is already checked out, the controller skips those extra moves.

## System architecture

Two Infineon XMC4700 Relax Kits run separate C applications built with ModusToolbox. The interface board handles user input and feedback. The motion board tracks bin locations, reads tags and controls the mechanism.

```mermaid
flowchart TD
    K["4×4 keypad"] --> UI["Interface controller · XMC4700"]
    UI --> L["16×2 LCD"]
    UI --> S["WAV prompts via DAC and speaker"]
    UI <-->|UART · 115200 baud| M["Motion controller · XMC4700"]
    T["RC522 tag reader"] --> M
    H["Homing switches"] --> M
    M --> XY["X and Y stepper motors"]
    M --> Z["Linear actuator and hook"]
```

The motion controller uses limit switches to establish a home position. Timer-driven step pulses accelerate and decelerate the XY carriage, while a linear actuator lowers and raises the hook to engage each bin.

## Controller communication

The boards exchange single ASCII characters over UART. The same bin digit travels in opposite directions depending on who starts the operation.

| Operation | Initial request | Acknowledgment and progress |
| --- | --- | --- |
| Retrieve | The interface sends the confirmed bin number (`1`–`6`). | The plotter sends `F` when fetching starts and `D` when complete, or `N` if the bin is unavailable. |
| Return | The plotter reads the bin number from the NFC tag and sends it to the interface. | The user presses `A` to confirm. The interface sends `A`, then the plotter sends `S` when sorting starts and `R` when complete. |

## Explore the build

- **[XY-Plotter-RFID](https://github.com/Automated-Parts-Organizer/XY-Plotter-RFID)** covers axis control, hook sequencing, bin coordinates, tag memory and hardware calibration.
- **[Keypad-LCD-Speaker](https://github.com/Automated-Parts-Organizer/Keypad-LCD-Speaker)** covers keypad scanning, LCD menus and WAV playback from a microSD card through a speaker amplifier.
- **[3D-Parts](https://github.com/Automated-Parts-Organizer/3D-Parts)** contains the mechanical design files.

For a hardware build, start with the pin maps in both firmware repositories. Verify the homing switch polarity and travel limits before running the plotter. The interface currently waits for UART responses without a timeout, so a missing response can leave the display waiting indefinitely.
