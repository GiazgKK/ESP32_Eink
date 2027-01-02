# ESP32_Eink

Bo mạch phát triển **ESP32-WROOM-32E** tích hợp sẵn cổng **FPC 24-pin** điều khiển màn hình mực điện tử **E-Ink** (`GDEW042Z15` / `WFT0420CZ15`, IC `UC8176` / `IL0398` 4.2" 3 màu) và hai hàng chân GPIO mở rộng ở hai bên.

## Tính năng chính

- **Vi điều khiển:** `ESP32-WROOM-32E` (Wi-Fi / BLE).
- **Giao tiếp màn hình E-Ink (FPC 24-pin, 0.5mm):**
  - Tương thích chuẩn 4-line SPI (`GDEW042Z15` / `UC8176`).
  - Tích hợp sẵn mạch nguồn **Boost & Charge Pump** tạo áp cao (`PREVGH` / `PREVGL` / `VGH` / `VGL` / `VCOM`) dùng cuộn cảm `10µH CD54`, MOSFET kênh N (`AO3400` / `Si1308EDL`), diode Schottky (`MBR0530` / `1N5819W`) và điện trở đo dòng `0R47`.
- **Nạp & Debug qua USB-C:**
  - Cổng **USB Type-C** có bảo vệ ESD (`USBLC6-2SC6`).
  - IC chuyển đổi USB-UART **CH340C** kèm mạch **Auto-Reset** (`S8050` x2) và nút nhấn `EN` / `BOOT`.
- **Nguồn & Sạc Pin Li-ion:**
  - Mạch sạc pin Li-ion / 18650 1S dùng **TP4056** (`ESOP-8`, kèm 2 LED báo sạc/đầy).
  - Mạch tự động chuyển nguồn USB / Pin (**Power-Path**) dùng P-MOSFET **AO3401A** + diode Schottky **1N5819**.
  - Ổn áp LDO dòng tĩnh thấp **AP2112K-3.3** (`VSYS` → `+3.3V`, `600mA`).
- **Mở rộng GPIO:** Hai hàng header ở hai bên cạnh bo hỗ trợ hàn chân rào `2.54mm` và hàn dán cạnh bo.

## Sơ đồ nguyên lý (Schematic)

![ESP32_Eink Schematic](docs/ESP32_Eink.svg)

## Hình ảnh PCB (2D — PCB Editor)

| Tắt lớp Zone (Tracks & Pads) | Phủ đồng đầy đủ (Filled Zones) |
| :---: | :---: |
| ![ESP32_Eink PCB 2D No Zone](docs/ESP32_Eink_pcb_2d_nozone.svg) | ![ESP32_Eink PCB 2D Filled](docs/ESP32_Eink_pcb_2d_filled.svg) |

## Hình ảnh PCB (3D Render)

| Mặt trước (Top) | Mặt sau (Bottom) |
| :---: | :---: |
| ![ESP32_Eink PCB Top](docs/ESP32_Eink_pcb_top.png) | ![ESP32_Eink PCB Bottom](docs/ESP32_Eink_pcb_bottom.png) |

## Cấu trúc thư mục

- `ESP32_Eink/` — File dự án KiCad (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`) và thư viện footprint tùy chỉnh `Giang_custom_footprint.pretty/`.
- `docs/` — Hình ảnh sơ đồ nguyên lý (`.svg`) và ảnh 3D PCB (`.png`) xuất từ KiCad.
