# SmartGuard – IoT-Based Water Quality Monitoring

**FUSION 2026 | 24-Hours Hardware Hackathon**  
**KPR Institute of Engineering and Technology**  
**Theme:** Smart Campus and Buildings  
**Event dates:** 4–5 December 2026

## Project Overview

SmartGuard is an educational IoT prototype that explores water-quality monitoring using an ESP32 development board, a turbidity sensor, and a total dissolved solids (TDS) sensor.

The project was demonstrated at FUSION 2026. During the demonstration, the turbidity sensor responded to changes in water clarity, while the TDS sensor provided readings associated with dissolved-solids content.

## Prototype Photograph

![SmartGuard prototype setup](photos/smartguard-prototype.jpg)

*Prototype setup photograph. The embedded GPS map, precise location, and capture-time overlay from the source photograph have been cropped out before publication.*

## System at a Glance

| Component | Purpose |
|---|---|
| ESP32 development board | Main controller |
| Turbidity sensor | Detects changes associated with water clarity |
| TDS sensor | Provides readings associated with total dissolved solids |

The exact pin mapping, electrical connections, and firmware implementation are intentionally not stated here because a verified circuit diagram and source-code listing have not been added to the repository.

## Repository Guide

- [Project details](docs/PROJECT_DETAILS.md) – background, objectives, system overview, and constraints.
- [Hardware components](hardware/COMPONENTS.md) – component roles and implementation notes.
- [Demonstration and limitations](docs/DEMO_AND_LIMITATIONS.md) – what was demonstrated and what is not claimed.
- [Future enhancements](docs/FUTURE_ENHANCEMENTS.md) – proposed next steps.
- [Photos](photos/README.md) – project photo and guidance for adding additional event photographs.

## Current Prototype Status

<details>
<summary>Confirmed demonstration observations</summary>

- The turbidity sensor responded to changes in water clarity.
- The TDS sensor produced dissolved-solids-related readings.

</details>

This repository documents a prototype demonstration. It does not claim certified drinking-water testing, validated laboratory accuracy, or continuous field deployment.

## Important Limitations

- Turbidity and TDS readings alone cannot establish whether water is safe to drink.
- Quantitative use requires calibration and validation against suitable reference instruments.
- Sensor outputs may be affected by sample conditions, temperature, module variation, and electrical noise.
- The current prototype should not be treated as a certified water-safety device.

## Future Work

The proposed development path includes sensor calibration, repeatability testing, timestamped data logging, a monitoring dashboard, and improved enclosure and electrical protection. These are future enhancements, not completed features.

## Event and Author

**Event:** FUSION 2026 – 24-Hours Hardware Hackathon  
**Institution:** KPR Institute of Engineering and Technology  
**Theme:** Smart Campus and Buildings  
**Participant:** Nivedita S  
**Class/section in project material:** I AM-B

---

*Prepared as a portfolio record of the SmartGuard prototype demonstrated at FUSION 2026.*
