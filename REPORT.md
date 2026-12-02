# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603218
Link fork GitHub: https://github.com/phmhienn/K5-L2-DAY18-PhamTrongHien-2A202603218-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Kaggle + GPU T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

test: 106 car, 24 person · so với gán sẵn: giữ nguyên 127, chỉnh 1, thêm 2, xóa 15
train: 134 car, 13 person · so với gán sẵn: giữ nguyên 145, chỉnh 0, thêm 2, xóa 32
Trong ảnh r026.jpg, tôi thu hẹp cạnh phải của một box ô tô để khớp hơn với vật thể. Trong ảnh r058.jpg, tôi bổ sung hai người bị bỏ sót và xóa các box ô tô không phù hợp, gồm hai box ở vùng nắp capo sát đáy ảnh

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 65.4

| Baseline   | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
| ---------- | --------: | ------------------: | ---------------------: | ---------: |
| real_only  |      42.5 |                63.9 |                   21.0 |       73.3 |
| synth_only |      30.1 |                39.1 |                   21.0 |       95.5 |

Trong ảnh r028, model synth_only phát hiện được khá ít vật thể thể hiện qua các khung đỏ. Ảnh thật có vùng bóng râm tối và vật thể ở nhiều kích thước khác nhau, khiến việc nhận diện khó hơn.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

thu1: tôi thêm 200 ảnh synthetic để tăng độ đa dạng dữ liệu. AP50 thật đạt 49.2, tăng 6.7 điểm so với baseline. Tôi tiếp tục giảm synthetic xuống 100 ảnh ở thu2.

thu2: Giảm synthetic từ 200 xuống 100 ảnh, kỳ vọng tỷ trọng ảnh thật cao hơn sẽ có lợi. AP50 đạt 49.5, tăng 0.3 điểm so với thu1. Chênh lệch nhỏ nên chưa đủ kết luận 100 ảnh synthetic tốt hơn rõ rệt. Giữ 100 ảnh synthetic ở lượt sau để đo riêng tác động của lật ngang.

thu3: giữ 100 ảnh synthetic và thêm fliplr=0.5 để đa dạng hướng và vị trí vật thể. AP50 đạt 52.8, tăng 3.3 điểm so với thu2; AP50 person tăng từ 31.2 lên 37.6. Tiếp tục thử augmentation nâng cao bằng cách thêm mosaic=0.5 ở thu4.

thu4: Thêm mosaic=0.5 vào cấu hình thu3, kỳ vọng đa dạng bối cảnh và kích thước vật thể. AP50 đạt 48.6, giảm 4.2 điểm so với thu3. Vì mosaic chưa đem lại cải thiện, chọn thu3 làm cấu hình cuối.

Qua kiểm tra results/thu3_batch.jpg và results/thu4_batch.jpg, tôi nhận thấy vật thể vẫn nhận ra được sau biến đổi, các box khá khớp với vị trí và phần nhìn thấy của vật thể. Không thấy sai lệch nhãn rõ rệt trong các ảnh batch đã xem.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật |  car | person | Recall | Precision | AP50 synth |
| ---------- | -------------- | ---: | ----: | -----: | --------: | ---: | -----: | -----: | --------: | ---------: |
| real_only  | 30+0+0         |  400 |   480 |     10 |      42.5 | 63.9 |   21.0 |   50.8 |      71.0 |       73.3 |
| synth_only | 0+448+0        |  400 |   480 |     10 |      30.1 | 39.1 |   21.0 |   25.4 |      78.6 |       95.5 |
| thu3       | 30+100+0       |  400 |   480 |     10 |      52.8 | 68.0 |   37.6 |   55.4 |      75.0 |       99.8 |
| thu2       | 30+100+0       |  400 |   480 |     10 |      49.5 | 67.7 |   31.2 |   53.8 |      79.5 |      100.0 |
| thu1       | 30+200+0       |  400 |   480 |     10 |      49.2 | 68.9 |   29.4 |   51.5 |      81.7 |       99.8 |
| thu4       | 30+100+0       |  400 |   480 |     10 |      48.6 | 68.9 |   28.3 |   56.2 |      75.3 |       99.8 |

Chọn cấu hình thu3, sử dụng 30 ảnh thật, 100 ảnh synthetic và lật ngang fliplr=0.5. Cấu hình đạt 52.8 AP50 trên ảnh thật, tăng 10.3 điểm AP50 so với real_only. Cả hai lớp đều cải thiện: AP50 car tăng từ 63.9 lên 68.0 và person tăng từ 21.0 lên 37.6.

Chỉ dùng 24 ảnh thật để đánh giá và chọn cấu hình qua nhiều lượt, nên có nguy cơ chọn cấu hình phù hợp riêng với tập này. Các lượt mới chạy với một seed; chưa đánh giá trên tập ảnh độc lập nên chưa thể khẳng định mức cải thiện tương tự trên dữ liệu mới.
