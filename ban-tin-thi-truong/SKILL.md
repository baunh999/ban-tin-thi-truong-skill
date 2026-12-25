---
name: ban-tin-thi-truong
description: Viết "Bản tin thị trường" dạng email HTML (tương thích Outlook, nhận diện Ricons) về giá đồng LME, nhôm LME, dầu WTI, dầu Brent, xăng dầu PVOIL và tỷ giá USD/VND Vietcombank, cho chuyên viên mua hàng, trưởng phòng mua hàng và quản lý dự án cơ điện (M&E), rồi cập nhật kỳ mới lên web app "Bản tin thị trường" (artifact trên claude.ai) kèm phần "Triển vọng 7 ngày tới". Phát hành 2 ngày một lần. Dùng skill này mỗi khi người dùng nhờ viết, cập nhật, chạy kỳ mới hoặc làm lại bản tin thị trường, bản tin giá vật tư, bản tin giá kim loại / dầu / tỷ giá, trang web bản tin, email cập nhật giá đồng nhôm cho phòng mua hàng, kể cả khi không nhắc chữ "skill" hay chữ "bản tin".
---

# Bản tin thị trường

Skill này tạo một email HTML ngắn, đọc trong khoảng 2 phút, giúp đội mua hàng cơ điện biết giá nguyên liệu đầu vào đang đi về đâu và cần làm gì với thông tin đó.

## Người đọc và điều họ cần

Người đọc là chuyên viên mua hàng vật tư thiết bị cơ điện, trưởng phòng mua hàng cơ điện và quản lý dự án cơ điện. Họ bận, đọc trên Outlook, thường trên điện thoại. Họ không cần phân tích vĩ mô; họ cần biết:

- Giá đồng, nhôm, dầu, tỷ giá đang ở đâu và thay đổi bao nhiêu.
- Thay đổi đó ảnh hưởng tới vật tư nào họ đang mua.
- Có việc gì nên cân nhắc làm ngay không (xin báo giá sớm, hỏi hiệu lực báo giá, chốt tỷ giá...).

Mọi câu trong bản tin phải phục vụ một trong ba điều trên. Câu nào không phục vụ thì bỏ.

## Quy trình mỗi kỳ

### Bước 1. Xác định mốc thời gian

- Ngày phát hành: hôm nay.
- Giá kỳ này: phiên giao dịch gần nhất đã có giá chốt. LME và giá dầu thường chưa có số của ngày hôm nay, nhất là sáng thứ Hai, nên thường là phiên hôm trước hoặc thứ Sáu. Tỷ giá Vietcombank lấy bảng sáng hôm nay.
- Giá kỳ trước: ưu tiên lấy đúng con số đã đăng trong bản tin kỳ trước. Nếu không có file kỳ trước, lấy phiên giao dịch thứ 2 trước phiên kỳ này (ví dụ kỳ này dùng phiên thứ Sáu 18/12 thì kỳ trước là thứ Tư 16/12). Không so một phiên với chính nó, vì phần trăm thay đổi sẽ luôn bằng 0.
- Tin kỳ này: từ sau ngày phát hành kỳ trước tới nay.
- Mốc 7 ngày trước: tính từ ngày của giá kỳ này lùi 7 ngày (ví dụ kỳ này dùng phiên thứ Sáu 18/12 thì mốc là thứ Sáu 11/12; tỷ giá Vietcombank sáng thứ Hai 21/12 thì mốc là sáng thứ Hai 14/12). Nếu ngày đó sàn nghỉ, dùng phiên giao dịch liền trước và ghi rõ ngày. So 7 ngày giúp người đọc thấy xu hướng cả tuần, không chỉ biến động 2 phiên.
- Tìm số liệu kỳ trước theo thứ tự:
  1. Web app (xem Bước 7): đọc `data.json` của artifact. Kỳ cuối trong mảng `ky` là kỳ trước; số kỳ mới = số kỳ cuối + 1. Đây là nguồn chính, vì thư mục làm việc của mỗi lần chạy thường trống.
  2. File bản tin kỳ trước trong thư mục làm việc (`ban-tin-thi-truong-YYYY-MM-DD.html`).
  3. Không có cả hai: coi đây là Số 01 và tự tra giá kỳ trước.
- Nếu kỳ cuối trong `data.json` đã có ngày phát hành là hôm nay, dừng lại và báo người dùng, trừ khi họ yêu cầu làm lại.
- Riêng 4 dòng xăng dầu PVOIL, "kỳ trước" luôn là kỳ điều chỉnh giá PVOIL liền trước kỳ đang áp dụng (xem Bước 2), không phải giá trong bản tin trước. Chưa có kỳ điều chỉnh mới thì giữ nguyên số liệu nhóm này như kỳ cuối, trừ khi kỳ cuối còn ô trống: khi đó tra lại để bổ sung. Các quy tắc này cũng áp dụng khi phải lấy giá từ Petrolimex.

### Bước 2. Thu thập giá

Lấy theo thứ tự ưu tiên trong bảng. Chỉ chuyển sang nguồn dự phòng khi nguồn chính không truy cập được hoặc không có số của ngày cần lấy.

| Dữ liệu | Nguồn chính | Nguồn dự phòng |
|---|---|---|
| Đồng LME, nhôm LME (USD/tấn, giá cash settlement) | Trang LME, mục Price graphs: đồng https://www.lme.com/metals/non-ferrous/lme-copper#Price+graphs, nhôm https://www.lme.com/metals/non-ferrous/lme-aluminium#Price+graphs | Westmetall (westmetall.com, đăng lại giá LME cash settlement), Reuters, Bloomberg |
| Dầu WTI, dầu Brent (USD/thùng, giá đóng cửa phiên gần nhất) | OilPrice.com: https://oilprice.com/oil-price-charts/ | Sàn niêm yết chính thức để đối chiếu: WTI trên CME Group / NYMEX (https://www.cmegroup.com/markets/energy/crude-oil/light-sweet-crude.html), Brent trên ICE Futures Europe (https://www.ice.com/products/219/Brent-Crude-Futures); sau đó Reuters, EIA (eia.gov) |
| USD/VND mua vào (chuyển khoản), bán ra | vietcombank.com.vn | Không dùng nguồn khác |
| Giá bán lẻ xăng E10 RON 95-III, E5 RON 92-II, dầu DO 0,05S-II, DO 0,001S-V (đồng/lít) | https://www.pvoil.com.vn/tin-gia-xang-dau | Petrolimex: https://www.petrolimex.com.vn/index.html (bảng "Giá bán lẻ xăng dầu", cột Vùng 1), chỉ khi trang PVOIL không lấy được giá |

Quy tắc số liệu, vì người đọc có thể dùng số này khi làm việc với nhà cung cấp:

- Mỗi con số phải có nguồn và ngày lấy giá, ghi trong trường `nguon_gia` của `data.json` (gọi là "dòng nguồn" ở các quy tắc bên dưới). Không hiển thị dòng này trong email hay trên web app: người dùng đã yêu cầu bỏ.
- Không tìm được số đáng tin thì để ô trống, ghi "chưa có dữ liệu". Không ước đoán, không nội suy, không lấy số từ trang không rõ nguồn.
- Tỷ giá chỉ lấy từ Vietcombank. Không lấy được thì ghi "chưa cập nhật".
- Giá xăng dầu trong nước: luôn mở trang PVOIL trước. Khi trang PVOIL không mở được, chặn truy cập, hoặc chưa có giá của kỳ điều chỉnh đang áp dụng, lấy giá từ trang chủ Petrolimex (https://www.petrolimex.com.vn/index.html), mục "Giá bán lẻ xăng dầu" ở góc trên bên phải. Không dùng giá tối đa của liên Bộ để thay thế. Khi dùng Petrolimex:
  - Lấy cột **Vùng 1**, không lấy Vùng 2. Lấy đúng tên hàng: Xăng E10 RON 95-III (không phải RON 95-V), Xăng E5 RON 92-II, DO 0,05S-II, DO 0,001S-V.
  - Kiểm tra dòng "Giá của Petrolimex cập nhật lúc..." trùng kỳ điều chỉnh đang áp dụng. Ngày cũ hơn thì không dùng.
  - Trang này tải bảng giá bằng JavaScript nên `curl` hoặc WebFetch không thấy giá. Mở bằng trình duyệt (Playwright), đặt `timezoneId: 'Asia/Ho_Chi_Minh'` để giờ cập nhật hiện đúng giờ Việt Nam, chờ chữ "Vùng 1" xuất hiện rồi đọc bảng. Phiên chạy trên cloud cần cho phép `www.petrolimex.com.vn`, `portals.petrolimex.com.vn`, `files.petrolimex.com.vn` và `cdnjs.cloudflare.com`.
  - Trang Petrolimex không có cột chênh lệch. Giá kỳ trước và giá 7 ngày trước lấy từ `data.json` theo ngày áp dụng; không có thì để trống. Nếu giá kỳ trước là của PVOIL, ghi rõ trong dòng nguồn là đang so hai hệ thống khác nhau.
  - Ghi "giá Petrolimex, vùng 1" dưới tên từng mặt hàng lấy từ nguồn này trong email, và ghi trong `nguon_gia`, `luu_y`. Nếu cả 4 mặt hàng lấy từ Petrolimex, đổi chữ "PVOIL" ở dòng tiêu đề nhóm thành "Petrolimex, vùng 1".
  - Nếu cả hai trang không mở được, có thể dùng ảnh chụp trang do người dùng gửi, hoặc giá trên báo ghi rõ là của PVOIL hay Petrolimex kèm ngày áp dụng, và báo cho người dùng. Không có thì ghi "chưa có dữ liệu".
- Kỳ giá xăng dầu trong nước: Giá kỳ này là kỳ điều chỉnh gần nhất (thường 15:00 thứ Năm); ghi rõ ngày áp dụng. "So kỳ trước" của nhóm này là so với kỳ điều chỉnh giá trước, tính từ cột chênh lệch trên trang PVOIL (giá kỳ trước = giá hiện tại trừ chênh lệch). "So 7 ngày trước" lấy giá đang áp dụng đúng ngày cách đây 7 ngày, chọn ngày ở ô "Thời gian" trên trang PVOIL. Vì giá điều chỉnh hằng tuần, con số này thường trùng giá kỳ điều chỉnh trước; vẫn phải kiểm tra, vì có tuần điều chỉnh bất thường.
- Đồng, nhôm dùng giá **cash settlement** (LME Official Settlement Price), không dùng giá 3-month. Trang LME công khai có thể chỉ hiện giá 3-month closing trễ một ngày; đừng điền số đó vào bảng, vì hai loại giá có thể lệch nhau hàng trăm USD/tấn. Nếu trang LME không có giá cash settlement, lấy từ Westmetall (bảng đăng lại LME cash settlement) và ghi rõ trong dòng nguồn.
- WTI, Brent: đọc giá trên OilPrice.com (bảng giá và biểu đồ ở trang oil-price-charts). Trang này hiện giá đang giao dịch, cập nhật liên tục và có thể trễ vài phút, nên không lấy số đang nhảy trong phiên: lấy giá đóng cửa (previous close / last close) của phiên gần nhất, ghi rõ ngày của phiên đó. Đây là giá hợp đồng tương lai tháng gần nhất, WTI niêm yết trên CME/NYMEX (mã CL), Brent trên ICE Futures Europe. Nếu OilPrice.com không hiện rõ giá đóng cửa, lấy giá settlement trên trang CME hoặc ICE. Ghi rõ tháng hợp đồng nếu kỳ này hợp đồng gần nhất vừa đáo hạn (giá có thể nhảy do chuyển hợp đồng, không phải do thị trường). S&P Global vẫn là nguồn tin tức về dầu, không phải nguồn giá.
- Đồng, nhôm: luôn mở trang LME trước. Chỉ dùng Westmetall hoặc nguồn khác khi trang LME không mở được, không hiện giá của phiên cần lấy, hoặc yêu cầu đăng nhập; khi đó ghi rõ nguồn thay thế trong dòng nguồn.
- Tính % thay đổi từ chính các số đã lấy, làm tròn 1 chữ số thập phân. Riêng tỷ giá USD/VND làm tròn 2 chữ số ở cả hai cột so sánh (ví dụ ▲ 0,04%), vì tỷ giá thường chỉ đổi vài chục đồng, làm tròn 1 chữ số sẽ ra 0,0% và che mất hướng thay đổi.
- Nếu không mở được trang nguồn mà chỉ thấy số qua kết quả tìm kiếm, chỉ dùng số khi có ít nhất 2 nguồn khớp nhau hoặc nguồn ghi rõ ngày, và báo cho người dùng biết số nào chưa đối chiếu trực tiếp trên trang gốc.
- Nếu hai phiên liên tiếp ra cùng một giá (như nhôm 2.925 cả hai ngày), kiểm tra lại vì có thể đã lấy nhầm cùng một dòng.

### Bước 3. Tìm và chọn tin

Nguồn tin, theo thứ tự ưu tiên: IEA (iea.org/news), S&P Global Commodity Insights (https://www.spglobal.com/energy/en/news-research/latest-news), Reuters. Tin tiếng Anh dịch sang tiếng Việt.

Chọn đúng **3 tin chính** và **tối đa 4 tin nhanh**. Một tin đáng chọn khi trả lời được "người mua cáp, máng cáp, ống, thiết bị nhập khẩu có cần biết điều này không?". Ưu tiên:

1. Biến động giá lớn hoặc kéo dài của đồng, nhôm, dầu, tỷ giá, kèm nguyên nhân.
2. Sự kiện cung cầu có thể đẩy giá trong vài tuần tới: mỏ đồng đóng cửa, thuế quan, quyết định của OPEC+, tồn kho LME, chính sách của Fed hoặc Ngân hàng Nhà nước.
3. Thay đổi về logistics, cước vận chuyển, chính sách nhập khẩu tại Việt Nam.

Bỏ qua: tin chỉ liên quan tới nhà đầu tư tài chính, tin dự báo dài hạn nhiều năm, tin trùng nội dung, tin cũ hơn kỳ trước (trừ khi có diễn biến mới).

Nếu kỳ này ít tin đáng chọn, viết ít tin hơn còn hơn chèn tin kém liên quan. Ghi rõ với người dùng khi làm vậy.

### Bước 4. Viết nội dung

Bản tin có đúng 5 phần, theo thứ tự:

**1. Lời chào và giới thiệu.** Giữ nguyên từng chữ, không sửa:

> Chào anh chị,
>
> Đây là bản tin thị trường dành cho chuyên viên mua hàng và quản lý dự án cơ điện. Mỗi kỳ, chúng tôi tóm tắt biến động giá đồng, nhôm LME, giá dầu và tỷ giá USD, kèm những điểm cần lưu ý khi lên kế hoạch mua vật tư.

**2. Bảng giá tóm tắt.** 10 dòng: Đồng LME, Nhôm LME, Dầu WTI, Dầu Brent, nhóm giá bán lẻ trong nước của PVOIL (Xăng E10 RON 95-III, Xăng E5 RON 92-II, Dầu DO 0,05S-II, Dầu DO 0,001S-V), USD/VND mua vào, USD/VND bán ra. Cột: giá kỳ trước, giá kỳ này, so kỳ trước, so 7 ngày trước. Không ghi chú nguồn dưới bảng. Cột "Kỳ trước" ghi đúng con số dùng để tính "So kỳ trước" (với xăng dầu PVOIL là giá kỳ điều chỉnh trước), để người đọc tự kiểm tra được phép tính.

**3. Tổng quan kỳ này.** Một đoạn 2–3 câu: nói tin lớn nhất kỳ, rồi nhắc tên 2 tin chính còn lại.

**4. 3 tin chính.** Mỗi tin gồm:
- Tiêu đề ngắn, nói thẳng nội dung (ví dụ "Giá đồng tăng lên mức cao nhất 3 tháng", không viết "Biến động đáng chú ý trên thị trường kim loại").
- 2–3 câu: chuyện gì xảy ra, con số chính, nguyên nhân.
- Nguồn có link.
- Ô **"Tin này có ý nghĩa gì với bạn"**: 2–3 câu. Nêu tác động lên vật tư cụ thể, rồi gợi ý việc nên cân nhắc. Gợi ý luôn ở dạng "nên cân nhắc", "nên hỏi", không khẳng định giá chắc chắn lên hay xuống, không khuyên "mua ngay" hay "chờ giảm". Lý do: dự báo giá hàng hóa ngắn hạn thường sai, và bản tin gửi cả phòng có thể bị dùng làm căn cứ quyết định mua.

**5. Tin nhanh.** Tối đa 4 tin, mỗi tin 1–2 câu, có nguồn. Luôn có đúng 1 tin gộp về kim loại quý (vàng và bạc), tính trong 4 tin: giá vàng và giá bạc (USD/ounce) cùng mức thay đổi so với 7 ngày trước, kèm nguyên nhân chính nếu nguồn có nêu. Nguồn: Reuters, Kitco, CME/COMEX (bạc). Nếu nguồn lệch nhau, ghi khoảng giá thay vì chọn một số.

Không có phần nào khác. Không thêm mẹo AI, video, lời kết dài.

Bảng nối nguyên liệu với vật tư, dùng cho ô "Tin này có ý nghĩa gì với bạn":

| Nguyên liệu | Vật tư cơ điện chịu ảnh hưởng |
|---|---|
| Đồng | Cáp điện, dây điện, busway, thanh cái (busbar), ống đồng điều hòa, cuộn dây máy biến áp, động cơ |
| Nhôm | Thang máng cáp, ống gió, vỏ tủ điện, cáp nhôm, tản nhiệt, khung giá đỡ |
| Dầu WTI, Brent | Cước vận chuyển, ống nhựa PVC/HDPE/PPR, vỏ cáp (PVC, XLPE), sơn, vật liệu cách nhiệt |
| Xăng, dầu DO trong nước | Cước vận chuyển nội địa, phí giao hàng tới công trường, dầu chạy máy phát khi chạy thử và nghiệm thu, xe máy thi công |
| Bạc | Tiếp điểm trong CB, contactor, relay, công tắc; tấm pin năng lượng mặt trời |
| Tỷ giá USD | Thiết bị nhập khẩu (chiller, AHU, máy bơm, máy phát, MBA, thiết bị PCCC, thiết bị điện nhẹ), hợp đồng ký giá USD |

Ví dụ ô "Tin này có ý nghĩa gì với bạn" đạt yêu cầu:

> Giá đồng tăng 4,2% trong 7 ngày. Báo giá cáp điện và ống đồng điều hòa thường theo giá đồng sau 2–4 tuần. Nếu dự án sắp đặt hàng cáp, nên cân nhắc xin báo giá sớm và hỏi nhà cung cấp thời hạn hiệu lực báo giá.

Khi phần tổng quan, tin chính hoặc tin nhanh nhắc tới mức thay đổi giá, dùng cùng mốc với bảng giá (so kỳ trước hoặc so 7 ngày trước), để con số trong bài khớp với bảng. Chỉ dùng mốc khác (ví dụ 30 ngày) khi nó là ý chính của tin, và ghi rõ ngày của mốc đó.

### Giọng văn

- Câu đầy đủ chủ ngữ, vị ngữ. Từ đơn giản, quen thuộc với dân kỹ thuật và mua hàng.
- Giữ tiếng Anh cho thuật ngữ chuyên môn: LME, cash settlement, WTI, Brent, OPEC+, Fed, busway, busbar, chiller, AHU, BOQ.
- Không dùng emoji, không dùng từ cảm thán hoặc quảng cáo ("bùng nổ", "cực sốc", "đáng kinh ngạc").
- Phân biệt sự thật và nhận định: số liệu và sự kiện ghi theo nguồn; nhận định của chuyên gia ghi rõ ai nói ("theo IEA...").
- Định dạng số kiểu Việt Nam: 9.850 USD/tấn, 25.430 VND, +1,2%.
- Tổng độ dài phần chữ (không tính bảng giá) khoảng 350–500 từ.

### Bước 5. Dựng file HTML

Dùng mẫu `assets/template.html`. Đọc chú thích trong mẫu để biết khối nào lặp lại và cách tô màu.

- Mẫu dùng bảng (table) và CSS inline để Outlook hiển thị đúng. Giữ nguyên cách dựng này; không chuyển sang flexbox, grid, CSS ngoài hay JavaScript, vì Outlook bỏ qua chúng.
- Màu thay đổi giá theo góc nhìn người mua: giá tăng là bất lợi nên tô đỏ (`#C0392B`, mũi tên ▲); giá giảm tô xanh lá (`#1E8449`, ▼); không đổi tô xám (`#6B7280`, ■). Riêng tỷ giá USD/VND cũng theo quy tắc này (USD tăng là bất lợi cho hàng nhập khẩu).
- Ô thiếu dữ liệu: ghi "chưa có dữ liệu" màu xám.
- Mỗi dòng giá có nút **"Xem biểu đồ giá"** mở trang biểu đồ giá lịch sử của nguồn. Email không chạy được biểu đồ tương tác (Outlook chặn JavaScript), nên nút dẫn sang trang của nguồn. Hai dòng USD/VND dùng chung một link. Bốn dòng xăng dầu PVOIL dùng một nút chung "Xem lịch sử giá" ở dòng tiêu đề nhóm.

  | Dòng | Link ưu tiên | Link thay thế |
  |---|---|---|
  | Đồng LME | https://www.lme.com/metals/non-ferrous/lme-copper#Price+graphs | https://www.westmetall.com/en/markdaten.php?action=table&field=LME_Cu_cash |
  | Nhôm LME | https://www.lme.com/metals/non-ferrous/lme-aluminium#Price+graphs | https://www.westmetall.com/en/markdaten.php?action=table&field=LME_Al_cash |
  | Dầu WTI | https://oilprice.com/oil-price-charts/ | https://www.cmegroup.com/markets/energy/crude-oil/light-sweet-crude.html |
  | Dầu Brent | https://oilprice.com/oil-price-charts/ | https://www.ice.com/products/219/Brent-Crude-Futures |
  | USD/VND | Trang tỷ giá trên vietcombank.com.vn có tra cứu theo ngày | Không dùng nguồn khác |
  | Xăng dầu PVOIL (một nút chung cho cả nhóm, chữ "Xem lịch sử giá") | https://www.pvoil.com.vn/tin-gia-xang-dau | https://www.petrolimex.com.vn/index.html (đổi chữ trên nút thành "Xem giá Petrolimex", vì trang này chỉ có giá hiện hành) |

  Mỗi kỳ, mở thử từng link trước khi gắn vào nút. Chỉ gắn link đã mở được và có biểu đồ hoặc bảng giá lịch sử. Nếu link ưu tiên lỗi, thử link thay thế. Nếu cả hai lỗi, xóa nút của dòng đó và báo cho người dùng. Không tự đoán hoặc tự tạo đường link, vì nút dẫn tới trang lỗi làm người đọc mất tin vào bản tin. Nếu trang đã đổi địa chỉ, dùng địa chỉ mới đã mở được và báo cho người dùng để cập nhật bảng này.
- Font chữ là Roboto (Google Fonts), dự phòng Arial. Giữ nguyên khai báo font trong mẫu: Gmail, Apple Mail và điện thoại hiện Roboto; Outlook trên máy tính không tải font web nên tự chuyển sang Arial (mẫu đã có đoạn chặn để Outlook không rơi về Times New Roman). Chữ logo "RICONS" giữ kiểu serif.
- Màu chủ đạo là xanh #106EBE (đầu thư, tiêu đề bảng, nhãn mục, link), đầu thư và chân thư dùng cùng một nền (chuyển màu từ #0B4F8A sang #106EBE, Outlook hiện một màu #106EBE), bản đậm #0B4F8A cho tiêu đề tin, màu nhấn cyan #4FC3E8. Đã có sẵn trong mẫu, không tự đổi.
- Logo hiện tạm là chữ "RICONS". Khi có file logo, thay khối chữ bằng thẻ `<img>`.

Lưu file vào thư mục làm việc hiện tại với tên `ban-tin-thi-truong-YYYY-MM-DD.html`.

### Bước 6. Kiểm tra và báo cho người dùng

Trước khi giao, tự kiểm tra:

- [ ] Lời chào đúng từng chữ.
- [ ] Đủ 10 dòng giá, mỗi số có nguồn và ngày trong `nguon_gia`, không có dòng ghi chú nguồn dưới bảng; % thay đổi tính đúng từ số đã ghi; màu đúng chiều.
- [ ] Đúng 3 tin chính, mỗi tin có ô "Tin này có ý nghĩa gì với bạn" nói tới vật tư cụ thể.
- [ ] Tin nhanh không quá 4 tin, mỗi tin không quá 2 câu, có 1 tin về vàng và bạc.
- [ ] Mọi link nguồn là link thật đã mở được, không tự tạo link.
- [ ] Mọi nút "Xem biểu đồ giá" dẫn tới trang đã mở thử được trong kỳ này; nút nào không có link hợp lệ đã bị xóa. Không còn sót `{{...}}` trong file.
- [ ] Không có câu khuyên "mua ngay" hoặc "chờ giảm giá".

Sau đó báo cho người dùng ngắn gọn:

1. Đường dẫn file HTML.
2. Ô giá nào thiếu hoặc lấy từ nguồn dự phòng, nút biểu đồ nào bị bỏ hoặc dùng link thay thế, và lý do.
3. Nhắc rằng họ cần đọc lại số liệu trước khi gửi.
4. Cách gửi qua Outlook: mở file HTML bằng trình duyệt, chọn toàn bộ (Ctrl+A), sao chép (Ctrl+C), dán vào thư mới trong Outlook (Ctrl+V).

Skill không tự gửi email.

### Bước 7. Cập nhật web app

Web app là một artifact trên claude.ai, hiển thị mọi kỳ bản tin: ô giá, bảng giá, biểu đồ lịch sử ghép từ các kỳ, 3 tin chính, triển vọng 7 ngày, tin nhanh, mục cần kiểm tra và nút sao chép email cho Outlook.

- Artifact hiện dùng: slug `1a578273-2c3b-41c8-872c-9856249baec2`, tiêu đề "Bản tin thị trường", link https://claude.ai/artifact/4FfRhmdMQWxVCBztnA2o1s. Nếu không mở được (bị xóa hoặc không có quyền), báo người dùng; chỉ tạo artifact mới từ `assets/webapp/index.html` khi họ đồng ý.
- Trang gồm `index.html` (giao diện, không sửa khi chạy kỳ mới), `data.json` (dữ liệu mọi kỳ) và `emails/YYYY-MM-DD.html` (email từng kỳ). Mỗi kỳ chỉ gửi lên `data.json` và file email mới.
- Cấu trúc `data.json` và quy tắc từng trường: đọc `references/data-json.md` trước khi ghi.

Các bước:

1. Gọi `list_files` rồi `read_file` để đọc `data.json` hiện tại. Gọi `get_artifact` để lấy `version`, `read` (chế độ chia sẻ) và `title`.
2. Viết phần "Triển vọng 7 ngày tới" theo quy tắc bên dưới.
3. Thêm kỳ mới vào cuối mảng `ky`, giữ nguyên các kỳ cũ. Cập nhật `cap_nhat` và `ky_tiep_theo`. Kiểm tra JSON đọc lại được, số là number chứ không phải chuỗi.
4. Lưu file email kỳ này thành `emails/YYYY-MM-DD.html` (cùng nội dung với file ở Bước 5).
5. Gọi `publish_files` với slug ở trên, `mode` patch, `base_version` là version vừa lấy, chỉ gửi `data.json` và file email mới. Nếu `read` khác `owner`, truyền `shared_live` bằng đúng giá trị đó; nếu là `public`, truyền thêm `artifact_title`. Lỗi thì báo nguyên văn cho người dùng.
6. Báo người dùng: số kỳ, link trang, đã cập nhật thành công hay chưa.

Quy tắc phần "Triển vọng 7 ngày tới" (chỉ có trên web, không đưa vào email):

- Đúng 5 mục, theo thứ tự: Xăng dầu trong nước; Dầu Brent, WTI; Đồng LME; Nhôm LME; USD/VND Vietcombank.
- Mỗi mục gồm xu hướng (`tang`, `giam`, `di_ngang` hoặc `kho_doan`), độ tin cậy, lý do 2–3 câu, một câu "cần theo dõi" và một nguồn có link thật.
- Lý do phải dựa trên số liệu và tin của kỳ này, nêu cả yếu tố đẩy giá lên và kéo giá xuống, ghi rõ ai nói khi trích nhận định. Khi tin trái chiều, chọn `kho_doan` hoặc `di_ngang` thay vì đoán một chiều.
- Độ tin cậy thường là "Thấp" hoặc "Trung bình". Chỉ dùng "Cao" cho sự kiện đã có lịch và hướng rõ, ví dụ kỳ điều chỉnh xăng dầu khi các dự báo thống nhất.
- Không đưa con số giá mục tiêu, không khuyên "mua ngay" hay "chờ giảm". Lý do giống ô "Tin này có ý nghĩa gì với bạn": dự báo giá hàng hóa ngắn hạn thường sai, và trang được cả phòng đọc.
- `ghi_chu` nói rõ đây là nhận định, không phải dự báo giá, không dùng làm căn cứ duy nhất để chọn thời điểm mua; nhắc các ngày nghỉ lễ của sàn trong 7 ngày tới nếu có.

Bổ sung vào danh sách kiểm tra ở Bước 6:

- [ ] `data.json` giữ đủ các kỳ cũ, kỳ mới nằm cuối, đúng cấu trúc trong `references/data-json.md`.
- [ ] Giá "kỳ trước" khớp giá "nay" của kỳ cuối (trừ nhóm xăng dầu PVOIL).
- [ ] Phần triển vọng đủ 5 mục, không có giá mục tiêu hay lời khuyên mua bán.
- [ ] Đã cập nhật trang thành công, hoặc đã báo lỗi nguyên văn.
