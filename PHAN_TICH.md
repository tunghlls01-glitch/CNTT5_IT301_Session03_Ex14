# Phân tích và thiết kế: mã xác thực theo bộ đếm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `otp_value_v1(seed, counter, mod)` | Ba số nguyên `int`. Điều kiện đầu vào của hàm tính là `counter >= 0` và `mod >= 1`. | Số nguyên là phần dư của `seed` mũ `counter` khi chia cho `mod`. | `counter = 0` trả `1 % mod`. `mod = 1` trả `0`. Với `seed > mod`, lấy dư trước khi nhân. |
| `otp_value_v2(seed, counter, mod)` | Ba số nguyên `int`, cùng điều kiện với hàm 1. | Cùng số nguyên với hàm 1, tính bằng đệ quy chia đôi số mũ. | `counter = 0` trả `1 % mod`. `mod = 1` trả `0`. `seed > mod` vẫn tính đúng. Số mũ lớn được chia đôi qua từng lời gọi. |
| `otp_message(seed, counter, mod)` | Ba số nguyên `int`. | Chuỗi `str` chứa bộ đếm và mã đủ 6 chữ số, ví dụ `Mã xác thực lần 3: 000343`. | Nếu `counter < 0`, trả `Bộ đếm không hợp lệ.`. Nếu `mod < 1` hoặc `mod > 1_000_000`, trả `Cấu hình thiết bị không hợp lệ.`. Với bộ đếm lớn hợp lệ, dùng hàm 2. |

Hai hàm tính nhận đầu vào hợp lệ. `otp_message` thực hiện các kiểm tra trước khi gọi hàm tính. Khi `counter = 0` và `mod = 1`, kết quả là `0`, hiển thị thành `000000`.

## 2. Giải pháp 1

**Ý tưởng**

Bắt đầu với phần dư của 1 rồi nhân thêm một lần với `seed` ở mỗi vòng. Giữ phần dư sau mỗi phép nhân để số trung gian nhỏ mà vẫn có cùng phần dư cuối cùng.

**Minh họa trên ví dụ của đề**

Với `seed = 7`, `counter = 3`, `mod = 1_000_000`, kết quả sau từng vòng là `1 → 7 → 49 → 343`. Hàm trả `343`.

**Mã giả**

```text
result ← 1 % mod
seed ← seed % mod
Lặp counter lần
    result ← (result × seed) % mod
Trả về result
```

Giải pháp dùng vòng lặp. Hàm có một khung trên ngăn xếp lời gọi, nên bộ nhớ phụ là `O(1)`.

## 3. Giải pháp 2

**Ý tưởng**

Tính kết quả với số mũ bằng một nửa phần nguyên rồi dùng lại kết quả đó. Bình phương phần dư vừa tính và lấy dư. Nếu số mũ lẻ, nhân thêm một lần với `seed` rồi lấy dư.

**Minh họa trên ví dụ của đề**

Với `seed = 7`, `counter = 3`, `mod = 1_000_000`, số mũ đi xuống theo dãy `3 → 1 → 0`. Khi quay lên, mũ 0 trả `1`, mũ 1 trả `7`, mũ 3 lấy `7 × 7 × 7` rồi trả `343`.

**Mã giả**

```text
TÍNH(seed, counter, mod)
    Nếu counter = 0
        Trả về 1 % mod

    half ← TÍNH(seed, counter // 2, mod)
    result ← (half × half) % mod
    Nếu counter lẻ
        result ← (result × (seed % mod)) % mod
    Trả về result
```

**Ba câu hỏi kiểm tra đệ quy**

1. **Dừng khi nào?** Khi `counter = 0`, hàm trả `1 % mod`.
2. **Bài toán nhỏ đi thế nào?** Với `counter > 0`, `counter // 2` nhỏ hơn `counter` và dần về 0.
3. **Ghép kết quả thế nào?** Bình phương kết quả của bài toán con. Số mũ lẻ còn thiếu một thừa số `seed`, nên nhân thêm thừa số đó. Phép lấy dư giữ nguyên kết quả cuối theo quy tắc lấy dư của tích.

Với `counter >= 1`, độ sâu lớn nhất là `floor(log₂(counter)) + 2` khung, tính cả lời gọi đầu tiên và lời gọi dừng ở 0. Với `counter = 0` chỉ có một khung. Với `counter = 1_000_000_000` có 31 khung.

## 4. Đo thời gian và số lời gọi

Đo với `seed = 123457` và `mod = 999983`. Mỗi dòng lấy trung vị của 5 đợt `timeit`, mỗi đợt gọi hàm 1.000 lần, rồi chia cho 1.000 để ra số giây cho một lần gọi. Số lời gọi được đếm riêng, ngoài lúc đo thời gian. Một lời gọi ở giải pháp 1 có nghĩa là hàm vào một lần và dùng vòng lặp bên trong.

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số lời gọi GP1 | Số lời gọi GP2 |
|---:|---:|---:|---:|---:|
| 100 | 0,000006402 | 0,000001159 | 1 | 8 |
| 200 | 0,000013096 | 0,000001362 | 1 | 9 |
| 400 | 0,000037773 | 0,000002007 | 1 | 10 |
| 800 | 0,000040551 | 0,000001366 | 1 | 11 |
| 1.000.000 | Không đo | 0,000003100 | — | 21 |
| 1.000.000.000 | Không đo | 0,000003904 | — | 31 |

**Phiên bản Python và máy đo**  
CPython 3.14.6, Windows 11, Intel Core i7-13620H thế hệ 13. Các giá trị là số đo của phiên chạy trên máy này.

## 5. So sánh

Gọi `n` là `counter`. Đề giới hạn `mod` ở 1.000.000, nên các phép nhân và lấy dư được xét với kích thước số bị chặn.

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | `O(n)`, mỗi vòng có một phép nhân. | `O(log n)`, mỗi lời gọi giảm số mũ còn khoảng một nửa. |
| Bộ nhớ phụ, kể cả call stack (Big-O) | `O(1)`, chỉ giữ vài biến trong một lời gọi. | `O(log n)` do các lời gọi đệ quy đang chờ kết quả. |
| Kết quả đo | Với `n = 800`, khoảng 0,000040551 giây. | Với `n = 800`, khoảng 0,000001366 giây. Với `n = 1.000.000.000`, khoảng 0,000003904 giây. |
| Dễ đọc, dễ bảo trì | Vòng lặp ngắn, dễ chạy tay. | Cần hiểu điểm dừng, hai trường hợp chẵn lẻ và thứ tự trả kết quả. |
| Phù hợp với bối cảnh | Phù hợp với bộ đếm nhỏ và dùng để đối chiếu kết quả. | Phù hợp với bộ đếm lớn của bài, với 31 khung gọi ở lần thứ một tỷ. |

**Giải pháp được chọn và lý do**

`otp_message` dùng giải pháp 2. Với bộ đếm lớn nhất của bài, phép đo cho thấy thời gian thấp và ngăn xếp chỉ cần 31 khung. Bản mã trên máy in khớp cả 7 dòng mẫu và đạt 6/6 mục trong `kiem_tra.py`, gồm mục kiểm tra 5.000 và 1 tỷ trong giới hạn 2 giây.

## 6. Chạy tay

Dùng `seed = 3`, `counter = 13`, `mod = 1000`. Giải pháp 1 có 13 vòng. Giải pháp 2 gọi xuống theo dãy `13 → 6 → 3 → 1 → 0`. Cột giải pháp 2 ghi kết quả theo thứ tự quay lên từ mũ 0.

| Lời gọi / vòng | Giải pháp 1 | Giải pháp 2 |
|---:|---|---|
| 0 | Khởi tạo `result = 1`, còn 13 lượt. | `counter = 0` trả `1 % 1000 = 1`. |
| 1 | `(1 × 3) % 1000 = 3`, còn 12 lượt. | `counter = 1` nhận 1, tính `1 × 1 × 3`, trả 3. |
| 2 | `(3 × 3) % 1000 = 9`, còn 11 lượt. | `counter = 3` nhận 3, tính `3 × 3 × 3`, trả 27. |
| 3 | `(9 × 3) % 1000 = 27`, còn 10 lượt. | `counter = 6` nhận 27, tính `27 × 27`, trả 729. |
| 4 | `(27 × 3) % 1000 = 81`, còn 9 lượt. | `counter = 13` nhận 729. `(729 × 729) % 1000 = 441`. `(441 × 3) % 1000 = 323`. Trả 323. |
| 5 | `(81 × 3) % 1000 = 243`, còn 8 lượt. | — |
| 6 | `(243 × 3) % 1000 = 729`, còn 7 lượt. | — |
| 7 | `(729 × 3) % 1000 = 187`, còn 6 lượt. | — |
| 8 | `(187 × 3) % 1000 = 561`, còn 5 lượt. | — |
| 9 | `(561 × 3) % 1000 = 683`, còn 4 lượt. | — |
| 10 | `(683 × 3) % 1000 = 49`, còn 3 lượt. | — |
| 11 | `(49 × 3) % 1000 = 147`, còn 2 lượt. | — |
| 12 | `(147 × 3) % 1000 = 441`, còn 1 lượt. | — |
| 13 | `(441 × 3) % 1000 = 323`, còn 0 lượt. | — |

Cả hai giải pháp trả về `323`. Giải pháp 1 thực hiện **13 phép nhân**. Giải pháp 2 thực hiện **7 phép nhân**, gồm 4 phép bình phương và 3 phép nhân thêm ở các số mũ lẻ 1, 3, 13.
