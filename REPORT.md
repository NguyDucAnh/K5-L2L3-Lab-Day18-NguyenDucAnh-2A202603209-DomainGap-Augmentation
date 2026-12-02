# Báo cáo Day 18

Mã số: 2A202603209

Link fork GitHub: https://github.com/NguyDucAnh/K5-L2L3-Lab-Day18-NguyenDucAnh-2A202603209-DomainGap-Augmentation
Nơi train và thiết bị: Google Colab, GPU T4.

## 1. Dữ liệu và rà nhãn

Trong 24 ảnh test, tôi giữ nguyên 125 box, chỉnh 3, thêm 2 và xóa 15; bộ nhãn cuối có 106 car và 24 person. Trong 30 ảnh train, tôi giữ nguyên 145 box, chỉnh 1, thêm 6 và xóa 31; bộ cuối có 139 car và 13 person. Ảnh r025 có người đi bộ ở xa và người đang qua đường, nên box của người nhỏ khó xác định sát phần nhìn thấy. Ảnh r031 tối và có người đi xe đạp ở lề đường; theo quy tắc, người đang đi xe đạp không gán nhãn person.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 65.6

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 38.3 | 61.2 | 15.4 | 81.1 |
| synth_only | 29.9 | 38.7 | 21.0 | 95.5 |

Domain gap được tính bằng 95.5 trừ 29.9. Trong ảnh bỏ sót của synth_only, r028 còn 17 vật thể bị bỏ sót và r020 còn 10; các box đỏ trong results/synth_only_misses.jpg cho thấy mô hình thường bỏ xe nhỏ hoặc bị che khuất. Ảnh đường thật có bóng, vật thể chồng lấp và góc nhìn đa dạng hơn các cảnh mô phỏng CARLA có bề mặt và bố cục được dựng sẵn, nên kết quả trên ảnh synth cao nhưng giảm trên ảnh thật.

## 3. Quá trình thử nghiệm

Các lượt đều dùng seed 0, lặp 30 ảnh train thật một lần và không đặt bộ lọc night/rain/fog hay danh sách loại ảnh synthetic. thu1 thử giả thuyết thêm 200 ảnh synthetic sẽ giúp tổng quát hóa: AP50 thật đạt 49.1; vì vậy thu2 giảm còn 100 ảnh để so lượng trộn. thu2 đạt 48.3, thấp hơn thu1 0.8 điểm, nhưng vẫn cao hơn baseline real_only.

thu3 giữ 100 ảnh synthetic và thêm augmentation đơn giản lúc train gồm HSV, xoay, thu phóng và lật ngang; AP50 thật cao nhất trong các lượt đã chạy, đạt 52.0. Ảnh results/thu3_batch.jpg vẫn cho thấy vật thể và box nhận ra được sau biến đổi. thu4 thử hai bản sao offline cho mỗi ảnh nguồn, tạo 260 ảnh augmented; AP50 thật giảm còn 44.3. Cặp ảnh trong results/thu4_augmented.jpg vẫn nhận ra được, nhưng kết quả chưa tốt bằng thu3.

thu5 giữ 100 ảnh synthetic như thu2 và bật mosaic 0.5. AP50 thật đạt 49.6, tăng 1.3 điểm so với thu2 nhưng thấp hơn thu3 2.4 điểm. Ảnh results/thu5_batch.jpg cho thấy các cảnh được ghép và box vẫn quan sát được. Trên lần chạy này, mosaic có cải thiện so với baseline nhưng không vượt augmentation đơn giản của thu3.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 38.3 | 61.2 | 15.4 | 50.8 | 72.5 | 81.1 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 29.9 | 38.7 | 21.0 | 25.4 | 78.6 | 95.5 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 49.1 | 65.8 | 32.4 | 53.8 | 73.7 | 99.6 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 48.3 | 63.7 | 32.9 | 51.5 | 72.8 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 52.0 | 69.8 | 34.3 | 56.9 | 77.9 | 99.8 |
| thu4 | 30+100+260 | 400 | 480 | 10 | 44.3 | 65.8 | 22.8 | 53.1 | 75.0 | 99.8 |
| thu5 | 30+100+0 | 400 | 480 | 10 | 49.6 | 71.4 | 27.7 | 55.4 | 74.2 | 99.8 |

Trong các cấu hình đã đo, thu3 là cấu hình tốt nhất trên 24 ảnh test thật, tăng 13.7 điểm AP50 so với real_only. Thu5 cho thấy mosaic tăng 1.3 điểm so với thu2 nhưng chưa vượt thu3; thu4 cũng cho thấy augmentation offline không phải lúc nào cũng cải thiện kết quả. Lựa chọn thu3 vẫn chỉ là tạm thời vì các cấu hình được so trên cùng 24 ảnh test, nên cần xác nhận trên tập chấm riêng.
