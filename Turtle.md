# Turtle floor

Operate a virtual Jessop Ralph floor turtle with the original Acornsoft or Logotron Logo software and User VIA signals.

![Turtle floor with a blue rosette, aligned size buttons, pen colours and highlighted Max speed](images/turtle-floor.png)

*Current Turtle window at the 1 m view, showing a rosette drawn through the emulated motor interface. Max speed is switched on to show its persistent highlight. Captured directly from the current SDL renderer; the turtle body covers the ink beneath it.*

Enable **Peripherals → Turtle** to connect a Jessop Ralph turtle and show its separate SDL window. **View → Turtle drawing floor** reopens the window and is greyed out unless the turtle is connected. Closing the drawing window hides it while the turtle continues operating. The attachment and window can also be enabled at startup with `BBC_JESSOP_TURTLE=1`:

```sh
BBC_JESSOP_TURTLE=1 dotnet run --project BBC_MODEL_B.csproj
```

Enabling Turtle does not load or replace ROMs and does not reset the BBC. It always displays a reminder to load your chosen Logo ROMs through **Sideways Memory**, even if Logo ROMs are already fitted. Turtle can be enabled without any Logo ROMs installed.

For **Acornsoft Logo**, manually fit `ROMS/LOGO-1.rom` and `ROMS/LOGO-2-1201387.rom` in available expansion sockets (for example A and B), then reset the BBC so MOS recognises the language. For **Logotron Logo**, fit `ROMS/Logotron LOGO 1.01 1984.rom` instead. Use one Logo package at a time to avoid competing `*LOGO` commands.

With Logotron, mount `Assets/LOGOX.ssd` and enter:

```logo
*LOGO
USE "uJES
FLOOR
```

Movement and pen control have been tested at normal and Max speed. Its default `FD 100` moves approximately 175 mm, which differs from Acornsoft’s distance scale.

For Acornsoft Logo, with Turtle enabled, mount `Assets/AcornsoftLogo.ssd` and enter `*LOGO`. At the Logo prompt, load the driver and select the floor turtle:

```logo
LOAD "JESSOP
FLOOR
```

Logo uses a leading double quote for a literal word, so `LOAD "JESSOP` has no closing quote. Paste commands into the main BBC window with **Ctrl+V**. `FLOOR` directs commands to the separate Turtle window; `SCREEN` switches to Logo's on-screen turtle. They do not move together automatically.

For an 18-circle rosette with Acornsoft Logo, start near the centre, select a pen colour, and enter:

```logo
PENDOWN
REPEAT 18 [REPEAT 36 [FORWARD 30 RIGHT 10] RIGHT 20]
PENUP
```

The pattern is approximately 70 cm across and takes several minutes at normal speed. Small closure errors reflect the wheel encoder resolution.

Disabling Turtle closes the drawing window, unloads fitted Logo ROMs (including moved sockets) and resets the BBC, preserving other fitted ROM and RAM banks. The OS ROM and reset vector remain intact when the Logo ROM configuration changes.

The floor defaults to **3 m × 3 m**, with **2 m × 2 m** and **1 m × 1 m** zoom presets centred on the same origin. A faint **0.25 m grid** provides scale. The turtle starts in the centre, facing up; its 300 mm body, clear dome and visible mechanisms follow the [Museums Victoria Jessop reference](https://collections.museumsvictoria.com.au/items/2620712). Movement and rotation follow continuous differential wheel travel, rather than jumping between encoder pulses. The drawing window has a fixed size, with text rendered at the display’s native pixel density. Pen buttons select **Red**, **Blue**, **Green**, or **Black** (the default); changing pens preserves the colour of existing lines, including in PNG exports.

The **Size** buttons align above Red, Blue and Green. **Max speed**, beside **Clear**, toggles a highlighted accelerated mode (off by default), targeting 10× wheel and pen speed. Encoder transitions are held until the BBC reads them so Logo cannot skip feedback pulses. Logo processing and polling delays limit the total speed-up; the hooter stays at its normal pitch. The button is off for a newly attached turtle; click again to return to normal speed. Speed and pending feedback are preserved in save states.

Zoom does not alter physical distances. Motion is not stopped or wrapped at the view boundary; the status line indicates when the turtle centre is outside the view.

**Load grid** replaces the reference grid with a PNG, JPEG, BMP or WebP image. It uses a centred fill crop over the 3 m floor, preserving aspect ratio, and is dimmed by 70% (30% opacity). Zoom stays aligned with the drawing. **Default grid** restores the 0.25 m grid without changing the ink or turtle position. The custom background is kept while the window is hidden, but is not included in PNG exports or machine save states.

**Save PNG** writes the full 3 m floor to a timestamped file in `Drawings/` at 3000 × 3000 pixels, containing only the pen marks on white, without the grid or turtle. Marks outside that floor are clipped in the export. **Clear** removes pen marks while preserving position and heading. Disconnecting the turtle removes its current drawing; save before disconnecting.

The attachment uses PB0 for pen power, PB1/PB2 for right-wheel direction/power, PB3/PB4 for left-wheel direction/power, PB5/PB6 for wheel sensors, and PB7 for pen feedback or hooter output depending on DDRB and Timer 1’s ACR output setting. It uses no CB1/CB2 handshake. The original Logo `HOOT` command produces audio from Timer 1 PB7 pulses, preserving the driver’s pitch and duration. Speaker response is approximated; sound follows the emulator’s mute and pause controls. Mouse and switched-joystick user-port input is ignored while the turtle is attached; the analogue joystick and Port A printer remain separate.

Wheel feedback follows the [Jessop technical notes](https://stardot.org.uk/forums/download/file.php?id=61468): one encoder transition per 1.750 mm, at a nominal 100 mm/s while powered. Pen feedback uses an approximate 200 ms per cam half-turn. Timing follows emulated CPU cycles; motor inertia is not modelled. Reset releases the motor outputs while retaining sensor position. Save states and debugger backward stepping preserve the attachment, sensor phases, position, heading and drawing. New saves use format 39 and also preserve the Teletext adapter, broadcast carousel and selected region. Format 38 saves remain readable and select London. Format 37 introduced Max speed and pending encoder feedback, alongside the Timer 1 PB7 output phase. Format 37 saves remain readable. Pen and stroke colours remain preserved; existing format 32, 33, 34, 35 and 36 saves remain readable and restore at normal speed. Format 34 drawings load in black. Format 32 restores without a turtle; format 33 restores its signals with a fresh centred drawing.

## Drawing tips

- The default pen is Black. Choose Red, Blue, Green or Black before starting a drawing or change pens between commands.
- Max speed targets 10× mechanics, not a guaranteed 10× drawing-time reduction. An Acornsoft Logo square-and-circle test fell from about 70 seconds to 25 seconds; polling and command overhead still apply. Turn it off for physical timing.
- With the Acornsoft Jessop driver loaded and FLOOR selected, enter `HOOT` to sound the turtle’s speaker. Its pitch is unaffected by Max speed.
- The 1 m view is useful for detailed small patterns; use 2 m or 3 m for larger drawings.
- Clear erases ink, not position. Deselecting and enabling Turtle starts a new centred turtle, but disabling unloads Logo and resets the BBC. Reload the chosen ROMs manually before continuing.
- Save PNG excludes both the default grid and custom reference images. Custom grids are window preferences and are not stored in machine snapshots.
- Closing only the window does not stop the turtle. Deselecting Peripherals → Turtle closes it, detaches the device, removes the Logo ROMs and resets the BBC.

See the [Emulator manual](Emulator) for mounting the extensions disc and managing sideways memory.
