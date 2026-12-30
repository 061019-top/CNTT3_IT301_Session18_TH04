# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem các bưu cục** | Không cần nhập thêm | Danh sách từng bưu cục kèm số lượng bưu phẩm: `<stt>. <tên>: <số lượng> bưu phẩm` | Nếu không có bưu cục nào thì không in dòng nào |
| **2. Nhận bưu phẩm** | `office_text` (`str`: số thứ tự bưu cục từ `1` đến `k`), `code` (`str`: `VP` + 4 chữ số, không phân biệt hoa thường), `time_text` (`str`: `HH:MM` từ `06:00` đến `21:00`) | Chuẩn hóa mã chữ hoa, thêm `(giờ, mã)` vào cuối bưu cục và in: `Đã nhận <MÃ> tại bưu cục <tên>` | Kiểm tra **đúng thứ tự** (Bẫy 4 — bưu cục sai báo trước dù mã/giờ cũng sai):<br>1. Sai bưu cục: `Lỗi: Bưu cục phải từ 1 đến <k>`<br>2. Sai dạng mã: `Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số`<br>3. Trùng mã ở bất kỳ bưu cục nào: `Lỗi: Mã bưu phẩm đã có: <MÃ>`<br>4. Sai dạng/khoảng giờ: `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`<br>5. Sớm hơn bưu phẩm cuối của bưu cục: `Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)` |
| **3. Xem bảng kê chung** | Không cần nhập thêm | In bảng kê chung `<stt>. <giờ> \| <mã>` (giữ nguyên dữ liệu gốc của từng bưu cục — Bẫy 3; cùng giờ bưu cục trước đi trước — Bẫy 1) và dòng `Tổng <n> bưu phẩm, <c> phép so sánh` | - Danh sách bưu cục rỗng hoặc mọi bưu cục đều rỗng (Bẫy 2): không có dòng bưu phẩm, in `Tổng 0 bưu phẩm, 0 phép so sánh`<br>- Chỉ 1 bưu cục (Bẫy 2): trả list mới độc lập với list của bưu cục đó, `0 phép so sánh` |
| **4. Xem bưu phẩm trong khung giờ** | `start_text`, `end_text` (`str`: `HH:MM` từ `06:00` đến `21:00`) | In các bưu phẩm có `start <= giờ <= end` (tính cả hai đầu) theo thứ tự bảng kê chung | - Sai định dạng/khoảng giờ: `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`<br>- `start > end`: `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`<br>- Không có bưu phẩm nào khớp: `Không có bưu phẩm trong khung giờ này` |
| **5. Thoát** | Chọn `"5"` | In `Tạm biệt!` và kết thúc chương trình | Nhập lựa chọn menu chính ngoài `"1"`–`"5"`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
Khởi tạo offices = make_offices()

LẶP VÔ HẠN:
    In menu chính (1–5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()

    NẾU choice == "1":
        Duyệt từng (index, (name, parcels)) trong offices:
            In f"{index}. {name}: {len(parcels)} bưu phẩm"

    NGƯỢC LẠI NẾU choice == "2":
        Đọc office_text, code, time_text
        THỬ:
            (added_code, office_name) = add_parcel(offices, office_text, code, time_text)
            In f"Đã nhận {added_code} tại bưu cục {office_name}"
        NẾU ValueError e:
            In "Lỗi: " + e

    NGƯỢC LẠI NẾU choice == "3":
        (rows, total_cmp) = merge_all(offices)
        NẾU rows khác rỗng: show_rows(rows)
        In f"Tổng {len(rows)} bưu phẩm, {total_cmp} phép so sánh"

    NGƯỢC LẠI NẾU choice == "4":
        Đọc start_text, end_text
        THỬ:
            rows = in_window(offices, start_text, end_text)
            NẾU rows rỗng: In "Không có bưu phẩm trong khung giờ này"
            NGƯỢC LẠI: show_rows(rows)
        NẾU ValueError e:
            In "Lỗi: " + e

    NGƯỢC LẠI NẾU choice == "5":
        In "Tạm biệt!"
        THOÁT VÒNG LẶP

    NGƯỢC LẠI:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật `merge_all(offices)`

1. Khởi tạo `manifest = []` và `total_comparisons = 0`.
2. Với mỗi bưu cục `(_, parcels)` theo đúng thứ tự trong `offices`:
   - Gọi `merge_two(manifest, parcels)`:
     - Dùng hai con trỏ `i = 0` (trên `left = manifest`) và `j = 0` (trên `right = parcels`), `merged = []`, `comparisons = 0`.
     - Trong khi `i < len(left)` và `j < len(right)`:
       - Tăng `comparisons += 1`.
       - Nếu `left[i][0] <= right[j][0]`: thêm `left[i]` vào `merged`, tăng `i += 1`.
       - Ngược lại: thêm `right[j]` vào `merged`, tăng `j += 1`.
     - Nối phần còn lại `left[i:]` và `right[j:]` vào `merged`.
     - Trả về `(merged, comparisons)`.
   - Cập nhật `manifest = merged` và `total_comparisons += comparisons`.
3. Trả về `(manifest, total_comparisons)`.

### Lưu đồ `merge_all` và `merge_two`

```text
[Bắt đầu merge_all(offices)]
          │
          ▼
manifest = [], total_cmp = 0
          │
          ▼
 Còn bưu cục (_, parcels)? ──(Không)──▶ [Trả (manifest, total_cmp)]
          │ (Có)
          ▼
  ┌──────────────────────────────────────────────────────┐
  │ merge_two(left = manifest, right = parcels):         │
  │ i = 0, j = 0, merged = [], cmp = 0                   │
  │   ┌──▶ i < len(left) và j < len(right)? ──(Không)──┐ │
  │   │             │ (Có)                             │ │
  │   │             ▼                                  │ │
  │   │         cmp += 1                               │ │
  │   │     left[i][0] <= right[j][0]?                 │ │
  │   │       ├──(Đúng)──▶ merged.append(left[i]); i++ │ │
  │   │       └──(Sai)───▶ merged.append(right[j]); j++│ │
  │   └────────────────────────────────────────────────┘ │
  │                     ◀────────────────────────────────┘
  │ Nối left[i:] và right[j:] vào merged                 │
  └──────────────────────────────────────────────────────┘
          │
          ▼
manifest = merged; total_cmp += cmp
          │
          └──────────────────────▶ (Quay lại kiểm tra bưu cục tiếp theo)
```

### Chạy tay trên dữ liệu mẫu `make_offices()`

Dữ liệu ban đầu:
- Bưu cục 1 (**Cầu Giấy**): `[("07:10", "VP1001"), ("08:40", "VP1004"), ("10:05", "VP1007")]`
- Bưu cục 2 (**Hà Đông**): `[("07:10", "VP1002"), ("09:00", "VP1005")]`
- Bưu cục 3 (**Long Biên**): `[("06:55", "VP1003"), ("08:40", "VP1006"), ("11:30", "VP1008")]`

1. **Sau bưu cục 1 (Cầu Giấy):** `merge_two([], Cầu Giấy)`
   - `left` rỗng nên vòng `while` không chạy (`0` phép so sánh), nối `Cầu Giấy` vào `merged`.
   - Kết quả: `[VP1001(07:10), VP1004(08:40), VP1007(10:05)]`
   - Tổng phép so sánh tích lũy: **`0`**.
2. **Sau bưu cục 2 (Hà Đông):** `merge_two(manifest_1, Hà Đông)`
   - Lần 1: `07:10 <= 07:10` (Đúng) → lấy `VP1001` (`i = 1`).
   - Lần 2: `08:40 <= 07:10` (Sai) → lấy `VP1002` (`j = 1`).
   - Lần 3: `08:40 <= 09:00` (Đúng) → lấy `VP1004` (`i = 2`).
   - Lần 4: `10:05 <= 09:00` (Sai) → lấy `VP1005` (`j = 2`, hết `Hà Đông`).
   - Nối phần dư `left[2:]` là `VP1007(10:05)`.
   - Bước này tốn `4` phép so sánh → Tổng phép so sánh tích lũy: **`4`**.
   - Kết quả: `[VP1001(07:10), VP1002(07:10), VP1004(08:40), VP1005(09:00), VP1007(10:05)]`.
3. **Sau bưu cục 3 (Long Biên):** `merge_two(manifest_2, Long Biên)`
   - Lần 1: `07:10 <= 06:55` (Sai) → lấy `VP1003` (`j = 1`).
   - Lần 2: `07:10 <= 08:40` (Đúng) → lấy `VP1001` (`i = 1`).
   - Lần 3: `07:10 <= 08:40` (Đúng) → lấy `VP1002` (`i = 2`).
   - Lần 4: `08:40 <= 08:40` (Đúng) → lấy `VP1004` (`i = 3`).
   - Lần 5: `09:00 <= 08:40` (Sai) → lấy `VP1006` (`j = 2`).
   - Lần 6: `09:00 <= 11:30` (Đúng) → lấy `VP1005` (`i = 4`).
   - Lần 7: `10:05 <= 11:30` (Đúng) → lấy `VP1007` (`i = 5`, hết `manifest_2`).
   - Nối phần dư `right[2:]` là `VP1008(11:30)`.
   - Bước này tốn `7` phép so sánh → Tổng phép so sánh tích lũy: `4 + 7 =` **`11`**.
   - Kết quả cuối: `[VP1003(06:55), VP1001(07:10), VP1002(07:10), VP1004(08:40), VP1006(08:40), VP1005(09:00), VP1007(10:05), VP1008(11:30)]`.

## 4. Quy định cùng giờ

Hai yếu tố kết hợp giúp bảo đảm quy định **"cùng giờ thì bưu cục đứng trước trong danh sách đi trước"** (và thứ tự luôn cố định giữa các lần in):
1. **Thứ tự trộn tuần tự:** `merge_all` luôn trộn từ bưu cục 1 đến bưu cục `k`. Ở bước trộn bưu cục thứ `t`, mọi bưu phẩm đã nằm trong `left = manifest` đều thuộc các bưu cục `1 .. t-1`, còn mọi bưu phẩm trong `right = parcels` thuộc bưu cục `t`.
2. **Điều kiện `<=` trong `merge_two`:** Khi gặp `left[i][0] == right[j][0]` (cùng giờ), phép so sánh `left[i][0] <= right[j][0]` trả về `True`, buộc hàm lấy `left[i]` (thuộc bưu cục đứng trước) đưa vào kết quả trước `right[j]`. Nhờ tính tất định này, mọi bưu phẩm cùng giờ giữ đúng thứ tự bưu cục (như `VP1001` Cầu Giấy trước `VP1002` Hà Đông ở `07:10`, và `VP1004` Cầu Giấy trước `VP1006` Long Biên ở `08:40`).

## 5. Chi phí khi có k bưu cục

- **Phân tích số phần tử được chép khi trộn lần lượt ($k$ bưu cục, mỗi bưu cục $m$ bưu phẩm):**
  - Bưu cục 1 trộn với `[]`: chép $m$ phần tử.
  - Bưu cục 2 trộn vào mảng độ dài $m$: chép $2m$ phần tử.
  - ...
  - Bưu cục $k$ trộn vào mảng độ dài $(k - 1)m$: chép $km$ phần tử.
  - Tổng số phần tử được chép qua $k$ bước là:
    $$m(1 + 2 + 3 + \dots + k) = \frac{k(k + 1)}{2} \cdot m \approx \frac{k^2 \cdot m}{2}$$
  - (Nếu bỏ bước trộn rỗng đầu tiên thì từ bước 2 đến $k$ vẫn là $m(2 + 3 + \dots + k) = \frac{(k^2 + k - 2)}{2} m \approx \frac{k^2 \cdot m}{2}$). Độ phức tạp thời gian là $O(k^2 m)$.
- **Gợi ý cách trộn khác tốn ít chi phí hơn:**
  - **Trộn chia đôi theo cặp (Divide-and-Conquer / Bottom-up Pairwise Merge):** Thay vì dồn tuyến tính vào một mảng ngày càng phình to, ta ghép cặp trộn từng đôi `(BC1, BC2)`, `(BC3, BC4)`, ..., rồi tiếp tục trộn kết quả theo từng tầng cây nhị phân cho tới khi còn 1 danh sách duy nhất (luôn giữ nhánh trái ở `left` để bảo toàn quy định cùng giờ). Khi đó chỉ qua $\lceil \log_2 k \rceil$ tầng, mỗi tầng chép tổng cộng $km$ phần tử, nên tổng số phần tử chép giảm từ $O(k^2 m)$ xuống còn **$O(k \cdot m \cdot \log k)$**.
  - *(Hoặc dùng **k-way merge với min-heap kích thước $k$**: mỗi phần tử trong heap lưu `(giờ, chỉ_số_bưu_cục, chỉ_số_trong_bưu_cục, mã)` để giữ đúng thứ tự bưu cục khi cùng giờ; mỗi phần tử chỉ được chép vào mảng kết quả đúng 1 lần, tổng chi phí thời gian $O(k \cdot m \cdot \log k)$).*
