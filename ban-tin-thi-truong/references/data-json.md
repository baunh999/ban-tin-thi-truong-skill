# Cấu trúc data.json của web app

File JSON một đối tượng. Không đổi tên khóa: `index.html` đọc đúng các tên này.

```json
{
 "cap_nhat": "2026-12-23",
 "ky_tiep_theo": "2026-12-25",
 "ky": [ { ...một kỳ... } ]
}
```

- `cap_nhat`: ngày phát hành kỳ mới nhất, dạng YYYY-MM-DD.
- `ky_tiep_theo`: ngày phát hành dự kiến của kỳ sau (lịch thứ Hai, thứ Tư, thứ Sáu).
- `ky`: mảng các kỳ, cũ trước, mới sau. Chỉ thêm vào cuối, không sửa hay xóa kỳ cũ trừ khi người dùng yêu cầu.

## Một kỳ

| Khóa | Kiểu | Nội dung |
|---|---|---|
| `so` | chuỗi | Số kỳ 2 chữ số: "01", "02"... |
| `ngay` | chuỗi | Ngày phát hành, YYYY-MM-DD |
| `email` | chuỗi | Đường dẫn file email: "emails/YYYY-MM-DD.html" |
| `pvoil_ky` | chuỗi | Ngày áp dụng kỳ điều chỉnh giá xăng dầu đang dùng (PVOIL, hoặc Petrolimex khi dùng nguồn dự phòng), YYYY-MM-DD |
| `gia` | đối tượng | 10 khóa giá, xem bên dưới |
| `nguon_gia` | chuỗi | Nguồn và ngày lấy giá của từng nhóm số. Chỉ lưu để tra cứu, không hiển thị trong email hay trên trang |
| `tong_quan` | chuỗi | Đoạn tổng quan kỳ này |
| `tin` | mảng 3 | Mỗi tin: `tieu_de`, `noi_dung`, `link`, `nguon`, `y_nghia` (nội dung ô "Tin này có ý nghĩa gì với bạn") |
| `nhanh` | mảng ≤ 4 | Mỗi tin: `noi_dung`, `link`, `nguon` |
| `luu_y` | mảng chuỗi | Những điểm người dùng cần kiểm tra: số chưa đối chiếu, nguồn mâu thuẫn, ô thiếu, chuyển hợp đồng... Mảng rỗng nếu không có |
| `trien_vong` | đối tượng | Xem bên dưới |

### `gia`

10 khóa: `DONG`, `NHOM`, `WTI`, `BRENT`, `XANG95`, `XANG92`, `DO005`, `DO0001`, `USD_MUA`, `USD_BAN`. Mỗi khóa:

```json
{"nay": 11961, "ngay_nay": "2026-12-21", "truoc": 11866, "ngay_truoc": "2026-12-18", "m7": 11696, "ngay_m7": "2026-12-14"}
```

- Giá là number (11961, 84.34), không phải chuỗi "11.961". Không có số đáng tin thì để `null`.
- `ngay_*` là ngày của phiên giá (hoặc ngày áp dụng giá PVOIL / Petrolimex, hoặc ngày bảng Vietcombank), không phải ngày phát hành.
- Biểu đồ trên trang ghép các cặp (ngày, giá) của mọi kỳ, nên ngày phải đúng thì đường giá mới đúng.

### `trien_vong`

```json
{
 "ghi_chu": "Đây là nhận định..., không phải dự báo giá...",
 "muc": [
  {"mat_hang": "Xăng dầu trong nước", "xu_huong": "tang", "tin_cay": "Trung bình",
   "ly_do": "...", "theo_doi": "...", "link": "https://...", "nguon": "..."}
 ]
}
```

- `muc` có đúng 5 phần tử theo thứ tự: Xăng dầu trong nước; Dầu Brent, WTI; Đồng LME; Nhôm LME; USD/VND Vietcombank.
- `xu_huong`: `tang` (hiện "▲ Có thể tăng"), `giam` ("▼ Có thể giảm"), `di_ngang` ("↔ Đi ngang"), `kho_doan` ("? Khó đoán").
- `tin_cay`: "Thấp", "Trung bình" hoặc "Cao".
