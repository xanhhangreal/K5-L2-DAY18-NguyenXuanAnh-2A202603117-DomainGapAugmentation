# Day 18 · Nhật ký kiểm bản nộp

| Bước | Đã thực hiện | Bằng chứng |
|---|---|---|
| 1 | Đồng bộ hai baseline và thu1 từ lần tải Kaggle đầu tiên. Đối chiếu XML sau rà với nhãn gán sẵn cho 30 ảnh train và 24 ảnh test thật. | [XML train](results/train_labels.xml) · [XML test](results/test_labels.xml) |
| 2 | Chuẩn bị thu2, thu3 và thu4 để lần lượt kiểm tra lượng ảnh mô phỏng, phép lật ngang và mosaic. Học viên chạy các lượt này trên Kaggle. | [Cấu hình](experiments/) |
| 3 | Kiểm CRC và đối chiếu đủ 156 tệp sau khi giải nén ket_qua (1).zip. Giữ ZIP ngoài repo. | [Danh sách ảnh từng lượt](datasets/) · [Kết quả](results/) |
| 4 | Đối chiếu GUIDE.md và SUBMISSION.md. Có đủ sáu cấu hình, sáu danh sách train, dự đoán trên cả hai miền, ảnh batch và ảnh bỏ sót cho từng lượt. Các phép biến đổi chạy lúc train. | [Dự đoán synth](results/test_synth/) · [Batch mosaic](results/thu4_batch.jpg) |
| 5 | Tính lại AP50 bằng lệnh kiểm của lab, đối chiếu bảng compare, kiểm ảnh minh chứng và cập nhật bốn mục báo cáo. Chọn thu4 theo AP50 thật 51,8. | [Báo cáo](REPORT.md) |

Có thể tái kiểm từ gốc repo bằng lệnh `python scripts/lab.py compare` và `python scripts/lab.py check`. Link cần nộp trên LMS là link fork, hạn 12:00 ngày 03/12/2026 theo giờ Việt Nam. [Hướng dẫn nộp](SUBMISSION.md)
