# 🔊 20W OCL Audio Power Amplifier

Dự án thiết kế và mô phỏng bộ khuếch đại công suất âm thanh 20 W kiểu OCL
(Output Capacitor-Less).

## Thông số thiết kế

| Thông số | Giá trị mục tiêu |
|:---|:---:|
| Kiểu khuếch đại | OCL |
| Ngõ vào | Vi sai |
| Công suất đầu ra | 20 W |
| Trở kháng tải | 4 Ω |
| Trở kháng đầu vào | 250 kΩ |
| Điện áp đầu vào | 0.7 V |
| Dải tần đáp ứng | 50 Hz – 15 kHz |
| Méo hài tổng (THD) | ≤ 0.4 % |

## Công cụ

- **Altium Designer** – thiết kế sơ đồ nguyên lý và PCB
- **Proteus 8 Professional** – mô phỏng, kiểm tra mạch
- **LTspice** – mô phỏng hoạt động mạch
- **Git/GitHub** – quản lý mã nguồn và tài liệu

## Cấu trúc thư mục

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

