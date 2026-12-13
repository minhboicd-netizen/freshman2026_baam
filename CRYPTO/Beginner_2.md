# Beginner 2

## MÔ TẢ
https://www.youtube.com/watch?v=eedlpxUw8zg

`Author: R1muru`

## ĐỀ BÀI
Chúng ta được cho 1 file `chall.zip`, giải nén ra bên trong có file code `chall.py` và file kết quả `output.txt`.

## HƯỚNG GIẢI
- Đầu tiên khi mở `chall.py`, ta thấy đề cho sẵn số `a` và số nguyên tố `p`. Chương trình đổi `FLAG` thành từng bit `'0'` và `'1'`.
- Với mỗi bit, chương trình chọn ngẫu nhiên số mũ `e` rồi tính `n = pow(a, e, p)`. Nếu bit là `'1'` thì lưu `n`, còn bit là `'0'` thì lưu `-n % p`.
- Do mỗi bit lại dùng một số `e` khác nhau nên ta không tìm lại `e` được, mà phải tìm cách phân biệt xem số nào là `n` (bit `'1'`) và số nào là `-n % p` (bit `'0'`).
- Thấy 2 trường hợp chỉ khác nhau đúng dấu trừ trong phép `mod p`, ta nghĩ tới cách phân biệt bằng tính chất **thặng dư bậc hai**. Muốn tách được `n` và `-n` thì cần `a` là thặng dư bậc hai còn `-1` thì không, nên ta mới đi kiểm tra `pow(a, (p - 1) // 2, p)` (theo **Tiêu chuẩn Euler** để xem `a` có phải thặng dư bậc hai không) và `p % 4` (để xem `-1` có phải thặng dư bậc hai không).
- Ta chạy Python kiểm tra thử thì đúng là ra `p % 4 == 3` và `pow(a, (p - 1) // 2, p) == 1`.
- Vì `pow(a, (p - 1) // 2, p) == 1` nên `a` là thặng dư bậc hai, kéo theo dù mũ `e` lên bao nhiêu thì `n` vẫn là thặng dư bậc hai, tính `pow(n, (p - 1) // 2, p)` lúc nào cũng ra `1`.
- Còn vì `p % 4 == 3` nên `-1` không phải là thặng dư bậc hai, lúc thêm dấu trừ vào thành `-n % p` thì nó sẽ không còn là thặng dư bậc hai nữa, tính `pow(-n % p, (p - 1) // 2, p)` luôn ra `p - 1`.
- Vậy là ta viết code duyệt từng số `x` trong `output.txt`: tính `pow(x, (p - 1) // 2, p)`, ra `1` thì ghi bit `'1'`, còn lại ghi bit `'0'`. Cuối cùng gom cứ 8 bit thành 1 ký tự là ra `FLAG`:

```python
p = 16535112829756995787
ct = [...]  # lấy danh sách số từ file output.txt

bits = ""
for x in ct:
    if pow(x, (p - 1) // 2, p) == 1:
        bits += "1"
    else:
        bits += "0"

flag = ""
for i in range(0, len(bits), 8):
    flag += chr(int(bits[i:i+8], 2))

print(flag)
```

## KẾT QUẢ
```text
W1{g00d_b0y_1s_4l1v3}
```
