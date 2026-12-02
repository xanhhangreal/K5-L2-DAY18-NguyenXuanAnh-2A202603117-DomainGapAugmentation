# Báo cáo Day 18 · Domain gap và augmentation

MSSV 2A202603117 · Huấn luyện trên Kaggle, GPU số 0 · [Fork GitHub](https://github.com/xanhhangreal/K5-L2-DAY18-NguyenXuanAnh-2A202603117-DomainGapAugmentation)

## 1. Dữ liệu và rà nhãn

| Tập | Ảnh | Box car sau rà | Box person sau rà | Giữ | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|---:|---:|---:|
| Train thật | 30 | 138 | 10 | 148 | 0 | 0 | 29 |
| Test thật | 24 | 91 | 21 | 105 | 6 | 1 | 32 |

Trong ảnh bãi đỗ xe r028.jpg, nhãn ban đầu có hai box car ở mép trái với cùng cạnh phải và cùng chiều cao. XML sau rà chỉ giữ một box bao phần xe nhìn thấy. Đây là trường hợp dễ đếm trùng vì thân xe bị cắt ở biên ảnh. Ở r011.jpg, hai box person gần giữa ảnh chỉ rộng 8 pixel nhưng cao lần lượt 24 và 26 pixel. Nếu chỉ nhìn chiều cao, người rà dễ bỏ qua việc đối tượng quá hẹp để phân biệt ở độ phân giải này. Cả hai box đều được bỏ trong XML cuối. [Ảnh r028](data/images/test_real/r028.jpg) · [Ảnh r011](data/images/test_real/r011.jpg) · [Nhãn test sau rà](results/test_labels.xml)

## 2. Baseline và domain gap

Domain gap (điểm AP50): 61.3

| Baseline | AP50 thật | AP50 car thật | AP50 person thật | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 40.5 | 67.1 | 14.0 | 82.9 |
| synth_only | 34.2 | 44.5 | 24.0 | 95.5 |

Với synth_only, AP50 giảm từ 95,5 trên ảnh mô phỏng xuống 34,2 trên ảnh thật. Ở ảnh mô phỏng g001.jpg, người mặc đồ cam đứng tách khỏi chiếc xe trên nền đường sáng. Trong r028.jpg, hàng xe đỗ che nhau và bóng cây làm tối cả người lẫn xe. Mô hình bỏ sót 10 xe và 4 người ở ngưỡng tin cậy 0,25 và IoU 0,5. Ngay cả chiếc xe trắng lớn sát mép phải cũng bị bỏ sót. Kích thước nhỏ chỉ giải thích được một phần những lỗi trong cảnh này. [Ảnh g001](data/images/test_synth/g001.jpg) · [Các trường hợp bỏ sót, khung đỏ](results/synth_only_misses.jpg)

## 3. Quá trình thử nghiệm

Bốn lượt đều dùng 30 ảnh thật để train, seed 0, ảnh đầu vào 480 pixel, mục tiêu 400 bước và freeze 10. Ảnh mô phỏng được lấy từ tập train theo thứ tự xác định bởi seed. Lượt dùng 100 ảnh lấy một tập con của lượt dùng 200 ảnh. Các lượt giữ mọi điều kiện thời tiết và lớp đối tượng, không dùng danh sách loại ảnh hay bản sao offline.

| Lượt | Giả thuyết và thay đổi | Kết quả trên ảnh thật và quyết định |
|---|---|---|
| thu1 | Thêm 200 ảnh mô phỏng vào real_only để kiểm tra lợi ích của dữ liệu trộn. | AP50 tăng từ 40,5 lên 50,9. Cả car và person đều tăng. Lượt sau giảm lượng ảnh mô phỏng để đo mức phụ thuộc vào tỷ lệ trộn. |
| thu2 | Giảm còn 100 ảnh mô phỏng để tăng tỷ trọng ảnh thật trong tập train. | AP50 giảm 6,3 điểm xuống 44,6. Car tăng nhẹ từ 74,0 lên 74,4 nhưng person giảm từ 27,7 xuống 14,7. Giữ nguyên 100 ảnh cho hai lượt sau để so riêng tác động của augmentation. |
| thu3 | Thêm lật ngang với xác suất 0,5 để thử thay đổi hướng của cảnh. | AP50 tăng 2,4 điểm lên 47,0. Person tăng 6,7 điểm trong khi car giảm 1,8 điểm. Giữ phép lật và thử thêm mosaic. |
| thu4 | Thêm mosaic với xác suất 0,5 để thay đổi kích thước và ngữ cảnh của vật thể. | AP50 tăng 4,8 điểm lên 51,8. Cả hai lớp đều tăng so với thu3. Chọn cấu hình này theo AP50 thật. |

Trong batch thu3, ô r046.jpg có khung ôm chiếc xe phía trước và các xe nhỏ bên phải vẫn phân biệt được. Trong batch thu4, ô cùng tên chứa nhiều mảnh ảnh. Các xe ở mảnh trên nhỏ và gần nhau hơn, còn một số xe ở mảnh dưới chỉ xuất hiện một phần sát đường ghép. Các khung vẫn bao phần xe xuất hiện trong những ví dụ này, dù việc nhận diện từng xe khó hơn. [Batch thu3](results/thu3_batch.jpg) · [Batch thu4](results/thu4_batch.jpg)

## 4. Kết quả và kết luận


| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 40.5 | 67.1 | 14.0 | 57.1 | 68.8 | 82.9 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 34.2 | 44.5 | 24.0 | 29.5 | 78.6 | 95.5 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 51.8 | 75.2 | 28.4 | 62.5 | 69.3 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 50.9 | 74.0 | 27.7 | 58.0 | 76.5 | 99.6 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 47.0 | 72.6 | 21.4 | 60.7 | 70.8 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 44.6 | 74.4 | 14.7 | 58.9 | 71.0 | 99.8 |

**Cấu hình chọn là thu4**, đạt 51,8 AP50 trên 24 ảnh thật, cao hơn real_only 11,3 điểm. So với thu1, thu4 dùng ít hơn 100 ảnh mô phỏng và tăng recall từ 58,0 lên 62,5, nhưng precision giảm từ 76,5 xuống 69,3 ở ngưỡng 0,25. Khoảng cách AP50 giữa hai cấu hình chỉ là 0,9 điểm. Cùng 24 ảnh đã được dùng để so cả sáu lượt và chọn cấu hình, trong đó chỉ có 21 box person. Mức tăng trên tập chấm độc lập cần được đo riêng.
