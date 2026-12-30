# USB DAQ Board

2-channel USB data acquisition board (mini USB oscilloscope). STM32F411 ADC, ±5 V inputs, ~200 kS/s per channel over USB Full Speed. 4-layer, 55 × 31.5 mm, KiCad 10.

- **Input:** ±5 V → 0–3.3 V scaling, BAV99 clamp, 35 kHz 2nd-order Sallen-Key anti-alias filter (MCP6022)
- **MCU:** STM32F411CEU6, 25 MHz crystal, SWD header, USB DFU bootloader (BOOT button)
- **USB:** USB-C (device, 5.1 k CC pull-downs), USBLC6-2 ESD protection, 90 Ω differential pair
- **Power:** VBUS → fuse → 3.3 V LDO; ferrite-filtered analog rail (+3.3VA) on its own plane island
- **Stackup:** signal / GND / power / signal

**Status:** designed, not yet manufactured or tested.

![Render](images/render_top.png)
![Layout](images/layout.png)
![Render](images/render_xyz.png)
