# SmartGuard – Project Details

## Project Summary

SmartGuard is an educational IoT prototype for observing selected water-quality indicators. It combines an ESP32 development board with a turbidity sensor and a total dissolved solids (TDS) sensor.

The prototype was prepared and demonstrated as part of **FUSION 2026 – 24-Hours Hardware Hackathon**, conducted at **KPR Institute of Engineering and Technology** on **4–5 December 2026**. The project was presented under **Theme 1: Smart Campus and Buildings**.

## Problem Context

Water-quality monitoring can benefit from accessible sensing systems that make changes in water easier to observe. A small embedded prototype can demonstrate how sensors and a microcontroller may be combined to collect readings for further analysis.

SmartGuard explores this concept at prototype level. It is not intended to replace certified water testing or professional water-quality assessment.

## Objectives

1. Build a working prototype around an ESP32 development board.
2. Observe changes in water clarity using a turbidity sensor.
3. obtain TDS-related readings using a TDS sensor.
4. Demonstrate the role of embedded sensing in a smart-campus context.
5. Identify the calibration, validation, and reliability work needed before real-world deployment.

## System Overview

The prototype follows this high-level flow:

1. Water is presented to the sensor arrangement.
2. The turbidity and TDS sensing modules provide their respective signals/readings.
3. The ESP32 acts as the main controller for the prototype.
4. Readings can be observed during the demonstration and used as a basis for future data logging and analysis.

This is a conceptual overview only. Exact GPIO assignments, electrical connections, firmware behavior, and sampling parameters are not specified here because a verified circuit diagram and source-code listing were not included in the confirmed project material.

## Demonstration Summary

During the demonstration:
- The turbidity sensor responded to changes in the water sample's clarity.
- The TDS sensor produced readings associated with dissolved-solids content.

No verified calibration dataset, numerical performance result, laboratory comparison, or certified potability assessment is claimed in this repository.

## Intended Applications

With further development and validation, a system of this kind could be explored for:
- Educational demonstrations of IoT and environmental sensing.
- Preliminary observation of water-quality indicator trends.
- Smart-campus water-monitoring prototypes.
- Data-logging experiments for engineering coursework.

These are potential applications, not validated deployments of the current prototype.

## Constraints and Limitations

- Turbidity and TDS alone do not establish whether water is safe to drink.
- Sensor output can be affected by calibration, temperature, sample conditions, electrical noise, and sensor condition.
- Quantitative accuracy must be evaluated against suitable reference instruments.
- A short demonstration does not establish long-term reliability.
- Exact wiring and implementation details must be taken from a verified circuit diagram or firmware source before replication.

## Project Record

- **Project:** SmartGuard
- **Event:** FUSION 2026 – 24-Hours Hardware Hackathon
- **Institution:** KPR Institute of Engineering and Technology
- **Theme:** Smart Campus and Buildings
- **Event dates:** 4–5 December 2026
- **Participant:** Nivedita S
- **Class/section noted in project material:** I AM-B
