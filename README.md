# Hi, I'm Melih Emre Arslan 👋

**4th-Year Electrical & Electronics Engineering Student | Embedded Systems, Digital Design (FPGA) & Power Electronics**

I am an Electrical & Electronics Engineering student at **Eskişehir Technical University**, specializing in digital systems, embedded firmware development, and automotive power electronics. Alongside my coursework, I serve as the **Team Captain of HİDROANA**, leading cross-disciplinary engineering R&D for a hydrogen-electric vehicle competing in international efficiency competitions (Shell Eco-marathon).

- 🔧 **Focus Areas:** Bare-metal / HAL Embedded C (`STM32`, `TI MSP430/TM4C`, `ESP32`), RTL Design (`VHDL` on `Xilinx Artix-7`), and Digital Power Control.
- 📫 **Contact:** [meliharsln15@gmail.com](mailto:meliharsln15@gmail.com) | [LinkedIn](https://www.linkedin.com/in/melih-emre-arslan-4347ba326/)

---

## 🚀 Featured Projects

### 1. [STM32 BQ76952 13S BMS & Smart Charger Firmware](https://github.com/MWLWH/stm32-bq76952-bms-driver)
Register-level Embedded C firmware on **STM32F446RET6** managing a 48V (13S, 28Ah) Li-Ion battery pack and CAN-controlled charging.
- **Hardware Interface:** Full Direct Command, Subcommand, and Data Memory driver for the **TI BQ76952PFBR** over `I2C` (400 kHz) with `EXTI` (`ALERT` pin) interrupt-driven acquisition.
- **Control & Safety:** Hybrid OCV + Coulomb-counting (`DASTATUS6`) SoC estimation, passive cell balancing, and a 3-stage precharge contactor state machine with thermal cutoff.
- **CAN-Bus Integration:** 29-bit Extended CAN control of a **Mean Well NPB-1200** charger and 6-frame real-time telemetry broadcast to the Vehicle Control Unit (VCU).

### 2. [STM32F446 Digital 1 kW DC-DC Boost Converter](https://github.com/MWLWH/stm32-digital-boost-converter)
Real-time digital power control firmware regulating a 24–48 V fuel cell bus to 52.5 V (up to 20 A).
- **Synchronized Acquisition:** Center-aligned `TIM8` PWM triggering 5-channel `ADC1` + `DMA2` conversions with dynamic `VREFINT` compensation.
- **Closed-Loop Control:** Dual-loop Constant-Current / Constant-Voltage (CC/CV) PI controllers with anti-windup clamping, minimum-select crossover, moving median + EMA filtering, and slew-rate limiting.
- **Protection & Telemetry:** Fast over-voltage (`> 59 V`), over-current (`> 20 A`), and input under-voltage (`< 24 V`) shutdown alongside CAN-Bus telemetry and remote current setpoint control.

---

## 🛠️ Technical Skills

| Domain | Technologies & Tools |
| :--- | :--- |
| **Microcontrollers & FPGAs** | STM32 (F4 / F1 / F0), Xilinx Artix-7 FPGA (Nexys4 DDR), TI MSP430 & TM4C1294, ESP32 |
| **Languages** | Embedded C, VHDL, Assembly, Python (`pandas`, `matplotlib`, `streamlit`), MATLAB |
| **Protocols & Control** | CAN-Bus (Standard & 29-bit Extended), I2C, SPI, UART, Digital PI Control, PWM/ADC-DMA |
| **Tools & EDA** | STM32CubeIDE, Xilinx Vivado, Altium Designer, LTspice, Saleae Logic Analyzer, Git |
