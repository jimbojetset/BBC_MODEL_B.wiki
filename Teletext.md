# Teletext adapter

The Acorn ANE01 Teletext adapter connects to the BBC's **1MHz bus** and receives [NMS Ceefax](https://nmsceefax.co.uk/). London is selected by default. The original ATS ROM selects and displays pages through the BBC's video hardware.

![NMS Ceefax received through ATS, with the Teletext adapter below the Tube co-processor](images/teletext.png)

*NMS Ceefax displayed by the ATS ROM. The Teletext icon sits below the co-processor icon; both are six logical pixels from the right edge. Teletext and the Tube use separate interfaces, so you can enable both.*

## Start receiving pages

1. Download [ATS-3.0-1.rom](https://raw.githubusercontent.com/stardot/beebem-windows/master/UserData/BeebFile/BBC/ATS-3.0-1.rom) and place it in `ROMS/`. No `.ssd` disc is required.
2. Enable **Peripherals → Teletext Adapter**. The emulator validates the ROM file, fits ATS into an empty bank (normally **D**) or reuses a fitted ATS ROM, and resets the BBC.
3. Type `*TELETEXT` and press Return. Preset **1** receives NMS Ceefax London.
4. Type a three-digit page number, such as **101** for news or **401** for weather. Wait for that page to come around in the broadcast cycle.

A valid `ROMS/ATS-3.0-1.rom` file is required when enabling, including when an ATS ROM is already fitted. If it is missing or invalid, the adapter remains disabled and a message explains the problem. If ATS needs a bank and none is free, the adapter stays disabled. Existing ROM and sideways RAM banks are left alone.

Disabling **Teletext Adapter** unloads fitted ATS ROMs, including ones moved to a different socket, and resets the BBC. Other fitted ROMs are preserved. The other three tuner presets are currently untuned.

Loading the ROM manually does not enable the adapter. If `*TELETEXT` reports **Bad filename**, check that **Peripherals → Teletext Adapter** is ticked and its icon is visible.

## Choose a region

A **Teletext** menu appears in the menu bar while the adapter is enabled. A checkmark shows the selected service.

![Teletext region menu over a page received by the ATS ROM](images/teletext-regions.png)

*The Teletext menu with London selected.*

Available services are **London** (default), **East**, **East Midlands**, **Northern Ireland**, **Scotland**, **South**, **South West**, **Wales**, **West**, **Worldwide**, **Yorks & Lincs**, and **National**.

Changing region retunes preset **1** without resetting the BBC or reloading ATS. Wait for the requested page to arrive in the new broadcast cycle; the old page can remain visible until then. The selection is retained when disabling and re-enabling the adapter, and is included in save states. Disabling the adapter removes the Teletext menu.

## ATS controls

These are **BBC function keys**, using your configured host-key mapping:

| Key | Action |
|---|---|
| Three number keys | Select a page |
| f0 | Index |
| f1–f4 | Follow the coloured page links |
| Shift+f1 | Select preset 1 |
| f6 | Reveal/conceal |
| f7 | Hold/release the page |
| f8 | Select a subpage |
| f9 | Leave the Teletext terminal |

See the [Advanced Teletext System user guide](https://chrisacorns.computinghistory.org.uk/docs/BBCSoft/BBCSoft_AdvTeletextUG.pdf) for saving pages, kept pages and the ROM's other commands. Telesoftware needs a feed that transmits software. The NMS feed used here supplies display pages.

## Downloads, caching and errors

The emulator downloads ready-made TTI files from the [selected NMS Ceefax feed](https://feeds.nmsni.co.uk/svn/ceefax/) and checks for updates every **five minutes**. Downloads run in the background while the BBC keeps running. Selecting a page waits for it in the broadcast cycle; it does not trigger a download.

Each service has a separate cache, such as `BBC_MODEL_B/Teletext/NmsLondon` or `BBC_MODEL_B/Teletext/NmsWorldwide`, in the platform's local application-data directory. Once downloaded, those pages remain available when the website or internet connection is unavailable.

A **Teletext feed error** message is displayed for **15 seconds** if the service cannot be reached, a request times out, an HTTP error such as 404/503 occurs, or the server returns invalid feed data. The message explains whether cached pages are available and that another attempt will be made in five minutes. Detailed errors, including the feed URL, are also written to the console. A successful refresh reports that the service is ready again.

The adapter remains connected during a network outage so cached pages can still be received. With no cache, it waits for a successful download. The emulator also reports errors reading or writing the cache.

## Hardware behaviour and limits

- The ANE01 registers occupy **&FC10–&FC13** and use the emulator's 1MHz bus access timing.
- Receive RAM contains 16 rows of 64 bytes, with row selection and an advancing byte pointer.
- Field sync, DEW, data overrun and interrupt flags follow the receive-field cycle.
- The built-in Level 1 packet encoder supplies up to 12 packet lines per 50Hz field, including Hamming-coded addresses, odd character parity, subpages and Fastext links with page CRCs.
- Each header has a 20ms erasure interval before its first data row, allowing ATS to prepare its page buffer.
- Pages repeat in a carousel; the current service takes roughly **18 seconds** per complete cycle. Subpages rotate on subsequent transmissions.

No separate VBIT2 installation is required. This models clean reception, without RF tuning drift, aerial noise or interference. Level 2.5 enhancements and a telesoftware service are not implemented. NMS Ceefax is a modern recreation, not a recording of a historical BBC broadcast.

Save-state format **39** preserves the selected region as well as the adapter, page contents, receive RAM, flags and carousel position. Format **38** saves remain readable and select London. Older formats **32–37** remain readable and load without the Teletext adapter. Debugger **Back** also restores Teletext state. Downloaded updates wait until execution resumes, so the broadcast contents stay the same while you step through code.
