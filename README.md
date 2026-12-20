# ESP32-CAM Wi-Fi Security Camera with PIR Trigger & Telegram Photo Alerts

Open-source starter firmware and hardware checklist for a **zero-subscription ESP32-CAM OV2640 security camera** triggered by a low-noise **AM312 / HC-SR501 PIR sensor**, sending instant JPEG snapshots directly to your Telegram chat.

- **Full Hardware Kit & Viva Pack:** https://aveshtech.in/projects/esp32-cam-wifi-security-camera-telegram-alerts/
- **Kit Options:** Complete DIY Kit (₹4,299) or Fully Assembled & Bench-Tested (+₹899 → ₹5,198)

---

## Verified Bill of Materials (BOM)

| Qty | Component | Specification |
| :---: | :--- | :--- |
| 1 | ESP32-CAM (AI-Thinker) + OV2640 | 2MP camera + ESP32-CAM-MB USB programmer base |
| 1 | AM312 / HC-SR501 PIR Sensor | Passive infrared motion trigger on `GPIO 13` |
| 1 | 2.4GHz External IPEX Antenna | Boosts Wi-Fi range for porches/garages |
| 1 | Low-Ripple 5V 2A Power Supply | Prevents ESP32-CAM brownout resets during Wi-Fi TX |

## Solving ESP32-CAM Brownout Resets
1. Never power ESP32-CAM from a weak laptop USB port or thin breadboard jumpers when Wi-Fi + Flash LED are active.
2. Solder or bridge a `470uF 10V` capacitor directly across `5V` and `GND` on the ESP32-CAM header.
3. To use the external IPEX antenna, move the tiny `0Ω` SMD resistor near the IPEX connector from the PCB-antenna pad to the IPEX pad.

---

## About Avesh Technologies

Built and bench-tested at **Avesh Technologies** (Mohali / Chandigarh, India) — maker workshop & engineering lab crafting 3D shadow projection lamps, custom 3D printed enclosures & decor, and 173+ ESP32, Arduino, ESP8266 & Raspberry Pi IoT hardware kits.

- **Official Store:** https://aveshtech.in
- **173+ IoT & Robotics Projects Hub:** https://aveshtech.in/projects/
- **Custom 3D Printing Quote Engine:** https://aveshtech.in/custom-3d-printing
- **YouTube Demos & Bench Tests:** https://www.youtube.com/@AveshTechnologies
- **LinkedIn:** https://www.linkedin.com/company/aveshtech-in/
- **Instagram:** https://www.instagram.com/aveshtech.in_/
- **Engineering Support:** support@aveshtech.in | WhatsApp: https://wa.me/917988456595
