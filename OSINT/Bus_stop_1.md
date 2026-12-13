# BUS STOP 1

## MÔ TẢ
Đây là trạm xe buýt nào? Format flag: W1{[a-z0-9_]+}

`Author: R1muru`

## ĐỀ BÀI
Ta có một file hình ảnh có 1 trạm xe bus, phía trước là đường, rào chắn và phía sau là một công viên.

## HƯỚNG GIẢI
- (Bản thân em chưa đi trạm này bao giờ nên em tự mò)
- Đầu tiên, nhận thấy thiết kế nhà chờ trạm này chỉ xuất hiện ở trong tp Hồ Chí Minh nên ta thu phạm vi trong địa bàn thành phố.
- Sau đó khi sử dụng google len thì em biết được đây là mẫu nhà chờ trạm mới và chỉ mới xuất hiện một số địa điểm, số lượng các địa điểm tương đối không nhiều.
- Trong các bài liên quan có một bài viết [facebook](https://web.facebook.com/reel/40780670841517043/) về việc xây mẫu nhà chờ này ở công viên Gia định - khớp với bối cảnh phía sau là công viên. Khi xem kỹ video thì ta nhận thấy được bối cảnh, cây cối, đường xá giống với hình ảnh.
- Tuy nhiên vì công viên Gia Định có trạm đầu và cuối nên em sử dụng google map chế độ xem 360 để xét bối cảnh 2 trạm. Từ đấy em khóa được trạm cuối công viên Gia Định.

## KẾT QUẢ

```text
W1{cuoi_cong_vien_gia_dinh}
```
