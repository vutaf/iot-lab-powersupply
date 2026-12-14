# iot-lab-powersupply

**Attention:** work in progress

## 1. Anforderungen (unverändert)

HP6632B in klein

| Parameter | Anforderung |
|---|---|
| Ausgangsspannung | 0,00 bis 13,00 V |
| Ausgangsstrom | −400 mA bis +400 mA, 2 Quadranten (Source und Sink bei positiver Spannung) |
| Versorgung | +16,0 V / −3,5 V |
| Ausgangskapazität | möglichst klein, Prototyp 100 bis 470 nF (Untersuchung bis 2,2 µF) |
| Strommessung | simultan zur Spannungsmessung bis in den µA-Bereich, Feinbereich ±10 mA |
| ADC | ADS131M04, mindestens 10 kS/s |
| Regelung | vollständig analog, MCU nur für Sollwerte, Messung, Kalibrierung, Diagnose |
| Endtransistoren | MJE15032G (NPN) / MJE15033G (PNP), TO-220, isoliert am Kühlkörper |

