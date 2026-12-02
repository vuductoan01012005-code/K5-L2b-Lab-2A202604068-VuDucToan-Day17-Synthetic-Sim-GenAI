# Ảnh sinh bằng AI

- Model / công cụ: Copilot, Gemini (AI image generator). File mẫu gốc ghi hai công cụ này; trong repo không lưu log model/phiên bản cụ thể và seed cho từng ảnh, nên báo cáo chỉ khẳng định nội dung ảnh thực tế đang có trong `ai_images/`, không suy đoán model chi tiết hơn.
- Prompt (ghi các prompt đã dùng): dùng nguyên prompt gợi ý trong `SCENARIO.md` mục B, giữ ý dashcam + bối cảnh Việt Nam:
  - G1 · Trẻ em xuất hiện từ sau xe buýt đang đỗ: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` — 6 ảnh: `g1_01.png`–`g1_06.png`.
  - G2 · Đêm mưa, người băng qua đường: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` — 4 ảnh: `g2_01.png`–`g2_04.png`.
  - G3 · Ngõ hẹp ban ngày, nhiều người và xe đỗ: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` — 4 ảnh: `g3_01.png`–`g3_04.png`.
  - G4 · Sương mù hoặc ngược sáng: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` — 4 ảnh: `g4_01.png`–`g4_04.png`.
  - G5 · Giờ tan tầm đông đúc: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` — 4 ảnh: `g5_01.png`–`g5_04.png`.
- Số ảnh sinh ra: 22 ảnh hiện có trong `ai_images/` (không có log riêng về số ảnh đã sinh ra ngoài tập này).
- Số ảnh giữ lại: 22 ảnh — G1: 6, G2: 4, G3: 4, G4: 4, G5: 4. Mỗi nhóm đạt tối thiểu 4 ảnh theo `SCENARIO.md`, tổng đạt chuẩn 20–30 ảnh.
- Số ảnh loại: 0 ảnh hỏng nặng được ghi nhận trong tập hiện có. Không có bằng chứng trong repo về số ảnh đã sinh thêm rồi loại, nên không tự ghi con số loại không có căn cứ. 22 ảnh còn lại đều là góc nhìn đường phố, không phải ảnh hỏng nặng (người/xe biến dạng hoàn toàn, không phải đường phố); một số ảnh vẫn chưa đạt chặt góc dashcam hoặc nội dung nhóm (ghi dưới đây) nhưng chưa đủ căn cứ loại sau khi đã gán nhãn.

## Kích thước và góc nhìn

Kích thước không đồng nhất, khác chuẩn CARLA 960×540, tất cả lưu RGBA:

| Nhóm | Kích thước thực tế |
|---|---|
| G1 | khoảng 456–465 × 371–383 px, trừ `g1_01.png` 931×757 px |
| G2 | 1408×768 px |
| G3 | khoảng 752–766 × 504–510 px |
| G4 | khoảng 754–766 × 500–510 px |
| G5 | 1376×768 px |

Một số ảnh chưa phải góc dashcam cố định đúng nghĩa: `g1_01.png` là góc ngang cấp người; `g2_01.png`, `g2_02.png`, `g2_04.png` có cảm giác nhìn từ trên cao; `g3_02.png` gần góc nhìn từ trên hẻm; `g4_03.png` là đường làng sương mù nhưng không thấy bus/người. Đây là điểm chưa đạt yêu cầu "góc nhìn camera trên xe (dashcam)".

## Nhãn trong `ai_images/boxes.xml`

File `ai_images/boxes.xml` có nhãn cho cả 22 ảnh, tổng 238 box, đã phân tích trực tiếp bằng XML parser:

| Lớp | Số box | Trong đó `occluded=1` |
|---|---:|---:|
| `person` | 160 | 10 |
| `car` | 53 | 17 |
| `bus` | 25 | 10 |
| Tổng | 238 | 37 |

Phân bố theo ảnh: G1 26 box (mỗi ảnh 1 `bus`, còn lại là `person`, `g1_06.png` thêm 1 `car`); G2 48 box (nhiều `person`, `car` ở `g2_01/g2_03/g2_04`, `g2_02.png` chỉ có `person`); G3 20 box (`person`+`car`, không có `bus`); G4 15 box (`g4_01/g4_02.png` có đủ 3 lớp, `g4_03.png` chỉ có 3 `car`, `g4_04.png` chỉ `car`+`person`); G5 129 box (`g5_01.png` và `g5_03.png` mỗi 42 box, `g5_02/g5_04.png` mỗi 22–23 box).
