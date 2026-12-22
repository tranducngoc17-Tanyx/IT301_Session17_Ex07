# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Danh sách ban đầu (6 chuyến, xếp theo giờ khởi hành):
`[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)]`

**Cây chia (`mid = len(a) // 2`):**
- Cấp 0: `[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)]`
  - Trái (3 phần tử): `[FT101(250), FT108(290), FT102(310)]`
    - Trái (1): `[FT101(250)]`
    - Phải (2): `[FT108(290), FT102(310)]`
      - Trái (1): `[FT108(290)]`
      - Phải (1): `[FT102(310)]`
  - Phải (3 phần tử): `[FT103(250), FT110(275), FT105(290)]`
    - Trái (1): `[FT103(250)]`
    - Phải (2): `[FT110(275), FT105(290)]`
      - Trái (1): `[FT110(275)]`
      - Phải (1): `[FT105(290)]`

**Các lần trộn của mã hiện tại (dùng `<`):**
1. Trộn `[FT108(290)]` và `[FT102(310)]` -> `[FT108(290), FT102(310)]` (`290 < 310`).
2. Trộn `[FT101(250)]` và `[FT108(290), FT102(310)]` -> `[FT101(250), FT108(290), FT102(310)]` (`250 < 290`).
3. Trộn `[FT110(275)]` và `[FT105(290)]` -> `[FT110(275), FT105(290)]` (`275 < 290`).
4. Trộn `[FT103(250)]` và `[FT110(275), FT105(290)]` -> `[FT103(250), FT110(275), FT105(290)]` (`250 < 275`).
5. Trộn `[FT101(250), FT108(290), FT102(310)]` và `[FT103(250), FT110(275), FT105(290)]`:
   - So sánh `FT101(250)` và `FT103(250)`: `250 < 250` là `False` -> lấy `FT103(250)` từ `right`.
   - So sánh `FT101(250)` và `FT110(275)`: `250 < 275` là `True` -> lấy `FT101(250)`.
   - So sánh `FT108(290)` và `FT110(275)`: `290 < 275` là `False` -> lấy `FT110(275)`.
   - So sánh `FT108(290)` và `FT105(290)`: `290 < 290` là `False` -> lấy `FT105(290)` từ `right`.
   - Còn lại `left`: `FT108(290), FT102(310)`.
   - Kết quả cuối cùng: `[FT103(250), FT101(250), FT110(275), FT105(290), FT108(290), FT102(310)]`.

## 2. Lần trộn đưa FT103 lên trước

`FT103` bị đưa lên trước `FT101` ở **lần trộn cuối cùng (lần trộn thứ 5)**, khi trộn hai nửa `[FT101(250), FT108(290), FT102(310)]` và `[FT103(250), FT110(275), FT105(290)]`.

Phép so sánh quyết định điều đó là `key(left[0]) < key(right[0])`, tức `250 < 250` cho kết quả `False`, nên nhánh `else` được thực thi và lấy phần tử bên phải (`FT103`) trước phần tử bên trái (`FT101`).

## 3. Tính ổn định và dấu so sánh

- **Tính ổn định (stability):** Một thuật toán sắp xếp ổn định là thuật toán giữ nguyên thứ tự tương đối ban đầu của các phần tử có khóa (`key`) bằng nhau.
- **Vì sao dấu `<` làm mất tính ổn định:** Trong vòng trộn, mọi phần tử ở mảng `left` đều đứng trước mọi phần tử ở mảng `right` trong mảng gốc. Khi `key(left[i]) == key(right[j])`, điều kiện `key(left[i]) < key(right[j])` cho kết quả `False`, khiến thuật toán rơi vào nhánh `else` và lấy `right[j]` trước `left[i]`, làm đảo ngược thứ tự ban đầu.
- **Bước cần tính ổn định:** Tại bước so sánh hai phần tử đầu của `left` và `right` trong vòng `while` của hàm trộn, cần dùng dấu `<=` (`if key(left[i]) <= key(right[j]):`) để khi khóa bằng nhau luôn ưu tiên lấy phần tử ở `left` trước.

## 4. Vì sao lỗi không lộ khi giá khác nhau

Khi mọi chuyến đều có giá khác nhau đôi một, không bao giờ xảy ra trường hợp `key(left[i]) == key(right[j])`. Khi đó, hai phép so sánh `<` và `<=` cho kết quả hoàn toàn giống nhau, nên thứ tự đầu ra không bị ảnh hưởng.

## 5. Lát cắt với k âm và cách sửa

- Với `k = -1`, `ranked[:k]` là `ranked[:-1]`, trả về toàn bộ danh sách `ranked` trừ phần tử cuối cùng (tức 5 chuyến đầu tiên: `['FT103', 'FT101', 'FT110', 'FT105', 'FT108']`).
- Với `k = 0`, `ranked[:0]` trả về list rỗng `[]`.
- **Cách sửa:** Kiểm tra ngay đầu hàm `cheapest(trips, k)`: nếu `k <= 0` thì trả về `[]` trước khi thực hiện sắp xếp và cắt lát.

## 6. Dùng sorted thay thế

Nếu dùng `sorted(trips, key=lambda t: t[1])` thay cho `merge_sort_by`, kết quả **vẫn giữ đúng** quy định cùng giá thì chuyến sớm trước. Vì hàm `sorted()` của Python sử dụng thuật toán **Timsort**, đây là một thuật toán sắp xếp **ổn định** (stable sort), nên các chuyến có cùng giá sẽ giữ nguyên thứ tự giờ khởi hành ban đầu trong `trips`.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

- **Độ phức tạp thời gian:** $O(n \log n)$ do `merge_sort_by` chia đôi mảng qua $\log n$ tầng và mỗi tầng trộn tốn $O(n)$.
- **Độ phức tạp bộ nhớ phụ:** $O(n)$ do các mảng con và mảng `result` được tạo mới trong quá trình chia và trộn.
- **Ý tưởng khi $k$ rất nhỏ (ví dụ $k = 3$) và $n$ lớn:** Không cần sắp xếp toàn bộ $n$ phần tử. Có thể dùng **min-heap** (hoặc **max-heap kích thước $k$**) với khóa là `(giá, chỉ_số_ban_đầu)` để giữ ổn định, hoặc thực hiện $k$ lần tìm phần tử nhỏ nhất, giúp giảm thời gian xuống $O(n \log k)$ hoặc $O(n \cdot k)$ thay vì $O(n \log n)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `k = 0` với `trips` mẫu | `[]` | `[]` |
| `k = 10` (lớn hơn số chuyến) với `trips` mẫu | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` |
| List rỗng `trips = []`, `k = 3` | `[]` | `[]` |
| Ba chuyến cùng giá `[("06:00", 200, "A"), ("08:00", 200, "B"), ("10:00", 200, "C")]`, `k = 2` | `['A', 'B']` | `['A', 'B']` |
