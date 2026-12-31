# Modems, and the doors around them

Research dated 2026-12-30. Tags are explained in the [README](../README.md).

## What a modem is

A Wi-Fi chip is two things on one piece of silicon:

- a **radio**: amplifiers, mixers, an oscillator, and converters (ADC on receive, DAC on transmit);
- a **modem**: fixed digital logic that turns bytes into samples and samples back into bytes.

On transmit the modem is a pipeline: bytes are scrambled, error-coded, spread across a set of
carriers, turned into time samples, and stamped with a preamble. Software hands in bytes and a few
settings (rate, channel, power). It never touches the samples.

### What the modem constrains

| | Constraint |
|---|---|
| **Shape** | Only Wi-Fi symbols: about 4 µs each, fixed carrier spacing, pilots, a fixed preamble on every packet. **[from the 802.11 standard, from memory]** |
| **Timing** | Bursts with gaps. Never a continuous stream. |
| **Place** | Fixed channel centres and widths. |
| **Control** | The bytes-to-waveform mapping is scrambled and coded, so choosing bytes does not directly choose the waveform. |

Analogy: a printer with one built-in font. You send letters. It will not draw a photo unless it
has a service mode that takes raw dots, or you arrange letters cleverly into a picture.

## Receive vs transmit

### Hardware: nearly mirror images

```
receive:   antenna → low-noise amp → mixer → ADC → samples → [modem] → bytes
transmit:  bytes → [modem] → samples → DAC → mixer → power amp → antenna
```

Both chains exist in every Wi-Fi chip and share one antenna and one oscillator. The difference
that matters is plumbing around the converters: on most chips the ADC output has a tap to memory
or pins, while the DAC input is fed only by the modem.

Why taps exist: the makers need to see what the radio heard, for calibration and test. ESP-SDR's
authors assume Espressif kept the path for modem debugging such as wafer test. **[claimed as their
assumption]** Qualcomm's capture block is used by firmware for calibration captures. **[shown, per
mi9-wifi-fpv via phone-sdr-vrx docs/02]**

### Software: tolerant vs unforgiving

- **Receive** is "copy samples to memory", then process at leisure. Lost samples hurt only you and
  can be repaired.
- **Transmit** must deliver every sample on time, and nobody downstream cleans up a dirty signal.
- **Signed firmware** on phone chips means a door cannot be added, only found. **[shown for
  Qualcomm, per phone-sdr-vrx docs/02]**

## How the ESP32-C5 receiver got past the modem

Two different receive doors have been found on ESP32-family chips.

1. **The diagnostic bus (C5VRX).** The chip has an internal bus of modem diagnostic signals,
   MODEM_DIAG. Among them are a few bits of the ADC's I and Q samples. C5VRX routes four bits of
   each to a parallel-input peripheral at 40 MS/s, straight into a DMA ring. A second peripheral,
   the BitScrambler, does the FM demodulation, and a parallel output drives a six-resistor DAC
   that makes composite video. The CPU is never in the sample path. **[shown: C5VRX README and
   docs/continuous-iq-findings.md]**
2. **The sample-dump engine (ESP-SDR).** Debug registers tell the modem to write raw I/Q words
   into SRAM the firmware has reserved: 10-bit I and Q, up to 80 MS/s. On most chips this is short
   snapshots, because getting data off the chip is the bottleneck. **[shown: espargos.net/espsdr]**

Neither goes "through" or "around" the modem. Both listen on a wire beside it.

## Why not the same path for transmit?

- The **diagnostic bus** is an observation bus. It carries signals out. There is no reason to
  expect it to accept samples. **[inferred]**
- The **sample-dump path** is different: its finders draw it connecting to the DAC as well as the
  ADC and say transmission is possible, even phase-coherent on their array. They have chosen not
  to publish a transmitter, citing misuse such as jamming. **[claimed; no demonstration, rates or
  limits published]**
- So on ESP32 the honest status is: **a raw transmit path probably exists and is unpublished.**
  **[claimed / unknown]**
- If it works like the receive side, it plays from a small SRAM buffer. Sixteen thousand samples
  is under a millisecond at 20 MS/s, so continuous video would need the buffer refilled in real
  time without the CPU, the way C5VRX does receive. Whether the DAC side can be fed by a streaming
  peripheral is **[unknown]**. This paragraph is **[inferred]**.

## Could you rewire a board to bypass the modem, or remove it?

- **On a single-chip Wi-Fi part: no.** Modem, converters and radio are on one die. The "wire"
  between modem and DAC is inside the silicon. The only rerouting available is whatever the maker
  made switchable by register — which is exactly what the debug paths above are. **[physics of the
  package / inferred]**
- **On two-chip designs the wire does exist on the board.** Some systems split the modem and the
  radio into separate chips with I/Q lines between them. Snapdragon phones with a WCN399x
  companion radio are built this way as far as we know. **[from memory — verify]** Tapping those
  lines means hair-thin matched traces under shields, and you would also have to run the radio
  chip's tuning and gain yourself. Possible in principle, impractical. **[inferred]**
- **"A board with the modem removed" is a thing you can buy.** That is what an SDR is: a radio
  transceiver chip (AD9361/AD9363 class) with its sample pins exposed and an FPGA or computer as
  the modem. The Pluto Plus is one. For a purpose-built product, this is the real answer: choose
  parts whose sample interface is exposed, rather than fighting a part that hides it.

## The table of known transmit doors (December 2026)

| Hardware | Receive door | Transmit door | Limits | Source |
|---|---|---|---|---|
| LoRa/ELRS radio chip | Bytes only | Bytes only | The chip builds the waveform; fine for RC, far too little data for video | — |
| RTC6705 (analog VTX chip) | — | Composite video in, 5.8 GHz FM out, about +13 dBm | Analog only; add an amplifier for more power. Open firmware exists (OpenVTx) | OpenVTx; incutec OpenVTX hardware notes |
| ESP32 family | Raw I/Q via sample-dump (ESP-SDR); ADC bits via MODEM_DIAG (C5VRX) | Test tone stepped about 40,000 times a second; ELRS-class signals shown. Raw path claimed, unpublished | Tone stepping is roughly 100× too slow for standard video **[shown per earlier research on ChiplessLRS — re-verify the rate]** | C5VRX; ESP-SDR; phone-sdr-vrx docs/06 |
| RTL8812BU (USB dongle) | Raw I/Q, up to 40 MS/s continuous | No arbitrary-I/Q path. Wi-Fi payload shaping: a few MHz wide, up to ~3.4 ms (calculated; 0.44 ms tried). An experimental tool, `wsdr_vtx`, sends NTSC that analog goggles lock to with occasional tears, up to 30 frames/s | How `wsdr_vtx` works: **[unknown to us — read the source]**. Power and emissions unmeasured | waybeam-sdr README, PR #105 |
| MT7922 (PCIe card) | Raw I/Q | **Arbitrary I/Q**, continuous or bursts, 50 kS/s to 5.85 MS/s, 7.53 MS/s with the bus overclocked | Allowed centres include 5745–5825 MHz; low power; "for approved tests". Narrower than a standard analog channel **[inferred]** | waybeam-sdr README |
| MT7921 (PCIe card) | Raw I/Q | Arbitrary I/Q to 3.95 MS/s, 5.85 MS/s fast mode | Fewer frequencies | waybeam-sdr README |
| CYW43439 | 5 MS/s gapless I/Q | ELRS at 50 Hz shown | Microwatts | phone-sdr-vrx docs/06 (not re-checked here) |
| Qualcomm WCN3990/3998 (phones) | Raw I/Q via firmware capture block | Nothing found | Signed firmware | phone-sdr-vrx |
| DJI P1 modem (original system, O3, Goggles 2) | Baseband is software ("SDR") on a second core | Same software baseband, so in principle arbitrary | Needs root and a rewritten baseband. Nobody found doing it on an air unit **[unknown]** | wtfos wiki; fpvwiki |
| HackRF + hacktv | Full SDR | Analog TV including FM modes, from a file or stream | Whether FPV goggles lock to its FM mode: **[unknown]** | hacktv |
| Pluto Plus (AD9363 + FPGA) | Full SDR | Full SDR, a few milliwatts | Needs amplifier and band-pass filter; host streaming rate limits bandwidth unless the modulator runs in the FPGA **[inferred]** | — |

Reading the table as an editor: every transmit result needed one of three things — a **sample
player**, a **tone generator software can step**, or **payload shaping**. The interesting column
moves fast; re-check dates before relying on a row.

Note: the Wi-Fi centre frequencies 5745, 5765, 5785, 5805 and 5825 MHz are the same numbers as
FPV band A channels A7 to A3. **[from memory — verify against a channel chart]**
