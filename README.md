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
├── datasheet/                 # Tài liệu linh kiện (hiện chưa có tệp)
├── documentation/             # Báo cáo dự án
│   ├── BaoCaoMoPhong_TNKTS.docx
│   ├── BaoCaoMoPhong_TNKTS.pdf
│   └── BaoCaoPBL2-KyThuatMachDienTu.docx
├── ltspice/                   # Mô phỏng LTspice chính
│   ├── ocl-vi-sai-ltspice.asc
│   ├── ocl-vi-sai-ltspice.log
│   └── ocl-vi-sai-ltspice.raw
├── mach-nguon/                # Thiết kế mạch nguồn bằng Altium
│   ├── mach-nguon.PrjPcb
│   ├── Sheet2.SchDoc
│   ├── PCB2.PcbDoc
│   ├── History/
│   └── Project Logs for mach-nguon/
├── pcb/                       # Thiết kế PCB và sơ đồ nguyên lý bằng Altium
│   ├── ocl_vi_sai_pcb(huuhieu).PrjPcb
│   ├── Sheet1.SchDoc
│   ├── PCB1.PcbDoc
│   ├── ocl_vi_sai_pcb(huuhieu).BomDoc
│   ├── pcb_ocl_vs/            # Một phiên bản thiết kế PCB khác và output
│   ├── History/
│   ├── Project Logs for ocl_vi_sai_pcb(huuhieu)/
│   └── Project Outputs for ocl_vi_sai_pcb(huuhieu)/
├── prophylactic/              # Các bản dự phòng/biến thể dự án
│   ├── altium/
│   ├── ltspice/
│   └── proteus/
├── simulation-results/        # Kết quả mô phỏng (hiện chưa có tệp)
└── test/                      # Mô phỏng kiểm tra LTspice
    ├── ocl-vi-sai-test.asc
    ├── ocl-vi-sai-test.log
    └── ocl-vi-sai-test.raw
```

Các thư mục `History`, `Project Logs`, `Project Outputs` và `__Previews`
chứa lịch sử chỉnh sửa, nhật ký, dữ liệu xuất và ảnh xem trước do Altium tạo.
