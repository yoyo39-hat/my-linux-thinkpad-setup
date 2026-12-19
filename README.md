# ThinkPad T14 Gen 1 — CachyOS + Niri Rice

My daily-driver **CachyOS** setup running the **Niri** scrollable-tiling compositor on a **Lenovo ThinkPad T14 Gen 1**, tuned for snappy performance on AC and maximum battery efficiency unplugged.

---

## Screenshots

![Desktop Preview](assets/desktop.png)
![Terminal / Fastfetch](assets/terminal.png)

*(Drop your screenshots into `assets/` and update the filenames above.)*

---

## System Specs

| Component | Details |
| :--- | :--- |
| **Laptop** | Lenovo ThinkPad T14 Gen 1 |
| **CPU** | Intel Core i7-10510U |
| **OS** | CachyOS (Arch-based) |
| **Compositor** | Niri |
| **Shell** | Fish |
| **Power Management** | TLP 1.11.0 (`PRF` / `BAL` / `SAV` native profile config) |
| **Color Scheme** | Red & Black |

---

## Highlights & Optimizations

- **Fast Boot (~24s cold boot):** Trimmed GRUB timeout to shave ~5 seconds off loader time.
- **Native TLP 1.11.0 Power Profiles:** Clean `/etc/tlp.d/99-yoyolabs.conf` drop-in using native `PRF` (AC), `BAL` (Battery), and `SAV` (Power-saver) keys with zero legacy translation warnings:
  - **Plugged in (`PRF`):** `performance` governor & EPP, turbo enabled, `hwp_dynamic_boost=1`, `platform_profile=performance`.
  - **On battery (`BAL`):** `powersave` governor, `power` EPP, 65% max perf cap, turbo disabled, `platform_profile=low-power`.
- **Battery Health:** ThinkPad EC charge thresholds set to `75%` start / `80%` stop (`thinkpad_acpi`).

---

## Quick Setup

### 1. Clone the Repo
```fish
git clone [https://github.com/YOUR_USERNAME/YOUR_REPO.git](https://github.com/YOUR_USERNAME/YOUR_REPO.git)
cd YOUR_REPO
