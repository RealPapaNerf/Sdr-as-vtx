# Ways to put video on the air

Research dated 2026-12-30. Tags are explained in the [README](../README.md). Ordered from most
proven to most speculative.

## 1. An analog VTX chip — the "ELRS pattern" for video

The RTC6705 takes composite video in and puts FM out at 5.8 GHz at about +13 dBm (roughly 20 mW).
A 25 mW VTX is close to a one-chip design; higher power adds an amplifier and filter. A
microcontroller only sets the channel. **[shown: OpenVTx firmware; incutec OpenVTX hardware notes,
which pair the RTC6705 with a SKY85743 amplifier]**

- Open firmware: OpenVTx (SmartAudio, Tramp, MSP).
- Catch found earlier: the chip is cheap on paper but distributor stock was zero in August 2026,
  so buying a finished VTX costs less than building one. **[shown at the time — re-check]**

This is the direct equivalent of wiring a LoRa module to a microcontroller. An earlier statement
that no such chip exists was wrong; see [CORRECTIONS.md](../CORRECTIONS.md).

## 2. A Wi-Fi chip used as designed — digital video

OpenIPC, OpenHD and similar systems send compressed video inside real Wi-Fi frames using injection
mode. The modem is not bypassed; it is used. **[shown; widely deployed]** This is the cheap,
legal-footing-friendly route to an open digital link when you own both ends.

### Why ordinary Wi-Fi video is slow, and how these systems fix it

Almost none of the delay is the radio. The modem adds on the order of a millisecond. **[inferred]**
The delay comes from waiting:

| Where the time goes | Ordinary Wi-Fi streaming | Low-latency FPV link |
|---|---|---|
| Camera | Waits for a whole frame to be read out | Same, so run the sensor fast: 120 fps halves it |
| Encoder | Buffers frames to compress better | No look-ahead; small or sliced frames |
| Radio protocol | Waits for a clear channel, waits for acknowledgements, resends lost packets | Broadcast with no pairing and no resends; forward error correction instead |
| Network stack | TCP stalls everything behind one lost packet | UDP-style: late data is dropped, not waited for |
| Player | Holds a buffer to smooth playback | No buffer; newest frame only |
| Screen | Waits for the next refresh | High-refresh screen |

Figures:

- OpenIPC's FAQ gives roughly 80–100 ms at 60 fps and recommends 120 fps capture with a 120 Hz
  screen for less. **[shown]**
- OpenIPC's low-latency page claims digital glass-to-glass from about 30 ms on supported hardware,
  and one of its builds reports as low as about 25 ms at 720p 120 fps. **[claimed by the project]**
- DJI lists about 30 ms at best for the O3 air unit. **[claimed by the maker]**
- The software analog receivers report 9–13 ms to first pixel. **[shown]**

The floor is the frame. A digital link handles whole frames (or slices): read one, compress it,
send it, show it. Analog sends each line as the camera reads it, so it never waits for a frame.
That is the real reason analog stays ahead on delay, and why high frame rates are the main lever
for digital. **[inferred]**

## 3. A real SDR — anything, on the bench

SDR + amplifier + band-pass filter is a transmitter for any waveform that fits its bandwidth.

- hacktv generates analog TV (PAL, NTSC and others, including FM modes) from a file, stream or
  test pattern and sends it from a HackRF. **[shown]**
- Whether a stock FPV goggle locks to hacktv's FM mode is **[unknown]**; FPV uses its own
  deviation and pre-emphasis conventions.
- A Pluto Plus puts out a few milliwatts, less at 5.8 GHz. **[from an earlier conversation — verify]**

Three objections were raised earlier and none is physics:

| Objection | Status |
|---|---|
| Power | Solved by an amplifier. Analog FM tolerates a saturated one. |
| Dirty output | Solved mostly by a band-pass filter. Zero-IF radios also leak their oscillator **inside** the channel, which no filter can remove; that is handled by calibration. **[inferred]** |
| Latency | Exists only if samples pass through a PC. A modulator in the SDR's FPGA removes it. **[inferred]** |

What remains is that an SDR board costs, weighs and draws far more than a VTX chip. So an SDR is
where you **develop** a waveform; the result is then ported to purpose-built hardware. That is the
normal path, not a workaround.

## 4. A Wi-Fi chip abused — the moving frontier

See the table in [docs/02](02-modems-and-doors.md). The headline results:

- **RTL8812BU:** experimental analog NTSC transmit (`wsdr_vtx`) that analog goggles lock to with
  occasional tears. **[shown per the waybeam-sdr README]**
- **MT7922:** arbitrary I/Q out at up to 7.53 MS/s. **[shown per the waybeam-sdr README]**
- **ESP32:** raw transmit path claimed by its finders, deliberately unpublished. **[claimed]**

## 5. A digital VTX made to emit analog

Every digital VTX ends in the same chain: DAC, mixer, amplifier. Its amplifier is linear, which
analog FM does not need but is not harmed by. The only missing piece is a way to feed the DAC your
own samples.

- A DJI O3 air unit runs two chips: an E3T processor for the operating system and video encoding,
  and a P1 chip that acts as the radio modem. The P1 descends from a Leadcore LTE chip.
  **[shown: fpvwiki]**
- On the original DJI system the radio runs as software, a baseband system named "SDR", on a second
  core of the P1. **[shown: wtfos wiki]**
- So analog transmit from such an air unit is the mirror image of the goggle analog-receive mods.
  **[inferred]** It would need root on the air unit and a rewritten baseband. Nobody was found
  doing it. **[unknown]**
- Practical value is low — it makes an expensive VTX do a cheap VTX's job — but it is the same
  skill an open goggle would need to talk to a DJI air unit. **[inferred]**

## What an SDR could add to analog specifically

All **[inferred]** unless marked.

- **Receive:** combine two antennas' samples instead of switching between them; hold sync through
  fades in software; notch out interference. Evidence that software receivers can beat hardware:
  one reviewer rated the DJI Goggles 3 analog mod's picture above a dedicated high-end analog
  goggle, and fpvDROID reports first-pixel latency of 9–13 ms on a phone. **[shown]**
- **Transmit:** non-standard analog when you own both ends — more lines, progressive scan, or one
  wide channel instead of two bonded standard ones.
- **Test source:** an SDR transmitter is the natural signal generator for testing any new receiver.
