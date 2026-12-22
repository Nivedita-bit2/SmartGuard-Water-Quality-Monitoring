# Hardware Components

This file records the hardware components confirmed for the SmartGuard prototype. It intentionally avoids assigning unverified pin numbers or electrical ratings.

| Component | Role in the prototype | Notes |
|---|---|---|
| ESP32 development board | Main controller | Used as the prototype's controller. |
| Turbidity sensor | Detects changes associated with water clarity | Responded to water-clarity changes during the demonstration. |
| TDS sensor | Provides readings associated with total dissolved solids | TDS readings were demonstrated; calibration details are not available. |
| Jumper wires | Interconnections during prototyping | Exact wiring should be checked against the team's verified circuit. |
| USB cable and power source | Prototype power/programming connection | Confirm the actual power arrangement before reproducing the setup. |
| Breadboard / prototyping accessories | Temporary assembly | Used for the prototype assembly as documented in the project material. |

## Important Implementation Notes

- Do not infer ESP32 GPIO numbers from a photograph.
- Confirm sensor supply voltage and output range from the exact module datasheets before reconnecting hardware.
- Check whether sensor outputs are compatible with the ESP32 input limits before direct connection.
- Keep water away from the controller, USB connection, and exposed electrical contacts.
- Verify wiring with the team's original circuit diagram or source code before making changes.

## Calibration and Validation

Before using the readings quantitatively:
1. Record the sensor model and datasheet.
2. Follow the manufacturer's calibration procedure.
3. Compare readings with appropriate reference instruments or prepared reference samples.
4. Repeat measurements to estimate repeatability.
5. Document sample conditions and any temperature compensation used.

The current repository does not claim that these validation steps have already been completed.
