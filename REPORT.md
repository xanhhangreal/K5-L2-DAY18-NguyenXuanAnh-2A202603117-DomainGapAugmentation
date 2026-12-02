# Báo cáo Day 18

**Bản làm việc để duyệt** · MSSV 2A202603117  
Fork: https://github.com/xanhhangreal/K5-L2-DAY18-NguyenXuanAnh-2A202603117-DomainGapAugmentation  
Ba lượt đã đo trên Kaggle dùng GPU số 0.

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

| Tập | Ảnh | Car | Person | Giữ | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Train thật | 30 | 138 | 10 | 148 | 0 | 0 | 29 |
| Test thật | 24 | 91 | 21 | 105 | 6 | 1 | 32 |

Chờ bổ sung nhận xét cá nhân khi duyệt … Có thể đối chiếu `r011.jpg` và `r015.jpg` với nhãn gán sẵn vì XML của cả hai ảnh có thay đổi.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 61.3

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 40.5 | 67.1 | 14.0 | 82.9 |
| synth_only | 34.2 | 44.5 | 24.0 | 95.5 |

Với `synth_only`, AP50 giảm từ 95,5 trên ảnh mô phỏng xuống 34,2 trên ảnh thật. Riêng `r028.jpg` có 14 vật thể thiếu dự đoán cùng lớp ở ngưỡng confidence 0,25 và IoU 0,5. [Xem ảnh có box bỏ sót màu đỏ](results/synth_only_misses.jpg).

Chờ nhận xét cá nhân về khác biệt thị giác giữa hai miền …

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

`thu1` thêm 200 ảnh mô phỏng vào 30 ảnh thật, lấy mẫu bằng seed 0, không lọc theo lớp hoặc thời tiết. So với `real_only`, AP50 của car tăng 6,9 điểm và person tăng 13,7 điểm trên tập thật. [Xem batch thu1](results/thu1_batch.jpg).

Chờ kết quả ba lượt tiếp theo và nhận xét về vật thể, khung bao sau biến đổi …

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 40.5 | 67.1 | 14.0 | 57.1 | 68.8 | 82.9 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 34.2 | 44.5 | 24.0 | 29.5 | 78.6 | 95.5 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 50.9 | 74.0 | 27.7 | 58.0 | 76.5 | 99.6 |

Trong ba lượt đã chạy, `thu1` dẫn đầu với 50,9 AP50 thật, tăng 10,4 điểm so với `real_only`. Việc chọn cấu hình trên cùng 24 ảnh có thể ưu tiên cấu hình tình cờ hợp với các cảnh đó. Chờ cập nhật lựa chọn cuối sau khi có đủ bốn thử nghiệm ngoài baseline …
