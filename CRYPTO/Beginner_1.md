# Beginner 1

## MÔ TẢ
https://www.youtube.com/watch?v=dQw4w9WgXcQ

`Author: R1muru`

## ĐỀ BÀI
Chúng ta được cho file `chall.zip` bao gồm mã nguồn chương trình mã hóa và các giá trị đầu ra `f`, `g`, `e`.

## HƯỚNG GIẢI
- Đầu tiên mở file code ra thì ta thấy chương trình tạo ngẫu nhiên 3 chuỗi `b`, `d`, `e` dài 27 byte (bằng độ dài `FLAG`) rồi đem XOR với nhau: `a = FLAG ^ b`, `c = d ^ e`, `f = a ^ c`, `g = b ^ d`.
- Đề bài chỉ công bố `f`, `g`, `e` còn `a`, `b`, `c`, `d` thì ẩn hết. Mà mấy chuỗi này dài tới **27 byte** nên không thể nào ngồi vét cạn từng giá trị được.
- Nhìn kỹ lại mấy phép tính thì ta nhớ tới tính chất cơ bản của **XOR**: hai giá trị giống nhau XOR với nhau sẽ tự triệt tiêu (`X ^ X = 0` và `X ^ 0 = X`). Nghĩa là biến nào xuất hiện số lần chẵn thì tự biến mất.
- Vậy là ta thử thay `a` và `c` vào `f` ta được: `f = a ^ c = FLAG ^ b ^ d ^ e`.
- Nhìn vào biểu thức này thấy có sẵn cụm `b ^ d` chính là `g`, còn `e` thì đề cũng cho rồi. Thế là ta lấy luôn 3 số đã biết XOR hết lại với nhau:
  `f ^ g ^ e = (FLAG ^ b ^ d ^ e) ^ (b ^ d) ^ e = FLAG`
- Có công thức rồi thì ta viết đoạn code Python ngắn để tính ra `FLAG`:

```python
f = int("30271c2f2321c0a06bfeb8f64df0ca072b048fe963e8fe6ebef261", 16)
g = int("e22d18f0944acef036f8554431459300fd24c2d9512c7a6908d3bc", 16)
e = int("853b7fade802600f05369fed11866d69a57f1f5971afd668fa4da0", 16)

flag = f ^ g ^ e
print(bytes.fromhex(f"{flag:x}").decode())
```

## ĐÁP ÁN
```text
W1{r_in_X0r_m34ns_RiCkRoLl}
```
