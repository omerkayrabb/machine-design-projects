# 5 MW wind turbine gearbox and brake

Team project, ME 424 Machine Design, Boğaziçi University, 2026.

![KISSsys model](img/kisssoft_model.png)

A three-stage gearbox that raises a 12 rpm rotor to a 1500 rpm generator: two planetary stages
(5 and 4 planets) followed by one helical stage, with a disc brake on the high-speed shaft.
Gears were sized by hand (Juvinall and Marshek) and then checked in KISSsoft/KISSsys (ISO 6336).

| Quantity | Result |
|---|---|
| Rated power / input torque | 5000 kW / 3979 kNm |
| Overall ratio | 124.891 (target 125, error 0.087 %) |
| Lowest hand-calculated safety factors | 1.205 pitting (target 1.2), 1.509 bending (target 1.5) |
| KISSsoft vs hand calculation | 14-35 % higher in pitting, 49-101 % higher in bending |
| Estimated total mass | about 52 t |
| Emergency stop | 29.1 MJ absorbed; 7.8 s at full brake capacity |

The gap between the two methods comes mainly from Juvinall's general load-distribution factor for
wide faces, which is more conservative than the deflection-based ISO 6336 value.

![Layout](img/layout.png)
![Safety factors](img/safety_factors.png)

**Files:** KISSsoft/KISSsys models in [`kisssoft/`](kisssoft), calculation reports in [`reports/`](reports).
The models need KISSsoft Release 2026. Shared with the agreement of the project team.
