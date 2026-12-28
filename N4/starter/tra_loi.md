# Trả lời bài N4

## 1. Bề rộng mỗi thẻ

| Bề rộng màn hình | Bề rộng vùng danh sách | Số thẻ mỗi dòng | Bề rộng mỗi thẻ |
| --- | --- | --- | --- |
| 390 px | 358 px | 1 | 358 px |
| 768 px | 736 px | 2 | 360 px |
| 1024 px | 992 px | 4 | 236 px |
| 1280 px | 1248 px | 4 | 300 px |

Vùng danh sách có bề rộng bằng bề rộng màn hình trừ 32 px (padding trái và phải của main, mỗi bên 1rem = 16 px). Khoảng cách giữa hai thẻ là 1rem = 16 px. Các thẻ có cùng hệ số giãn nên chia đều phần còn lại của dòng.

- 390 px: 390 - 32 = 358 px.
- 768 px: (736 - 16) / 2 = 360 px.
- 1024 px: (992 - 3 × 16) / 4 = 236 px.
- 1280 px: (1248 - 3 × 16) / 4 = 300 px.

Các số liệu tính theo CSS, với 1rem = 16 px, phù hợp với kích thước đối chiếu của đề. Chưa đo trực tiếp bằng DevTools.

## 2. Thử flex-basis: 50% ở khối 768 px

Ở 768 px, mỗi dòng chỉ còn một thẻ.

Mỗi thẻ có kích thước cơ sở bằng 50% × 736 = 368 px. Hai thẻ cộng thêm khoảng cách 16 px sẽ cần 368 × 2 + 16 = 752 px, lớn hơn bề rộng vùng danh sách 736 px.

Vì flex-wrap: wrap cho phép xuống dòng, thẻ thứ hai chuyển xuống dòng tiếp theo. Mỗi thẻ sau đó giãn hết bề ngang dòng nhờ flex-grow: 1. Bố cục được trả về flex-basis: 48% ở điểm ngắt 768 px để hai thẻ vừa trên một dòng.

## 3. Tự kiểm

python kiem_tra.py: 39/39 mục đạt.
