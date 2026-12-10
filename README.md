# Village Health Post Guardian

**MYOSA 7.0 (IEEE APSCON 2027) project – a low-cost monitor for vaccine and medicine storage at rural health posts.**

> Status: 🚧 In development. This README will be updated as features are built and tested.

---

## The problem

Vaccines and many medicines must be stored between **2 °C and 8 °C**. If they get too warm or freeze, they can lose their effect without any visible change. Small rural health posts often deal with power cuts, old fridges and doors left open, and they usually have no way to know when storage conditions went wrong or for how long.

## Our solution

Village Health Post Guardian is a small sensor unit, built on the MYOSA platform, that sits in the vaccine fridge or cold box. It watches the storage conditions all the time and warns health workers as soon as something goes wrong, so they can act before the stock is spoiled.

## What it monitors

| What | Sensor | Why it matters |
|---|---|---|
| Storage temperature | BMP180 (+ optional DS18B20 probe) | Vaccines spoil outside 2–8 °C |
| Door open / light exposure | APDS9960 | A door left open warms the fridge quickly |
| Movement / tampering | MPU6050 | Detects the box being moved, dropped or tampered with |
| Power status | ESP32 | Power cuts are a main cause of fridge failure |

## Planned features

- [ ] Continuous temperature monitoring with safe-range alerts
- [ ] Door-open alert if the door stays open too long
- [ ] Tamper / movement alert
- [ ] Power-cut alert with battery backup
- [ ] Local alerts (buzzer, LED, OLED display)
- [ ] Remote alerts to the health worker's phone
- [ ] Timestamped data logging, with offline storage and upload when back online

## Hardware

- MYOSA kit (ESP32 motherboard, BMP180, APDS9960, MPU6050, OLED display)
- Buzzer and status LEDs
- Battery backup module
- Enclosure

## Repository structure

```
├─ README.md
├─ firmware/        # ESP32 code
├─ hardware/        # wiring diagrams, enclosure files
├─ docs/            # block diagram, test results
└─ blog/            # MYOSA blog submission (.md, images, demo video)
```

## Team

- **Ivana Anto Kallookaran** – Team Lead
- **Neeraj Subhash**

Department of Electronics and Communication Engineering, Cochin University of Science and Technology (CUSAT), Kochi, India

**Faculty mentor:** Dr. Anju Pradeep

## Acknowledgements

Built for **MYOSA 7.0**, part of IEEE APSCON 2027, with thanks to Team MYOSA Sensors and the IEEE Sensors Council.

## License

This project is licensed under the [MIT License](LICENSE).
