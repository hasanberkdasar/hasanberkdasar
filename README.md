<div align="center">

# Hi, I'm Hasan Berk Daşar 👋

**Electrical & Electronics Engineering Student · Power Electronics & PCB Design** · *Türkiye*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-hasanberkdasar-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hasanberkdasar/)
[![Email](https://img.shields.io/badge/Email-hasanberk0111%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hasanberk0111@gmail.com)
[![Altium Certified](https://img.shields.io/badge/Altium%20Education-Basic%20PCB%20Design-A5915F?style=flat-square&logo=altiumdesigner&logoColor=white)](https://www.credly.com/badges/91c01893-6aa2-4980-8b0d-cba4a66b9918/public_url)

[![Altium Designer 26](https://img.shields.io/badge/Altium%20Designer%2026-A5915F?style=flat-square&logo=altiumdesigner&logoColor=white)](https://github.com/hasanberkdasar/XL4015-Buck-Converter)
[![KiCad 10](https://img.shields.io/badge/KiCad%2010-314CB0?style=flat-square&logo=kicad&logoColor=white)](#engineering-toolkit)
[![MATLAB / Simulink](https://img.shields.io/badge/MATLAB%20%2F%20Simulink-0076A8?style=flat-square)](https://github.com/hasanberkdasar/XL4015-Buck-Converter/tree/main/simulation/simulink)
[![LTspice](https://img.shields.io/badge/LTspice-6E40C9?style=flat-square)](https://github.com/hasanberkdasar/XL4015-Buck-Converter/tree/main/simulation/ltspice)
[![C / C++](https://img.shields.io/badge/C%20%2F%20C%2B%2B-00599C?style=flat-square&logo=c&logoColor=white)](#engineering-toolkit)
[![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)](#engineering-toolkit)
[![ESP32-S3](https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white)](#engineering-toolkit)
[![EPLAN](https://img.shields.io/badge/EPLAN-E2001A?style=flat-square)](#engineering-toolkit)
[![AutoCAD](https://img.shields.io/badge/AutoCAD-E51050?style=flat-square&logo=autodesk&logoColor=white)](#engineering-toolkit)
[![JLCPCB DFM](https://img.shields.io/badge/JLCPCB%202%20oz%20DFM-007EC6?style=flat-square)](https://github.com/hasanberkdasar/XL4015-Buck-Converter/tree/main/manufacturing/jlcpcb)

</div>

---

## About Me

- **Focus:** Power electronics hardware design, DC-DC switching converters, battery charging systems, and embedded hardware interfaces.
- **PCB Workflow:** Designing manufacturable **2 oz copper** boards in **Altium Designer 26** with multi-layer input/output protection, Kelvin sensing, and **0 ERC / 0 DRC** sign-off.
- **Verification:** Validating switching dynamics, closed-loop stability, ripple, worst-case thermal/surge stress, and Monte Carlo tolerances in **MATLAB / Simulink** and **LTspice** prior to fabrication.

---

## Featured Hardware Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/hasanberkdasar/XL4015-Buck-Converter">XL4015E1 USB-A Buck Converter (Rev 2.0)</a></h3>
      <p align="center">
        <a href="https://github.com/hasanberkdasar/XL4015-Buck-Converter">
          <img src="assets/xl4015_buck_hero.jpg" alt="XL4015E1 Buck Converter Rev 2.0 3D PCB" width="100%" />
        </a>
      </p>
      <ul>
        <li><strong>Power Stage:</strong> <code>8–30 V DC → 5.00 V / 3 A</code> (<code>180 kHz</code>), USB BC1.2 DCP</li>
        <li><strong>Protection (6-Layer):</strong> <code>4 A</code> SMD fuse, <code>AOD409</code> RPP, <code>30 V</code> &amp; <code>5 V</code> TVS, <code>B560C</code> Schottky, <code>USBLC6-2SC6</code> ESD</li>
        <li><strong>PCB &amp; DFM:</strong> <code>75 × 35 mm</code>, 2-layer <strong>2 oz Cu</strong>, solid bottom <code>GND</code> + 28× stitching vias, <strong>0 ERC / 0 DRC</strong>, JLCPCB Gerber + BOM + CPL</li>
        <li><strong>Verified (Simulink + LTspice):</strong> <code>4.9997 V</code> steady-state, <code>9.62 mV</code> p-p ripple, <code>-40..+85 °C</code> &amp; <code>+42 V</code> surge worst-case + 100-run Monte Carlo</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/hasanberkdasar/smart-battery-charger">Smart Battery Charger (Rev 2.1)</a></h3>
      <p align="center">
        <a href="https://github.com/hasanberkdasar/smart-battery-charger">
          <img src="https://raw.githubusercontent.com/hasanberkdasar/smart-battery-charger/main/docs/images/pcb_v2_hero_3d.jpg" alt="Smart Battery Charger Rev 2.1 3D PCB" width="100%" />
        </a>
      </p>
      <ul>
        <li><strong>Power Stage:</strong> <code>15–24 V DC → 3.0–14.8 V / 3 A</code> (<code>80 kHz</code> PWM) for <code>1S–3S Li-ion/LiFePO4</code> &amp; <code>12 V SLA</code></li>
        <li><strong>Architecture:</strong> 6-block Altium schematic (<strong>0 ERC</strong>), non-saturating <code>BC817/BC807</code> push-pull gate driver, <code>40 V → 3.3 V</code> LDO</li>
        <li><strong>Precision &amp; Safety:</strong> 7-layer bidirectional protection (incl. reverse-battery <code>AOD409 + 4 A fuse</code>), high-side <code>INA180A2</code> (<code>1.00 V/A</code>), <code>BAT54S</code> clamps, shrouded JST-XH MCU &amp; NTC headers</li>
        <li><strong>PCB &amp; Verified:</strong> <code>95 × 55 mm</code>, 2-layer <strong>2 oz Cu</strong>, Kelvin sense, unbroken bottom <code>GND</code>, <strong>0 ERC / 0 DRC</strong>, Simulink CC/CV + LTspice + STM32 C99 (<code>27/27</code> tests)</li>
      </ul>
    </td>
  </tr>
</table>

---

## Upcoming Hardware (PCB Layout In Progress)

- **ESP32-S3 Smartwatch PCB** — Compact wearable hardware integrating `ESP32-S3-MINI-1`, `BQ25185` Li-ion charger, `MAX17048` fuel gauge, `MAXM86161` optical PPG heart-rate sensor, `TMP117` high-accuracy temperature sensor, `DRV2605L` haptic driver, and `TPS63802` buck-boost regulator *(schematic complete, PCB layout underway)*.
- **Industrial RS-485 & ESP32 Embedded Hardware** — Protected fieldbus transceiver and wireless embedded boards *(schematics complete, PCB layouts underway)*.

---

## Certifications

- **Altium Education — Basic Printed Circuit Board Design** (`Altium Designer` & `Altium 365`) · *Dec 2026* · Unique ID: `3266ofcovc` · [**Verify on Credly ↗**](https://www.credly.com/badges/91c01893-6aa2-4980-8b0d-cba4a66b9918/public_url)

---

## Engineering Toolkit

| Domain | Tools & Technologies |
| --- | --- |
| **PCB & Electrical CAD** | Altium Designer 26, Altium 365, KiCad 10, EPLAN, AutoCAD |
| **Simulation & Verification** | MATLAB & Simulink (`ode23t` switching models, PID / CC-CV loop tuning), LTspice (worst-case thermal/surge & Monte Carlo) |
| **Embedded & Fieldbus** | C / C++, STM32, ESP32-S3, CAN-FD, RS-485, ADC / PWM power-stage control |
| **Manufacturing & DFM** | JLCPCB 2 oz Cu DFM, Gerber / BOM / CPL generation, ERC / DRC sign-off |

---

## Design Philosophy

1. **Protection-First Power Stages:** Every power rail starts with overcurrent fusing, low-loss MOSFET reverse-polarity blocking, and TVS transient suppression before reaching active silicon.
2. **Layout Drives Performance:** Broad `2 oz` copper pours, bounded high-$dv/dt$ switching islands, uninterrupted ground return planes, and isolated Kelvin sense routing.
3. **Simulate Before Fabrication:** Closing the control loop in MATLAB/Simulink and running LTspice worst-case / Monte Carlo sweeps to verify startup overshoot, load-step recovery, ripple, and thermal/surge margins prior to PCB release.
4. **Reproducible Documentation:** Full schematics, verified MPN/LCSC BOMs, DRC reports, and self-contained simulation scripts in every repository.
