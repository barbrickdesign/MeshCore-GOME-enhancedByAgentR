# Solar Repeater Batteries

Choosing the right battery for a solar-powered repeater is critical for year-round reliability, especially through Ottawa winters.

!!! warning "Cold weather charging"
    Lithium-ion batteries can be permanently damaged if charged below 0 °C.  
    For outdoor solar installs, consider a battery with a built-in low-temperature cut-off, or position the enclosure where daytime temperatures stay above freezing.  
    See: [Cold Weather Charging of Lithium-Ion Batteries](https://yycmesh.com/2025/04/19/cold-weather-charging-of-lithium-ion-batteries-real-world-lessons-from-the-meshtastic-community/)

---

## Battery Options

The following batteries have been tested and used by the Ottawa mesh community in repeater builds.

### 18650 Li-ion Cells

18650 cells are the most common choice for the **RAK Unify Box** build.  
You will need **one cell** per build (the RAK19003 board has a single JST PHR-2 battery connector).

!!! note "Protected vs. Unprotected cells"
    **Protected** cells include a built-in PCM (protection circuit module) that guards against over-charge, over-discharge, and short circuits.  
    If you use **unprotected** cells, you must add an external PCM — see the [300mW Solar Repeater Build Guide](repeater-solar-300mw-diy-build.md) for details.

| Product | Capacity | Notes | Link |
|---------|----------|-------|------|
| **Makerfocus 3.7 V 3000 mAh LiPo** (Pack of 4) | 3000 mAh | Flat LiPo with built-in PCM. Ships from China. | [MakerFocus](https://www.makerfocus.com/products/makerfocus-3-7v-3000mah-lithium-rechargeable-battery-1s-3c-lipo-battery-pack-of-4) |
| **Makerfocus 3.7 V 3000 mAh LiPo** (Pack of 4) | 3000 mAh | Same cell, US Amazon listing. | [Amazon US](https://www.amazon.com/3000mAh-Rechargable-Protection-Insulated-Development/dp/B08T6GT7DV) |
| **Space Hedgehog 3000 mAh Li-ion** | 3000 mAh | Sold locally in Ottawa. | [Space Hedgehog](https://space-hedgehog.com/products/3000mah-battery) |
| **EVE 3500 mAh 18650 Button-Top** (Local Store) | 3500 mAh | Button-top 18650 cells for the SenseCAP P1. Sold locally. | [Motion Power & Witt Supply Co.](https://mpandw.ca/products/button-top-eve-35v-house-made) |

---

## Battery Protection Circuit Module (PCM)

If you are using unprotected 18650 cells (e.g., button-top cells without built-in protection), you must add an external PCM.

| Product | Notes | Link |
|---------|-------|------|
| **Space Hedgehog Li-ion PCM** | Includes low-voltage cut-off. Recommended safety addition even for protected cells. | [Space Hedgehog](https://space-hedgehog.com/products/battery-protection-with-low-voltage-cut-off?variant=51646910660664) |

---

## Tips for Ottawa Winters

- Insulate the enclosure where possible to slow temperature drops overnight.
- Size your solar panel generously — shorter winter days mean less charge time.
- Monitor battery voltage remotely if your repeater firmware supports it.
- Consider replacing batteries every 2–3 years for outdoor solar installs, as capacity degrades with charge cycles and temperature extremes.
