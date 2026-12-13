# Beginner 3 - Patch 2

## MÔ TẢ
https://www.youtube.com/watch?v=6JYezwyG9Dc

`Author: R1muru`

## ĐỀ BÀI
Chúng ta được cho 1 file `chall_patch2.zip`, giải nén ra bên trong có file code `chall.py` và file kết quả `output.txt`.

## HƯỚNG GIẢI
- Đầu tiên khi mở `chall.py`, ta thấy đề tạo 3 số nguyên tố lớn `p`, `q`, `r` (với điều kiện `r > q`), rồi nhân lại thành 2 số `N1 = p * q` và `N2 = p * r`.
- Tiếp theo, chương trình mã hóa `FLAG` qua 2 lớp **RSA** lồng nhau: đầu tiên lấy `m` mã hóa với `(e1, N1)` để ra số trung gian `mid = pow(m, e1, N1)`, rồi lấy luôn `mid` đó mã hóa tiếp lần nữa với `(e2, N2)` để ra `c = pow(mid, e2, N2)`.
- File `output.txt` cho sẵn `N1`, `N2`, `e1`, `e2`, `c` và ẩn hết `p`, `q`, `r`. Bình thường với mấy số lớn như `N1`, `N2` thì ta không thể tự phân tích ra thừa số nguyên tố được.
- Tuy nhiên nhìn kỹ lại công thức, ta thấy cả `N1 = p * q` và `N2 = p * r` đều dùng chung thừa số `p`. Do đó ta chỉ cần tìm **ước chung lớn nhất (GCD)** của `N1` và `N2` là lấy được ngay `p`.
- Tìm được `p` rồi thì ta chia ngược lại: lấy `N1 // p` là ra `q`, lấy `N2 // p` là ra `r`. Vậy là có đủ cả 3 số nguyên tố để tự tính khóa giải mã.
- Lúc giải mã thì lớp nào bọc bên ngoài ta gỡ trước:
  - Đầu tiên ta tính khóa bí mật lớp ngoài `d2 = pow(e2, -1, (p - 1) * (r - 1))` rồi giải mã `c` để lấy lại `mid = pow(c, d2, N2)`. (Nhờ đề có điều kiện `r > q` nên `N1 < N2`, thành ra `mid < N1 < N2` không bị mất dữ liệu khi lấy dư cho `N2`).
  - Có `mid` rồi thì ta tính tiếp khóa bí mật lớp trong `d1 = pow(e1, -1, (p - 1) * (q - 1))`, giải mã `mid` để lấy lại `m = pow(mid, d1, N1)`.
- Cuối cùng ta viết đoạn code Python chạy lần lượt các bước trên và đổi số `m` sang chuỗi ký tự là ra `FLAG`:

```python
import sys, math
sys.set_int_max_str_digits(0)

N1 = 107510309534744242765023543809912567810389540130150627005806665129866819500008379119155081244155844060820553239747995056267234203634143453961293084451192454735337243903858406158872987039226357628786540847473402487776162194070031034229331555392531372111629797402725044072840397693757400998245311943577339521789
N2 = 125858417443692684026953995007497536970971197721528232249923924987473759336035157925380533085651293272255764831279591798705002495687680727690179347056056185682476495532284608571897078822368899098322219116673643318716036183503448035000762683564095872974980435016331979194132502330211854857172175091347525132913
e1 = 553687
e2 = 654011
c = 108336834413647601428914877995572708616508137320576754753990516270916921742660046816640531165355955032638451752485407432721391961878675739391096333151918919551114441651896407325610138403058506431641328936417078213539112078829933844533959213059684754121719776443555721263319112533957610145916132415576767988617

p = math.gcd(N1, N2)
q = N1 // p
r = N2 // p

d2 = pow(e2, -1, (p - 1) * (r - 1))
mid = pow(c, d2, N2)

d1 = pow(e1, -1, (p - 1) * (q - 1))
m = pow(mid, d1, N1)
print(m.to_bytes((m.bit_length() + 7) // 8, "big").decode())
```

## KẾT QUẢ
```text
W1{ch1ck3n_1s_d3lici0us_f8u34y7}
```
