# Aircraft flap actuator

Team project (Halil İbrahim Sayım, Ömer Kayra Bekar, Serdar Çobanoğlu), ME 324, Boğaziçi University.

![Motion study](media/motion_study.gif)

An electric linear actuator for a light-aircraft flap: a 24 V brushless motor drives a two-stage spur
gearbox and a self-locking ACME power screw. It must move a 9100 N load at 10 mm/s over 200 mm.

| Quantity | Result |
|---|---|
| Motor | 350 W, 3000 rpm |
| Gear reduction | 20:1 (4:1, then 5:1) |
| Power screw | ACME, 20 mm nominal, 4 mm lead, 150 rpm |
| Screw torque, raising / lowering | 18.69 / 6.82 Nm (self-locking) |
| Screw safety factor (von Mises) | 5.26 |
| Lowest gear safety factors | 2.44 bending, 1.52 surface fatigue |

**Hand calculation vs KISSsoft (safety factors)**

| Check | Hand | KISSsoft |
|---|---|---|
| Gear 1, bending | 9.61 | 9.50 |
| Gear 1, surface | 3.01 | 1.96 |
| Shaft 1 | 9.43 | 7.53 |
| Shaft 2 | 7.07 | 3.43 |

KISSsoft gave the lower shaft values because it models stress concentrations at grooves and keyways
in more detail.

**Files:** [final report](reports/final_report.pdf), [KISSsoft reports](reports/kisssoft_reports.pdf),
[SolidWorks CAD](cad), [KISSsoft models](kisssoft), [full motion study](media/motion_study.mp4).
