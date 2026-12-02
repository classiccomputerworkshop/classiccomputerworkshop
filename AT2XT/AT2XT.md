# AT₂XT V2.0
### PS/2 Keyboard & Joystick Adapter for IBM PC/XT-Compatible Computers

**Give your XT a PS/2 keyboard—and put a joystick to work in keyboard-controlled games.**

AT₂XT is an external adapter from **BrassPyXL Software** that connects a PS/2 keyboard to a computer using the IBM PC/XT keyboard protocol. V2.0 adds a controller port for passive Atari-style joysticks and wired Sega Genesis controllers, along with programmable direction and button assignments.

The adapter also gives extra keyboard keys useful jobs on an XT. Windows, Menu, and supported multimedia keys can become XT key assignments or macro triggers. Configure the adapter from DOS, save your settings, and use them again after the computer has been switched off.

> **No resident software. No separate power supply. No extra configuration cable.**
> AT₂XT operates independently once configured. AT2XT.COM is a setup utility, rather than a driver that must remain loaded.

---

## At a glance

| Feature | What it does |
| --- | --- |
| PS/2 keyboard input | Translates supported keyboard input into XT keyboard signals |
| XT connection | Connects through a 5-pin DIN XT keyboard cable |
| Shared controller port | Accepts passive Atari-style sticks and wired Genesis 3- and 6-button pads |
| Live direction-mode switch | Selects combined cardinal keys or dedicated diagonal keys |
| Programmable controls | Assigns keyboard keys to controller directions and supported buttons |
| 10 keyboard slots | Maps extra keyboard keys to XT keys or macros |
| DOS configuration utility | Edits assignments, names, macros, and joystick settings |
| Persistent settings | Stores configuration in the adapter's EEPROM |
| Two-way configuration link | Exchanges settings through the existing XT keyboard cable |
| Keyboard-port power | Requires no external power supply |

## How it works

AT₂XT sits between the computer and its input devices. Inside the enclosure, a **5 V / 16 MHz ATmega328P Pro Mini** reads the keyboard and controller, manages key state, and generates the timing and signals expected by the XT keyboard interface.

```mermaid
flowchart TD
    K["PS/2 keyboard"] --> A["AT₂XT adapter"]
    J["Atari / Genesis controller"] --> A
    A --> X["XT keyboard port"]
    U["AT2XT.COM on the XT"] <-->|"Custom configuration protocol over the same cable"| A
```

### Keyboard conversion

A PS/2 keyboard reports key presses and releases using its own scan-code protocol. AT₂XT interprets those events and translates supported keys into the corresponding XT make and break codes.

This is an active protocol converter: it does more than connect differently shaped plugs. The computer receives keyboard signals through its existing XT keyboard interface, allowing ordinary software to use the input without an AT₂XT-specific resident driver.

### Joystick-to-keyboard translation

The controller port reads directions and buttons, then turns them into assigned keyboard actions. A game sees keyboard input, so the game does not need to support the connected Atari or Genesis controller directly.

For example, a controller can operate a game that normally uses keypad movement and Space to fire. If another game uses different controls, the assignments can be changed in AT2XT.COM.

Held controller actions produce keyboard-style repeat behavior. The firmware also tracks input sources separately: if a physical keyboard key and a joystick control share an assignment, releasing one does not release the XT key while the other still holds it.

### Two-way configuration through the keyboard cable

The original XT keyboard interface was not designed as a general-purpose configuration connection. AT₂XT adds a **custom two-way protocol** that lets AT2XT.COM communicate with the adapter through the existing keyboard cable.

At a high level, the utility requests the adapter's current configuration, lets the user edit it, and transfers the revised settings back. The adapter checks the received data, writes it to EEPROM, verifies the stored data, and returns a status response.

**No USB, serial, or additional hardware connection is required to configure the assembled adapter.** Once saved, settings remain inside the adapter and are loaded at startup.

## Controller support and direction modes

| Controller | Available controls |
| --- | --- |
| Passive Atari-style joystick, such as a stock CX40 | Directions and one Fire button |
| Wired Genesis 3-button controller | Directions, A, B, C, and Start |
| Wired Genesis 6-button controller | Directions, A, B, C, X, Y, Z, Start, and Mode |

The firmware polls the shared controller connector and recognizes the extra control responses used by supported Genesis pads. A passive Atari stick uses its direction and Fire connections.

### 4-key mode

The four cardinal direction assignments determine movement. A diagonal holds both adjacent keys at the same time—for example, Up + Left.

### 8-key mode

Each diagonal has a dedicated assignment. Up-left can therefore produce keypad 7 instead of holding keypad 8 and keypad 4 together.

The rocker switch changes modes live. Its electrical states are **open for 4-key mode** and **closed for 8-key mode**. The cardinal and button bindings are shared by both modes; there is no need to configure separate profiles.

### Factory controller assignments

| Control | Default keyboard action |
| --- | --- |
| Up | Keypad 8 |
| Down | Keypad 2 |
| Left | Keypad 4 |
| Right | Keypad 6 |
| Up-left, in 8-key mode | Keypad 7 |
| Up-right, in 8-key mode | Keypad 9 |
| Down-left, in 8-key mode | Keypad 1 |
| Down-right, in 8-key mode | Keypad 3 |
| B / Atari Fire | Space |
| Genesis Start | Enter |
| A, C, X, Y, Z, and Mode | Unassigned |

These are defaults for a fresh configuration or Restore Defaults. Updating firmware does not automatically replace existing saved assignments.

## Programmable extra keyboard keys

Modern PS/2 keyboards often have keys that an original XT keyboard did not provide. AT₂XT offers **10 programmable slots** for eligible extra keys, including Windows, Menu, and supported multimedia keys.

A slot can learn a source key, receive a descriptive name, and be assigned an XT key or a macro. Examples include mapping a Menu key to a frequently used game control or using an extra key to type a short DOS command.

Each macro has a **24-byte storage budget**. Ordinary recorded characters use one byte; modifier chords use more space. The utility shows the remaining capacity and provides an option to append Enter after playback.

The keyboard must actually transmit a supported PS/2 scan code for a key to be learned. AT₂XT does not make every key on every keyboard programmable, and normal keyboard keys reserved by the firmware remain available for ordinary use.

## Getting started

1. **Switch the computer off.** Connect AT₂XT to its XT keyboard port.
2. Connect a PS/2-compatible keyboard to the adapter's mini-DIN socket.
3. Optionally connect a supported controller to the DE-9 port.
4. Switch the computer on and use the keyboard normally.
5. Run **AT2XT.COM** in DOS when you want to customize settings.

The adapter receives power from the computer's keyboard port. Switch the computer off before connecting or disconnecting input hardware.

### Configuring the adapter

| Utility control | Action |
| --- | --- |
| **1–9** | Select keyboard slots 1–9 |
| **0** | Select keyboard slot 10 |
| **J** | Open Joystick Keys |
| **E**, within Joystick Keys | Assign all eight directions in sequence |
| **B**, within Joystick Keys | Open controller-button assignments |
| **R**, within Joystick Keys | Restore all joystick direction and button defaults |
| **S**, at the main screen with pending edits | Save changes and exit, after confirmation |
| **Esc** | Go back, cancel, or exit as prompted |

When assigning a direction or button, wait for **Ready**, then tap and release the desired keyboard key. The direction editor walks through all eight positions, regardless of the current rocker-switch mode.

A **\*** marks pending edits. To save, return to the main screen, choose **S**, and confirm **Y**. Release keyboard keys and controller buttons, center the joystick, and wait for **Saved and verified**.

## Compatibility notes

- **Computer:** Requires an IBM PC/XT-compatible keyboard interface. A 5-pin DIN connector alone does not establish compatibility; an AT-protocol port uses different signaling.
- **Keyboard:** Requires PS/2 signaling. A passive USB-to-PS/2 plug does not convert a USB-only keyboard.
- **Controller:** A DE-9 connector alone does not establish compatible wiring. Some Flashback controllers and other DE-9 devices use different electrical arrangements.
- **Games:** Joystick controls emulate keyboard keys. Match the assignments and direction mode to the game's keyboard controls. Keypad behavior may also depend on the game and Num Lock state.
- **Utility:** Use the matching V2.0 AT2XT.COM and firmware. The utility runs in DOS text mode and is needed only for configuration.

## Common questions

**Does the joystick require a PC game port?**  
No. It connects to AT₂XT's controller socket and produces keyboard input through the XT keyboard port.

**Do I need to load a driver before starting a game?**  
No. Normal operation is handled by the adapter. Run AT2XT.COM only when changing settings.

**Can the keyboard and joystick be used together?**  
Yes. The adapter handles both sources and preserves shared held-key state.

**Does saving settings require opening the case?**  
No. AT2XT.COM communicates through the connected XT keyboard cable.

**Will settings survive a power cycle?**  
Yes. Successfully saved settings are retained in EEPROM.

---

**AT₂XT V2.0 · BrassPyXL Software**

IBM, Atari, and Sega names identify compatible interfaces or controller types. AT₂XT is an independent product and is not affiliated with those companies.
