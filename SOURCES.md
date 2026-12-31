# Sources

Everything cited in these notes, as read on 2026-12-30 (some pages were read from stored copies
days or weeks old — re-check anything that matters).

## Wi-Fi chips as software radios

- waybeam-sdr (was wifi-sdr): https://github.com/snokvist/waybeam-sdr
  - payload-shaping pull request: https://github.com/snokvist/waybeam-sdr/pull/105
- fpvDROID: https://github.com/Auburn/fpvDROID
  - fork describing a BETAFPV P1 Air link (unverified): https://github.com/apoorv1in/fpvDROID
- kepyur (decoder): https://github.com/gilankpam/kepyur
- Request for raw AR8030 captures toward a passive receiver:
  https://github.com/henkwiedig/ar8030-transport/issues/2
- C5VRX: https://github.com/Twotoz/C5VRX
  - continuous I/Q findings: https://github.com/Twotoz/C5VRX/blob/main/docs/continuous-iq-findings.md
- ESP-SDR: https://github.com/ESPARGOS/esp-sdr and https://espargos.net/espsdr/
- Sister repo with the phone-side research and the ELRS-on-Wi-Fi-chips table:
  https://github.com/RealPapaNerf/phone-sdr-vrx

## Analog transmit

- OpenVTx firmware: https://github.com/OpenVTx/OpenVTx
- incutec OpenVTX hardware notes (mirror): https://hub.allspice.io/AllSpiceMirrors/incutec-OpenVTX
- hacktv: https://github.com/fsphil/hacktv (moving to https://codeberg.org/fsphil/hacktv)
- Analog FPV signal explained with an SDR: https://pysdr.org/content/fpv_video.html
- Decoding 5 GHz NTSC with a HackRF:
  https://www.rtl-sdr.com/decoding-5ghz-ntsc-video-from-drones-with-a-hackrf-dragonos-and-sigdigger/

## Wi-Fi video and latency

- OpenIPC low-latency page: https://openipc.org/low-latency
- OpenIPC FAQ (latency at 60 fps): https://docs.openipc.org/resources/faq/
- APFPV notes (about 25 ms at 720p 120 fps): https://docs.openipc.org/use-cases/fpv/apfpv/gregs_apfpv/
- DJI O3 air unit product page: https://store.dji.com/product/dji-o3-air-unit

## DJI

- O3 air unit chips: https://fpvwiki.co.uk/dji-o3-air-unit
- P1 / S1 / S2 chipset history: https://fpvwiki.co.uk/dji-ocusync-p1-soc
- Goggles 2: https://fpvwiki.co.uk/dji-goggles-2
- wtfos wiki (baseband "SDR" on the P1):
  https://github.com/fpv-wtf/wtfos/wiki/Activating-the-DJI-FPV-Combo
- DroneID paper (NDSS 2023): https://www.ndss-symposium.org/wp-content/uploads/2023-217-paper.pdf
- DroneID receiver code: https://github.com/RUB-SysSec/DroneSecurity
- DroneID signal notes: https://github.com/proto17/dji_droneid/wiki
- DJI security white paper: https://www.dji.com/trust-center/resource/white-paper
- O4 air unit specifications: https://www.dji.com/support/product/o4-air-unit

## Goggle analog mods

- Visor news and review: https://oscarliang.com/dji-goggles-3-visor-analog-hack/ and
  https://oscarliang.com/dji-goggles-3-visor-analog-review/
- TinkerGlass review:
  https://www.firstquadcopter.com/reviews/analog-fpv-on-dji-goggles-3-tinkerglass-review/
- Visor vs TinkerGlass:
  https://dronexl.co/2026/12/25/bardwell-visor-vs-tinkerglass-dji-goggles-3-analog-shootout/

## Artosyn-based systems

- AR8030 across brands: https://blog.unmanned.tech/artisan-ar-8030-fpv-drone-market-shift/
- Caddx Ascent VRX: https://www.caddxfpv.com/products/walksnail-ascent-fpv-vrx
- BetaFPV P1 HD VRX (ArtLynk): https://betafpv.com/collections/fpv-gear/products/p1-hd-vrx-nano

## Rules

- 47 CFR 2.944 (software defined radios): https://www.law.cornell.edu/cfr/text/47/2.944
- 47 CFR 2.1043 (changes in certificated equipment):
  https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-2/subpart-J/subject-group-ECFR55475dd0ca1a058/section-2.1043

## The video that started it

- Mads Tech, "Is The Future For FPV Open FPV Goggles ?" (YouTube; read from a transcript).
