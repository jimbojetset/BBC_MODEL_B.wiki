# Turtle floor

The Jessop Ralph floor turtle runs from the original Acornsoft or Logotron Logo software through the BBC’s User VIA.

![Jessop turtle drawing a blue rosette with Max speed enabled](images/turtle-floor.png)

*A rosette drawn through the emulated motor interface, shown at the 1 m zoom with Max speed enabled. The turtle covers the pen marks beneath it.*

## Connect the turtle

Enable **Peripherals → Turtle** to connect a Jessop Ralph turtle and show its separate SDL window. **View → Turtle drawing floor** reopens the window and is greyed out unless the turtle is connected. Closing the drawing window hides it while the turtle continues operating. To connect the turtle and open its window at startup, use `BBC_JESSOP_TURTLE=1`:

```sh
BBC_JESSOP_TURTLE=1 dotnet run --project BBC_MODEL_B.csproj
```

Enabling Turtle does not load or replace ROMs and does not reset the BBC. It always displays a reminder to load your chosen Logo ROMs through **Sideways Memory**, even if Logo ROMs are already fitted. Turtle can be enabled without any Logo ROMs installed.

## Load Logo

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

## Draw a rosette

For an 18-circle rosette with Acornsoft Logo, start near the centre, select a pen colour, and enter:

```logo
PENDOWN
REPEAT 18 [REPEAT 36 [FORWARD 30 RIGHT 10] RIGHT 20]
PENUP
```

The pattern is approximately 70 cm across and takes several minutes at normal speed. The wheel encoders have limited resolution, so the circles may not close exactly.

Disabling Turtle closes the drawing window, unloads fitted Logo ROMs (including moved sockets) and resets the BBC, preserving other fitted ROM and RAM banks. The OS ROM and reset vector remain intact when the Logo ROM configuration changes.

## Floor and pen controls

The floor defaults to **3 m × 3 m**, with **2 m × 2 m** and **1 m × 1 m** zoom presets centred on the same origin. A faint grid marks **0.25 m** squares. The turtle starts in the centre, facing up; its 300 mm body, clear dome and visible mechanisms follow the [Museums Victoria Jessop reference](https://collections.museumsvictoria.com.au/items/2620712). The turtle moves and turns as its wheels travel, including between encoder pulses. The drawing window has a fixed size, with text rendered at the display’s native pixel density.

The pen buttons select **Red**, **Blue**, **Green**, or **Black** (the default); changing pens preserves the colour of existing lines, including in PNG exports.

The **Size** buttons align above Red, Blue and Green. **Max speed**, beside **Clear**, switches the wheels and pen to a faster mode, aiming for 10× normal speed. The button stays highlighted while this mode is on. Encoder transitions are held until the BBC reads them so Logo cannot skip feedback pulses. Logo processing and polling delays limit the total speed-up; the hooter stays at its normal pitch. The button is off for a newly attached turtle; click again to return to normal speed. Speed and pending feedback are preserved in save states.

Zoom does not alter physical distances. The turtle keeps moving beyond the edge of the view. The status line tells you when its centre is out of view.

**Load grid** replaces the reference grid with a PNG, JPEG, BMP or WebP image. The image fills the 3 m floor, keeping its proportions and cropping the edges around the centre. It is shown at 30% opacity (dimmed by 70%). Zoom stays aligned with the drawing. **Default grid** restores the 0.25 m grid without changing the ink or turtle position. The custom background is kept while the window is hidden, but is not included in PNG exports or machine save states.

**Save PNG** writes the full 3 m floor to a timestamped file in `Drawings/` at 3000 × 3000 pixels, containing only the pen marks on white, without the grid or turtle. Marks outside that floor are clipped in the export. **Clear** removes pen marks while preserving position and heading. Disconnecting the turtle removes its current drawing; save before disconnecting.

## User port and timing

The attachment uses PB0 for pen power, PB1/PB2 for right-wheel direction/power, PB3/PB4 for left-wheel direction/power, PB5/PB6 for wheel sensors, and PB7 for pen feedback or hooter output depending on DDRB and Timer 1’s ACR output setting. It uses no CB1/CB2 handshake. The Logo `HOOT` command drives the speaker through Timer 1 PB7 pulses. The emulator keeps the driver’s pitch and duration and approximates the speaker response. Mute and pause also apply to the hooter. Mouse and switched-joystick user-port input is ignored while the turtle is attached; the analogue joystick and Port A printer remain separate.

Wheel feedback follows the [Jessop technical notes](https://stardot.org.uk/forums/download/file.php?id=61468): one encoder transition per 1.750 mm, at a nominal 100 mm/s while powered. Pen feedback uses an approximate 200 ms per cam half-turn. Timing follows emulated CPU cycles; motor inertia is not modelled. Reset releases the motor outputs while retaining sensor position.

## Save states

Save states and debugger Back keep the turtle attachment, sensor phases, position, heading and drawing. Format 39 also saves the Teletext adapter, broadcast carousel and selected region.

Older saves still load:

- Format 38 restores Teletext with London selected.
- Format 37 introduced Max speed, pending encoder feedback and the Timer 1 PB7 output phase.
- Formats 32–36 restore at normal turtle speed.
- Format 34 drawings load in black. Later formats retain pen and stroke colours.
- Format 33 restores the turtle signals with a fresh drawing centred on the floor.
- Format 32 loads without a turtle.

## Drawing tips

- The default pen is Black. Choose Red, Blue, Green or Black before starting a drawing or change pens between commands.
- Max speed aims to move the wheels and pen 10× faster, but Logo still needs time to process commands and poll the sensors. An Acornsoft Logo square-and-circle test fell from about 70 seconds to 25 seconds; polling and command overhead still apply. Turn it off for physical timing.
- With the Acornsoft Jessop driver loaded and FLOOR selected, enter `HOOT` to sound the turtle’s speaker. Its pitch is unaffected by Max speed.
- The 1 m view is useful for detailed small patterns; use 2 m or 3 m for larger drawings.
- Clear removes the ink and leaves the turtle where it is. Deselecting and enabling Turtle starts a new centred turtle, but disabling unloads Logo and resets the BBC. Reload the chosen ROMs manually before continuing.
- Save PNG excludes both the default grid and custom reference images. Custom grids are window preferences and are not stored in machine snapshots.
- Closing only the window does not stop the turtle. Deselecting Peripherals → Turtle closes it, detaches the device, removes the Logo ROMs and resets the BBC.

See the [Emulator manual](Emulator) for mounting the extensions disc and managing sideways memory.
