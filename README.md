<h1 align="center">Heart-Chaser</h1>
<p align="center">A LED Heart Chaser.</p>

<p align="center">
<img width="500" height="400" alt="Screenshot 2026-12-20 225157" src="https://github.com/user-attachments/assets/09b78e24-c83f-4c9e-8aeb-f7a4ac7c8c0c" />
<img width="500" height="400" alt="Screenshot 2026-12-20 225234" src="https://github.com/user-attachments/assets/65e32a92-65aa-4704-be59-9e2aaad7c977" />


</p>
 
 ---

 # 1. Overview

Heart-Chaser is a custom made LED chaser circuit built around a heart-shaped PCB, which i built out of fun. Without the use of microcontroller to control the LEDs, the it uses a combination of a 555 Timer IC and two CD4017 decade counters to generate sequential lighting patterns!!

## Features
- **NE555 Timer** – Generates clock pulses to control the LED sequencing speed.
- **CD4017 Decade Counters** – Handles the sequential LED control across two banks.
- **20 LEDs** – Arranged around the perimeter of a custom heart-shaped PCB.
- **Speed Control** – A potentiometer allows adjustment of the clock frequency.
- **Custom PCB Shape** – Designed with a heart-shaped board outline instead of a conventional rectangular PCB.
- **No Microcontroller** – Entirely based on timer and counter ICs.
- **Power Input** – External 5V DC supply.

## What it is 
This is a small electronics project that i made for fun and it shows sequential LED patterns can be generated without the use of any MCU & programming.

## Why I Made This Project
I wanted something fun that has LED's something that is plug and play stuff. Instead of using breadboard i decided to build an PCB so that i don't have to remove all the components and hang on as a keychain on my backpack and showcase it to other's.

## How To Use
- **Connect:** Plug the power connectors to the input pins on the board.
- **Power:** And yeah with an external 5V supply which will power the circuit (Don't exceed the battery voltage above 5V, unless the magic smoke will come out ).
- **Lesss Goo** You got your Board illuminated!
- **Speed Adjustment:** Also there's an potentiometer that changes the oscillator frequency, controlling the chasing speed. It is fun give it a try for sure.

---

# 2. Layouts

## Schematics
<img width="1262" height="832" alt="Screenshot 2026-12-21 003637" src="https://github.com/user-attachments/assets/41044812-a7d5-41b5-8352-01471c77a413" />


## PCB
<p align="center">
<img width="800" height="700" alt="Screenshot 2026-12-20 222700" src="https://github.com/user-attachments/assets/4177779c-d309-463c-9d14-9dda28c39617" />
</p>

---

# 3. BOM (Bill Of Materials)

| Item | Description | Quantity | Total Price (USD) | URL |
|------|------------|----------|-------------------|-----|
| NE555P | timer IC | 1 | $0.74 | https://www.digikey.in/en/products/detail/texas-instruments/NE555P/277057?s=N4IgTCBcDaIHIFECsKAKIC6BfIA |
| CD4017 | decade Counter IC | 2 | $2.78 | https://www.digikey.in/en/products/detail/texas-instruments/CD4017BE/67253 |
| LED | red LEDs | 20 | $3.12 | https://www.digikey.in/en/products/detail/cree-led/C5SMF-RJF-CT0W0BB1/4793808?s=N4IgjCBcpgTAnBaIDGUBmBDANgZwKYA0IAbgHZQAuATgK5EgD2UA2iLACwAcA7DwKwgAusQAOlKCADKNAJZkA5iAC%2BqoA |
| 50kΩ Potentiometer | potentiometer | 1 | $1.95 | https://www.digikey.in/en/products/detail/adafruit-industries-llc/5278/15928619?gclsrc=aw.ds&gad_source=1&gad_campaignid=23301206764&gbraid=0AAAAADrbLlhiaPJT7R5Vq6yLbGjkiJsZ6&gclid=Cj0KCQiAlp7ZBhCRARIsANkTOwIJGMXzCbjPPQCmX4XrflXvMohA99dDG3nfvmGpvVHgBY59q_Dh_rQaAqL0EALw_wcB |
| 1kΩ Resistor | resistor | 1 | $0.10 | https://www.digikey.in/en/products/detail/stackpole-electronics-inc/CF14JT1K00/1741314?s=N4IgjCBcoEwAwA4CsVQGMoDMCGAbAzgKYA0IAbgHZQAuATgK4kgD2UA2uAAQDWA8gBYBbfCAC6pAA7UoIAKoUAltV6YAsoWz56tQiAC%2BBoA |
| 470Ω Resistors | led resistor | 2 | $6.04 | https://www.digikey.in/en/products/detail/ohmite/OX471KE/823934 |
| 10nF Capacitor | capacitor | 1 | $0.22 | https://www.digikey.in/en/products/detail/vishay-beyschlag-draloric-bc-components/K103K10X7RF53L2/2820426?gclsrc=aw.ds&gad_source=1&gad_campaignid=20498599563&gbraid=0AAAAADrbLljSKlOo7RCIt8Uln672RGrzM&gclid=Cj0KCQiAlp7ZBhCRARIsANkTOwLsG_cM5ONoVfi64v4AQtyYZ5gS9MKCavXws8aCz8NbBjkA1_Y_dsQaAofLEALw_wcB |
| 1µF Capacitor | capacitor | 1 | $0.12 | https://www.digikey.in/en/products/detail/w%C3%BCrth-elektronik/860010772005/5727001 |
| 2-pin Connector | power input | 1 | $0.10 | https://www.digikey.in/en/products/detail/te-connectivity-amp-connectors/440054-2/2077939?gclsrc=aw.ds&gad_source=1&gad_campaignid=23715186208&gbraid=0AAAAADrbLlgyBUgInD8KYbkqXOBCIhWAX&gclid=Cj0KCQiAlp7ZBhCRARIsANkTOwKWv5LZjapNylMw3U9KdqWHIPQKWx1mjNkdgcAoPKnQGqMiGPjmBCsaAtegEALw_wcB |
| PCB manufacturing with shipping |  |  | $11.60 |  |
| **Shipping** | **Shipping fee** | $20.00 | $26.77 | |
| **TOTAL** |  |  | **46.77 USD** | |

**Thank You!!**
