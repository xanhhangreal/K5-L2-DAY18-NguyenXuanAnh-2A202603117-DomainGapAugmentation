# Day 18 · Phiếu duyệt sau lượt Kaggle đầu tiên

**Trạng thái** · Đã xác minh hai baseline và một thử nghiệm trên bộ nhãn bạn đã rà. Bản clone đã có ba cấu hình tiếp theo để bạn duyệt và tự chạy theo [quy tắc bài cá nhân](RULES.md).

## Các bước đã thực hiện

| Bước | Công việc và bằng chứng | Bạn duyệt |
|---|---|---|
| 1 | Đối chiếu 135 tệp từ `C:\Users\ad\Desktop\ket_qua` với bản clone, bổ sung 20 tệp mới và kiểm tra đủ 135 tệp trùng từng byte với bản tải về. Dùng XML của lượt Kaggle làm nguồn. Khác biệt nội dung nhãn train so với bản local trước đó nằm ở `r058`. | ☐ |
| 2 | Đọc XML bằng hàm của lab và đếm thay đổi so với prelabel. Tập thật dùng để so cấu hình có 112 box trên 24 ảnh. Tập train thật có 148 box trên 30 ảnh. Xem [ảnh test](results/test_labels.jpg), [ảnh train](results/train_labels.jpg) và số lượt giữ, chỉnh, thêm, xóa ở [mục 1 báo cáo](REPORT.md). | ☐ |
| 3 | Chạy `compare` và `check`. Ba lượt khớp bộ nhãn `e9001d42ebb6`. Trình kiểm đã đối chiếu danh sách train và tính lại số đo từ dự đoán trên cả hai tập. Domain gap của `synth_only` là 95,5 − 34,2 = **61,3 điểm AP50**. | ☐ |
| 4 | Điền số liệu vào [REPORT.md](REPORT.md). Trong ba lượt đã đo, `thu1` đạt 50,9 AP50 thật, cao hơn `real_only` 10,4 điểm. Kiểm theo tiêu chí của ảnh minh họa cho thấy `synth_only` bỏ sót 14 vật thể ở `r028.jpg`. [Xem ảnh](results/synth_only_misses.jpg). | ☐ |
| 5 | Tạo ba JSON bên dưới. Đã dùng bộ đọc cấu hình của lab để kiểm từng tệp và xác nhận mỗi lượt chọn được đúng 100 ảnh mô phỏng với seed 0. | ☐ |

## Ba lượt chờ bạn duyệt và chạy

| Lượt | So với | Thay đổi cần kiểm nghiệm |
|---|---|---|
| [thu2](experiments/thu2.json) | thu1 | Giảm 200 xuống 100 ảnh mô phỏng, giữ 30 ảnh thật. Đo ảnh hưởng của tỷ lệ trộn. |
| [thu3](experiments/thu3.json) | thu2 | Dùng cùng ảnh và thêm lật ngang với xác suất 0,5. Đo riêng augmentation đơn giản. |
| [thu4](experiments/thu4.json) | thu3 | Giữ lật ngang và thêm mosaic với xác suất 0,5. Kiểm tác động lên car và person khi vật thể thay đổi kích thước trong ảnh ghép. |

Ba cấu hình dùng 400 bước mục tiêu, kích thước 480, freeze 10 và seed 0 như lượt đầu. Mỗi lần so chỉ thay một yếu tố. Phép lọc synthetic hiện chỉ giới hạn số lượng, không loại cảnh theo thời tiết hay số vật thể.

1. Trong phiên Kaggle đã chạy lab, đưa ba tệp JSON mới vào thư mục `experiments/` của bản clone. Kiểm tra hai XML trong `results/` là bản đã rà dùng cho lượt đầu.
2. Chạy riêng từng dòng trong ô notebook ở gốc repo. Sau mỗi lượt, mở `results/<tên>_batch.jpg` và `results/<tên>_misses.jpg`, ghi tên ảnh, lớp và vị trí box đáng chú ý. Sau lượt mosaic, kiểm xem người ở xa còn nhận ra được trong ảnh ghép hay không.

   ```python
   !python scripts/lab.py train thu2 --seed 0
   !python scripts/lab.py train thu3 --seed 0
   !python scripts/lab.py train thu4 --seed 0
   !python scripts/lab.py compare
   ```

3. Tải gói kết quả từ ô cuối notebook, đồng bộ về bản clone và cập nhật bảng trong báo cáo. Chọn cấu hình có AP50 thật cao nhất sau đủ sáu lượt. Trong mục 1–2, bổ sung trường hợp bạn phân vân khi rà nhãn và khác biệt thị giác bạn thấy giữa ảnh thật và ảnh mô phỏng.
4. Chạy `python scripts/lab.py check` tại gốc repo. **Lần kiểm hiện tại còn 8 mục** gồm bốn điều kiện về thử nghiệm và bốn mục báo cáo đang chờ hoàn thiện. Mốc sẵn sàng nộp là khi lệnh in **Đạt kiểm tra** và bạn đã duyệt nhận xét trong báo cáo.
