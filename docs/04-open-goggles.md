# Open goggles: what each video system would take

Research dated 2026-12-30. Tags are explained in the [README](../README.md).

## Where the question came from

A Mads Tech video, "Is The Future For FPV Open FPV Goggles ?", argued that AI-assisted reverse
engineering has opened a gap for a goggle with a powerful enough software radio to receive several
video systems, and that Caddx or HDZero could fill it. Its hardware discussion compared the
Artosyn AR8030 against Analog Devices transceivers (AD9361, AD9371, ADRV9009).

Notes on that video, read as an editor:

- Choosing the transceiver chip is the easy part. The modem, the keys and the two-way link decide
  whether a goggle ever decodes DJI. **[inferred]**
- Its aside that AES-256 is not secure is wrong. Nobody breaks the cipher; systems fail through key
  handling. **[well established]**
- "60 megabits" should read 60 MHz, and fitting a 60 MHz channel into the AD9361's 56 MHz was a
  guess the video did not test.
- The transcript's "Artisan AT30" is the Artosyn AR8030.
- Its point that DJI is the platform most likely to be locked down stands. **[inferred]**

## State of open receivers, per system

| System | Link type | Open reception today | What is missing |
|---|---|---|---|
| **Analog** | One-way, unencrypted | **[shown]** in software on: DJI Goggles 3 (Visor, TinkerGlass; one firmware version only), an RTL8812BU dongle on a phone (fpvDROID, kepyur), an ESP32-C5 (C5VRX), a phone's internal radio (mi9-wifi-fpv) | Nothing fundamental. Range and sensitivity are thinly measured. |
| **HDZero** | One-way **[inferred from a passive dongle decoding it]** | **[shown]** fpvDROID decodes HDZero with OSD, up to 90 fps or 1080p, on an RTL8812BU, using kepyur's decoder. Tried on one phone with a real VTX; needs a fast phone | Wider testing. |
| **Artosyn AR8030 family** (Caddx Ascent, BetaFPV ArtLynk) | Two-way | The same chip is in several brands' gear, yet Caddx lists its Ascent VRX as working only with Ascent air units. **[shown]** The wifi-sdr author is collecting raw captures toward a passive receiver. **[shown as an effort]** One fpvDROID fork's README describes watching a BETAFPV P1 Air with no goggles, the adapter also sending the replies. **[claimed — not verified]** | Interoperability is a vendor decision, not a silicon one. |
| **DJI** | Two-way, encrypted | The ID beacon has been decoded publicly. **[shown]** No published recipe for the video stream was found. **[unknown]** | Waveform, keys, timing — see below. |

Takeaway: the software side of an open goggle is being built in public, quickly. What does not
exist is the **hardware and product**: a wearable with the right radio, screens, and a legal route
to market. **[inferred]**

## Waveform, keys, timing

### Waveform — the recipe that turns bits into radio

For DJI's ID beacon the recipe is public: an LTE-like OFDM signal about 15.36 MHz wide at the
sample level, 601 carriers spaced 15 kHz apart, Zadoff-Chu sync symbols, QPSK. **[shown: NDSS 2023
paper and slides; proto17/dji_droneid]** The researchers reverse-engineered DJI firmware first,
then decoded it with inexpensive SDR hardware. **[shown]**

That is the beacon. The video stream adds adaptive modulation, several channel widths (O4 lists
10, 20, 40 and 60 MHz) and two antennas each way. **[shown: DJI specs]** Its recipe is not
published as far as we found. **[unknown]**

### Keys

After demodulating you hold encrypted bytes. The key is agreed when goggles and air unit are
bound, and lives in the devices. DJI's security white paper describes keys handled in a trusted
execution environment on its drones. **[shown for drones; inferred for FPV gear]** The video
predicted the next air unit would lean harder on a security enclave. **[claimed; not confirmed]**

Defeating encryption in a shipped product may also raise anti-circumvention law. That is a
question for a lawyer before money is spent. **[not legal advice]**

### Timing

The link is two-way. Both ends share one channel by taking turns in millisecond slots; the air
unit adapts to reports coming back from the goggles. **[from memory of LTE-style TDD — verify for
DJI]** Replies must arrive inside their slot, which means the logic runs in a chip or FPGA, not a
PC. A passive listener avoids this, which is why beacons and one-way systems fall first.

One asymmetry worth remembering: **you can record a signal you do not understand and study it
later. You cannot transmit one.**

## FCC notes

Not legal advice; read the rules themselves.

- 47 CFR 2.944: a manufacturer must make sure only approved software that controls the radio's
  frequency, power and modulation can be loaded. **[shown]**
- 47 CFR 2.1043: software changes that do not affect radio emissions need no new filing and may be
  made by other parties. Changes to frequency range, modulation type or maximum power on a
  software-defined radio are a "Class III permissive change" needing approval. **[shown]**

What follows **[inferred]**:

- A new **receive** decoder does not change emissions. The receive side of a goggle can be open.
- The **transmit** core is what must be locked and certified.
- Analog and HDZero reception need no transmitter in the goggle at all. Two-way systems do.
- So a workable architecture is: open receive software, small locked transmit core.

## Assumptions to test before betting on a product

1. A software analog receiver can match a good hardware one on range, not just picture.
   **[partly shown; range unmeasured]**
2. HDZero decoding holds up across VTX models and weak signal. **[thinly shown]**
3. A single affordable radio can cover every system's bandwidth and both directions. **[unknown]**
4. Vendors (HDZero, Artosyn licensees) would rather cooperate than lock. **[unknown]**
5. DJI stays out of reach, and a goggle without DJI is still worth buying. **[unknown — a market
   question, not an engineering one]**
