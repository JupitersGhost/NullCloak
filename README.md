# NullCloak

Wearable physical entropy node.

ESP32-C6 (WaveShare) + LiDAR sensor package that turns human presence, movement, and physiological signals in the immediate vicinity into cryptographic seed material.

## Concept

NullCloak sits in a pocket or on the body and continuously observes:

- Spatial movement of people nearby (LiDAR)
- Heart-rate related signals
- Local RF environment (Wi-Fi / Bluetooth RSSI and timing)
- On-device hardware RNG and timing jitter

Raw streams are conditioned on-device (SHA-512 or BLAKE3 depending on the exact build) and forwarded to a second conditioning stage (typically NullMagnet). The design rule is explicit multi-conditioning: never trust a single physical source and never stop at a single conditioning pass.

This node is part of the larger NullMagnet / GuitaRNG research line that treats ordinary human and environmental behavior as a primary entropy source rather than an afterthought.

## Status

Early prototype. Hardware path exists; firmware and integration with the main aggregation engine are under active development.

## Related

- [NullMagnet](https://github.com/JupitersGhost/NullMagnet) — primary aggregation, health testing, and PQC key generation engine
- [GuitaRNG-ESP32-S3-Edition](https://github.com/JupitersGhost/GuitaRNG-ESP32-S3-Edition) — guitar-mounted vibration and environmental harvester

## License

Apache License 2.0
