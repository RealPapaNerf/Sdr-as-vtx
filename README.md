# sdr-as-vtx

Research notes on one question: **can a software-defined radio, or the radio inside a Wi-Fi chip,
act as an FPV video transmitter — and what does that mean for an open FPV goggle?**

Research dated **2026-12-30**. This repo holds notes only. Nothing here has been built or measured
by this repo yet; every result below was measured by someone else and is linked.

Sister repo: [phone-sdr-vrx](https://github.com/RealPapaNerf/phone-sdr-vrx), the receive-only port
of an analog VRX to the Pixel 4's own Wi-Fi radio. Transmit research lives here so that repo's
"internal radio never transmits" rule stays clean.

## How to read these notes

Every claim carries a tag:

- **[physics]** — follows from a physical law or textbook result. No clever hack changes it.
- **[shown]** — someone measured or demonstrated it; source linked. "Shown" means the source says
  so, not that it was reproduced here.
- **[claimed]** — a source states it without a demonstration we could check.
- **[inferred]** — reasoning from what is shown. Treat as a guess to test.
- **[unknown]** — nobody we found has answered it.

[CORRECTIONS.md](CORRECTIONS.md) lists statements made during this research that later turned out
wrong. Read it first if you want to know how much to trust the rest.

## Short answers

- **Is a transmitter harder than a receiver?** Not in physics. An analog VTX is one of the simplest
  radios there is. **[physics]**
- **Can an SDR transmit FPV video?** Yes. SDR plus amplifier plus band-pass filter is a video
  transmitter. What makes it a bench tool is cost, weight and power draw, not possibility.
  **[shown for analog TV from a HackRF; inferred for FPV goggles locking]**
- **Why were all the DIY receivers easy and transmit hard?** Because they use Wi-Fi chips, where
  factory debug taps expose received samples, while transmit normally accepts only Wi-Fi frames.
  That is a property of the chips, not of radio. **[shown]**
- **Is that wall holding?** No. As of December 2026 there is analog NTSC out of a Realtek dongle,
  raw-sample transmit on MediaTek cards, and the ESP32 debug path's finders say it reaches the
  transmit side too. See [docs/02](docs/02-modems-and-doors.md). **[shown / claimed]**
- **What is truly hard?** Joining someone else's encrypted two-way digital link (DJI). That needs
  their waveform, their keys and their timing. See [docs/04](docs/04-open-goggles.md).

## Contents

| File | What it covers |
|---|---|
| [docs/01-physics-and-limits.md](docs/01-physics-and-limits.md) | What physics constrains, and what it does not |
| [docs/02-modems-and-doors.md](docs/02-modems-and-doors.md) | What a modem is, receive vs transmit, the per-chip table of known "doors" |
| [docs/03-transmit-routes.md](docs/03-transmit-routes.md) | The ways to get video on the air, cheapest first |
| [docs/04-open-goggles.md](docs/04-open-goggles.md) | State of open receivers per video system; waveform, keys, timing; FCC notes |
| [docs/05-open-questions.md](docs/05-open-questions.md) | Unknowns worth testing, and suggested first bench steps |
| [CORRECTIONS.md](CORRECTIONS.md) | What was said and later corrected |
| [SOURCES.md](SOURCES.md) | Every link used |

## Rules for anything built from these notes

- **Bench first, through a cable.** Transmitter into attenuators into the receiver, or into a dummy
  load. Never power a transmitter with nothing on its output.
- **Over the air needs a legal footing.** In the US that normally means an amateur licence and an
  amateur band, or certified equipment used as certified. Amateur rules also forbid encryption.
  This is a summary from memory, not legal advice — verify before transmitting.
- **Your own links only.** No receiving, decoding or interfering with anyone else's signal.
- **Not a jammer.** Several upstream authors withhold transmit code over misuse concerns. Respect
  that: nothing here is for disrupting other people's radios.
- **Licences.** These notes cite GPL projects (waybeam-sdr and kepyur are GPL-2.0 lineage; C5VRX and
  ESP-SDR are GPL-3.0). If code is ever added here, check which upstream it derives from before
  choosing a licence. No vendor firmware blobs.
