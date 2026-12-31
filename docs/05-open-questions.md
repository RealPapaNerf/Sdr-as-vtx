# Open questions and suggested first steps

Research dated 2026-12-30. Tags are explained in the [README](../README.md).

Nothing on this page is decided. The steps are suggestions in the order that costs least.

## Unknowns worth closing

| # | Question | How to close it |
|---|---|---|
| 1 | How does `wsdr_vtx` make analog video on a chip with no arbitrary-I/Q path? | Read its source and `notes/tx-feasibility.md` in waybeam-sdr. |
| 2 | Does the ESP32 debug path really accept samples for transmit, at what rate, for how long? | Not published. The finders withhold it on purpose. Treat as closed unless they release it. |
| 3 | Is MT7922's 7.53 MS/s enough for a reduced-deviation analog picture a stock receiver will show? | Simulate first: FM-modulate a test pattern at that rate, decode with kepyur's offline decoder. |
| 4 | Will an FPV goggle lock to hacktv's FM mode, or does it need FPV deviation and pre-emphasis? | Bench test through attenuators into a known receiver. |
| 5 | What are the power and unwanted emissions of any Wi-Fi-chip transmit hack? | Measure with the Pluto Plus as a receiver through a known attenuator. Every upstream project says these are unmeasured. |
| 6 | Can a Pluto Plus stream 20 MS/s to its DAC without gaps from a host, or must the modulator live in its FPGA? | Loop a pre-computed waveform from the Pluto's own memory first, then try streaming. |
| 7 | Is a DJI air unit's baseband replaceable in practice? | Reading only: wtfos docs on the P1 "SDR" baseband. No hardware work implied. |
| 8 | Is the fpvDROID fork's two-way BETAFPV P1 Air claim real? | Read that fork's code and issues. |
| 9 | Do the two-chip phone designs expose I/Q lines on the board? | Reading only: WCN399x documentation and teardowns. |

## Suggested first bench steps

All through a cable. Transmitter → attenuators → receiver, or into a dummy load.

1. **Reproduce a known result.** `wsdr_vtx` from an RTL8812BU dongle into an existing analog
   receiver (the ESP32-C5 VRX or the dongle-plus-fpvDROID receiver). Goal: see the claimed picture
   and understand the mechanism. *Stop and write down what was seen before changing anything.*
2. **Make the Pluto Plus the measuring instrument.** Capture the step-1 signal and look at its
   width, its level and what appears outside the channel.
3. **Pluto Plus as an analog source.** Generate FM video from a test pattern, looped from memory,
   into attenuators and a known receiver. Goal: a locked picture from a transmitter you fully
   control. *Stop here until there is a legal footing for anything over the air.*
4. **Only then** consider antennas, amplifiers, or non-standard signals.

## Before any of this goes over the air

- An amateur licence, an amateur band, and station identification, or certified hardware used as
  certified. **[from memory — verify the current rules]**
- A measured answer to question 5.
- No encryption on amateur bands.
- The upstream waybeam-sdr project itself notes that transmitting needs a licence in many places.

## Choosing an angle

From [docs/04](04-open-goggles.md): the open receive software is moving fast in other people's
repos. The places with less activity are **[inferred]**:

- measurements nobody has done (range, sensitivity, emissions);
- the transmit side on real SDR hardware, done cleanly and legally;
- the hardware and product layer of an open goggle.

Contributing measurements upstream is the cheapest way to test whether any of this is worth more
time.
