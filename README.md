<p align="center">
  <img src="banner.svg" alt="Terminal animation: whoami, verifying a secure boot chain, rejecting an unsigned firmware image" width="100%">
</p>

## `$ whoami`

**Embedded systems engineer, heading into embedded security.**

I come from the machine side. At Aleb Automation I brought tire curing presses at MRF Tyres to stable operation: real-time control logic, closed-loop PID tuning, sensor and I/O interfacing, and fault-finding across controllers and EtherNet/IP networks. I know how real equipment behaves when its inputs, its network or its code can't be trusted. Now I'm learning how to defend it at the firmware level, and this profile is where I do it in public.

## `$ cat boot_log`

```text
[  OK  ] embedded     real-time control · sensors · I/O · calibration
[  OK  ] protocols    EtherNet/IP · PROFINET · TCP/IP
[  OK  ] languages    C · C++ · Python · MATLAB · LabVIEW
[  OK  ] field work   ±2 °C stability · 20% faster startup · 8–10% higher yield
[  ..  ] loading      bare-metal firmware: GPIO · timers · interrupts · UART/SPI/I2C
[  ..  ] loading      secure boot · signed firmware · hardware root of trust
[  --  ] queued       fault injection · side-channel basics · firmware reverse engineering
```

## `$ ls attack_surface/`

The embedded attack classes I'm studying, and the defence for each. Status is updated as I finish a lab.

| Attack class | What it targets | Defence I'm learning | Status |
|---|---|---|---|
| Exposed debug ports | UART / JTAG / SWD left enabled on a product | Disable or lock debug access, secure provisioning | next |
| Unsigned firmware updates | The update path | Signature verification, anti-rollback | next |
| Secure boot bypass | The first code that runs after reset | Immutable ROM, chained verification | planned |
| Sensor and bus spoofing | Trusting I/O and field-bus data | Input validation, authenticated protocols | planned |
| Fault injection | Voltage / clock glitches that skip a check | Redundant checks, glitch detection | later |
| Side-channel leakage | Power and timing that leak secrets | Constant-time code, masking | later |

## `$ ./labs --list`

Each lab gets its own repo with a write-up, wiring diagram and what went wrong.

| # | Lab | Status |
|---|---|---|
| 1 | Threat-model a PID temperature controller (STRIDE), a system I already know from the plant floor | next up |
| 2 | Audit the debug and serial ports of my own dev board, then lock them down | planned |
| 3 | Verify a signed firmware image before boot, and reject a tampered one | planned |
| 4 | Serial sensor node with authenticated messages | planned |

## `$ cat toolbox`

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square)
![EtherNet/IP](https://img.shields.io/badge/EtherNet%2FIP-2bff95?style=flat-square&logoColor=black)
![PROFINET](https://img.shields.io/badge/PROFINET-2bff95?style=flat-square&logoColor=black)

Learning: ![Secure Boot](https://img.shields.io/badge/Secure_Boot-ffb02e?style=flat-square&logoColor=black)
![Firmware Signing](https://img.shields.io/badge/Firmware_Signing-ffb02e?style=flat-square&logoColor=black)
![Threat Modelling](https://img.shields.io/badge/Threat_Modelling-ffb02e?style=flat-square&logoColor=black)

## `$ ssh connect`

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sai_Pavan-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/sai-pavan-katakamsetti)
[![Email](https://img.shields.io/badge/Email-saipavankatakamsetti3@gmail.com-2bff95?style=flat-square&logo=gmail&logoColor=black)](mailto:saipavankatakamsetti3@gmail.com)

Open to embedded systems and firmware roles · Hyderabad
