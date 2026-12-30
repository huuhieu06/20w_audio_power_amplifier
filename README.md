# 🔊 20W OCL Audio Power Amplifier

## 📋 Design Requirements

| **Parameter** | **Target Value** |
|:---|:---:|
| Amplifier Type | OCL (Output Capacitor-Less) |
| Input Configuration | Differential Input |
| Output Power | 20 W |
| Load Impedance | 4 Ω |
| Input Impedance | 250 kΩ |
| Input Voltage | 0.7 V |
| Frequency Response | 50 Hz – 15 kHz |
| Total Harmonic Distortion (THD) | ≤ 0.4 % |
## 🛠️ Design Tools

- **Altium Designer** – Schematic and PCB design
- **Proteus 8 Professional** – Testing
- **LTSpice** – Circuit operation simulation 
- **Git/GitHub** – Source code and documentation management

## 📁 Project structure
```text
20w_audio_power_amplifier/
├── README.md
├── datasheet/                 
├── documentation/           
│   ├── BaoCaoMoPhong_TNKTS.docx
│   ├── BaoCaoMoPhong_TNKTS.pdf
│   └── BaoCaoPBL2-KyThuatMachDienTu.docx
├── ltspice/                 
│   ├── ocl-vi-sai-ltspice.asc
│   ├── ocl-vi-sai-ltspice.log
│   └── ocl-vi-sai-ltspice.raw
├── mach-nguon/                
│   ├── mach-nguon.PrjPcb
│   ├── Sheet2.SchDoc
│   ├── PCB2.PcbDoc
├── pcb/                      
│   ├── ocl_vi_sai_pcb(huuhieu).PrjPcb
│   ├── Sheet1.SchDoc
│   ├── PCB1.PcbDoc
│   ├── pcb_ocl_vs/          
│   ├── History/
│   ├── Project Logs for ocl_vi_sai_pcb(huuhieu)/
│   └── Project Outputs for ocl_vi_sai_pcb(huuhieu)/
├── prophylactic/          
│   ├── altium/
│   ├── ltspice/
│   └── proteus/
├── simulation-results/        
└── test/                   
    ├── ocl-vi-sai-test.asc
    ├── ocl-vi-sai-test.log
    └── ocl-vi-sai-test.raw
```
## Schematic and PCB

### Schematic
<p align="center">
  <img src="simulation-results/schematic.png" width="100%">
</p>

### 2D PCB
<p align="center">
  <img src="simulation-results/simulate-2d.png" width="100%">
</p>

### 3D PCB
<p align="center">
  <img src="simulation-results/simulate-3d.png" width="100%">
</p>

### Simulate 
<p align="center">
  <img src="simulation-results/simulate.png" width="100%">
</p>

<p align="center">
  <img src="simulation-results/bandwidth.png" width="100%">
</p>
