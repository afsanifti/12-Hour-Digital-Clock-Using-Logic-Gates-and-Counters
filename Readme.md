# 🕐 12-Hour Digital Clock — TTL Logic

A fully hardware-based 12-hour digital clock built using discrete TTL logic ICs. No microcontroller. No programmable devices. Just counters, decoders, and gates.

---

## 📷 Circuit Diagram

<!-- Replace the line below with your image once uploaded -->
![Circuit Diagram](12%20Hrs%20Ckt%20Diagram.jpg)

---

## ⚙️ Components Used

| Component | Part No. | Qty | Purpose |
|---|---|---|---|
| BCD Decade Counter | 74LS90 | 6 | Count 0–9 for each digit (HH:MM:SS) |
| BCD-to-7-Segment Decoder | 7447 | 6 | Drive the seven-segment displays |
| Timer IC | NE555 | 1 | Astable oscillator (~1 Hz clock) |
| AND Gate (2-input) | 7408 | 1 pkg | Reset logic for tens digits (mod-6) |
| AND Gate (3-input) | 4073 | 1 pkg | 12-hour rollover detection |
| Seven-Segment Display | Common Anode | 6 | Display digits HH:MM:SS |
| Resistor | 4.7 kΩ | 2 | 555 timer timing network |
| Electrolytic Capacitor | 100 µF | 1 | 555 timer timing network |

---

## 🔧 How It Works

- A **555 timer** in astable mode generates a ~1 Hz clock pulse.
- Six **74LS90** BCD counters are cascaded to count seconds, minutes, and hours.
- Six **7447** decoders convert each BCD count to drive a seven-segment display.
- **Modulo-60** counting (seconds & minutes) is achieved by resetting the tens counter at 6 using a 2-input AND gate.
- **12-hour rollover** (12 → 01) is implemented by detecting state `13` with a 3-input AND gate, which simultaneously resets both hour counters and presets the units counter to 1.


---


*DELC-2104 — Digital Electronics Laboratory*