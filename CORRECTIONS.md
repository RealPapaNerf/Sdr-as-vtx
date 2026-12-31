# Corrections log

Statements made while this research was being done (in conversations with an AI assistant, and in
the source video) that later turned out wrong or too strong. Kept on purpose: it shows which kinds
of claim deserve a second look.

| # | What was said | What turned out to be true | How it was caught |
|---|---|---|---|
| 1 | The "microcontroller + radio chip" pattern does not map to analog video, because there is no commodity analog video transmitter chip. | The RTC6705 is exactly that chip, and open firmware (OpenVTx) exists for boards built on it. | A later search on DIY VTX parts. |
| 2 | An SDR can be a VTX "on the bench only". | The three objections — power, dirty output, latency — are cost and engineering, not possibility. | Being pushed on each objection in turn. |
| 3 | The only known transmit door on a Wi-Fi chip is the ESP32 test tone at about 40 kHz. | MediaTek MT7922 cards transmit arbitrary I/Q at up to 7.53 MS/s; an RTL8812BU sends experimental NTSC. | Following the fpvDROID link to the library underneath it. |
| 4 | Crafting Wi-Fi packet payloads to imitate FM video probably fails because of symbol structure and packet gaps. | Payload shaping is implemented on the RTL8812BU (a few MHz wide, millisecond bursts), and an experimental video tool reports goggles locking. | Same search as 3. The guess had been flagged as a guess. |
| 5 | fpvDROID cannot decode digital systems. | That came from a stale stored copy of its page. It decodes HDZero with OSD. | The sister repo's prior-art notes disagreed; a fresh search confirmed them. |
| 6 | On the ESP32-C5, the receive tap "can be read but not written", so nothing similar exists for transmit. | True of the MODEM_DIAG bus C5VRX uses. But the ESP-SDR authors say their debug path reaches the DAC and that transmission is possible; they withhold the implementation. | Reading the ESP-SDR project page after making the claim. |
| 7 | (Source video) AES-256 is not secure these days. | The cipher is not broken. Real systems fail through key handling. | General knowledge. |
| 8 | An "open transmitter" is much harder to certify. | Too broad. The FCC rules lock software that controls frequency, power and modulation; receive-side software is not affected. | Reading 47 CFR 2.944 and 2.1043. |

## Patterns

- **"Nobody has done X" goes stale in weeks here.** Items 3, 4 and 5 were all overturned by work
  less than a month old. Re-search before repeating any such claim.
- **Stored copies of web pages can be weeks old.** Item 5.
- **A limit stated without a tag is usually an inference.** Items 1, 2 and 6 were design or cost
  limits described as if they were hard limits.
