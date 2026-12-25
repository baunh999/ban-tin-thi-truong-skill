# Skill "Bản tin thị trường"

Skill cho Claude viết **Bản tin thị trường** dạng email HTML (tương thích Outlook) về giá đồng LME, nhôm LME, dầu WTI, dầu Brent, xăng dầu PVOIL (dự phòng Petrolimex) và tỷ giá USD/VND Vietcombank, dành cho chuyên viên mua hàng, trưởng phòng mua hàng và quản lý dự án cơ điện. Mỗi kỳ, skill cũng cập nhật web app "Bản tin thị trường" kèm phần "Triển vọng 7 ngày tới".

## Cài đặt

1. Tải file [`ban-tin-thi-truong.skill`](ban-tin-thi-truong.skill): mở file, bấm nút tải về (Download raw file).
2. Trên claude.ai, mở phần Skills trong cài đặt và tải file vừa tải về lên.
3. Trong một cuộc trò chuyện mới, gõ `ban-tin-thi-truong` hoặc nhờ "viết bản tin thị trường kỳ này".

## Nội dung

| Đường dẫn | Mô tả |
|---|---|
| `ban-tin-thi-truong.skill` | Gói skill để cài vào Claude |
| `ban-tin-thi-truong/SKILL.md` | Quy trình, nguồn giá, quy tắc viết |
| `ban-tin-thi-truong/assets/template.html` | Mẫu email HTML |
| `ban-tin-thi-truong/assets/webapp/index.html` | Giao diện web app |
| `ban-tin-thi-truong/references/data-json.md` | Cấu trúc dữ liệu của web app |

## Lưu ý

- Bước 7 của skill ghi sẵn link web app của người tạo. Người khác dùng skill sẽ không có quyền cập nhật trang đó. Muốn có trang riêng, nhờ Claude tạo trang mới từ `assets/webapp/index.html` rồi sửa slug và link trong `SKILL.md`.
- Skill không tự gửi email. Số liệu cần được đọc lại trước khi gửi.
- Bản tin chỉ mang tính tham khảo; giá thực tế khi mua hàng theo báo giá của nhà cung cấp.
