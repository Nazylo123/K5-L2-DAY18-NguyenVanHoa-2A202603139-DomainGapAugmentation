# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603139
Link fork GitHub: https://github.com/Nazylo123/K5-L2-DAY18-NguyenVanHoa-2A202603139-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

| Tập ảnh | Số ảnh | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|---:|
| `test_real` | 24 | 140 | 0 | 2 | 3 |
| `real_train` | 30 | 155 | 0 | 5 | 22 |

…

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 53.5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 55.1 | 58.1 | 52.1 | 86.3 |
| synth_only | 46.5 | 50.7 | 42.3 | 100.0 |

…

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

…

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 55.1 | 58.1 | 52.1 | 53.5 | 72.4 | 86.3 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 46.5 | 50.7 | 42.3 | 35.9 | 92.7 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 66.0 | 66.4 | 65.5 | 59.2 | 77.1 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 63.0 | 66.8 | 59.2 | 54.9 | 78.0 | 100.0 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 62.9 | 69.0 | 56.7 | 57.0 | 78.6 | 98.1 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 62.0 | 62.2 | 61.7 | 54.2 | 73.3 | 98.1 |

…
