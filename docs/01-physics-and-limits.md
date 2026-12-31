# What physics constrains, and what it does not

Research dated 2026-12-30. Tags are explained in the [README](../README.md).

The point of this page: separate the limits no hack can move from the limits that are only
somebody's design choice.

## The laws that apply

### 1. Information costs bandwidth and signal-to-noise **[physics]**

Shannon's capacity: `C = B · log2(1 + S/N)`. To send more bits per second you need more bandwidth
`B`, a stronger signal relative to noise, or both.

- An RC link sends a few dozen bytes, tens to hundreds of times a second. A few kbit/s.
- Video is thousands of times more information per second.

So video occupies a wide channel and wants a healthy signal-to-noise ratio. Working analog
receivers capture 20–40 MS/s and filter to roughly 10–16 MHz. **[shown: C5VRX filter classes,
fpvDROID sample rates]** An ELRS LoRa channel is under 1 MHz. **[from memory — verify]**

### 2. Noise collected grows with bandwidth **[physics]**

Thermal noise power is `kTB`: about −174 dBm per Hz at room temperature.

| Channel width | Noise floor (before receiver noise figure) |
|---|---|
| 0.8 MHz | about −115 dBm |
| 20 MHz | about −101 dBm |

A 20 MHz channel hears about 14 dB more noise than a 0.8 MHz one. **[computed]**

### 3. Different signals need different margins above that noise

- LoRa spreads each bit over many chips and can be decoded **below** the noise floor. **[shown in
  the LoRa literature; from memory]**
- Analog FM video has a threshold: under roughly 10 dB carrier-to-noise the picture collapses, and
  it looks clean only well above that. **[rule of thumb — verify]**

Put 2 and 3 together and video needs very roughly 100 to 1,000 times more power arriving at the
receiver than an RC link does. **[inferred from typical sensitivity figures, from memory]** This is
why a 1 W VTX is outranged by a 100 mW RC transmitter. It explains why video is power-hungry. It
says nothing about transmitters being hard to build.

### 4. Path loss grows with frequency **[physics]**

For the same antennas, free-space loss rises with frequency squared. Relative to 5.8 GHz:
2.4 GHz gains about 7.7 dB and 1.3 GHz about 13 dB. **[computed]** Video works on all three bands.

Scale check: a 1 W transmitter at 5.8 GHz, 1 km away, with plain 0 dBi antennas, delivers about
17 picowatts. **[computed: 30 dBm − 107.7 dB]** A "VRX" has no power rating to compare with a VTX.
It emits nothing; its job is hearing something eleven orders of magnitude weaker than what left
the transmitter.

### 5. Amplifiers distort near full power **[physics / engineering]**

- **Constant-amplitude signals** (analog FM video, LoRa chirps, FSK): distortion mostly makes
  harmonics, which a filter removes. The amplifier can run flat out. Cheap and efficient.
- **OFDM signals** (DJI, Walksnail, Wi-Fi, OpenIPC): amplitude carries data and peaks sit far above
  the average, so the amplifier must be linear and run well below its rating. Clipping sprays
  energy into neighbouring channels.

So "just add an amplifier" is fully true for analog video and conditionally true for digital.

### 6. Wide signals need fast, gapless samples **[physics: sampling theorem]**

Synthesising `B` Hz of bandwidth needs at least `B` complex samples per second, delivered without a
gap. A receiver that drops samples gets a glitch it can repair. A transmitter that runs out of
samples puts the glitch on the air.

## What is not physics

| Limit | What it really is |
|---|---|
| "A Wi-Fi chip can receive raw samples but not send them" | Chip design: which debug paths the maker left in. See [docs/02](02-modems-and-doors.md). |
| "An SDR VTX is bench-only" | Cost, weight, power draw, and latency if samples pass through a PC. |
| "You can't transmit that" | Law: licence, band, certification. |
| "You can't join a DJI link" | Secrets: an unpublished waveform, encryption keys, tight timing. See [docs/04](04-open-goggles.md). |

## Compression, error correction, encryption — three different things

- **Compression** (H.264/H.265) sends fewer bits for the same picture. This is digital video's
  main advantage per MHz. Cost: encode/decode delay.
- **Error-correction coding** adds redundant bits so the receiver can undo noise. Cost: bandwidth
  or data rate. LoRa is the extreme case; video cannot afford that much redundancy.
- **Encryption** changes picture quality by nothing. It only decides who can read the bits.

Digital gives a better picture per MHz with delay and a cliff edge. Analog degrades gradually.
