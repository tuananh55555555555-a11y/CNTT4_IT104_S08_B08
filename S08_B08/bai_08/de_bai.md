# S08-B08 [Giỏi] Thẻ hết hàng và nút lên đầu trang cho Đèn Đom Đóm

- Mức độ: Giỏi (GOOD) · Thời gian dự kiến: 45 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: `position: absolute`, `fixed`, tọa độ, `z-index` (Session 07 Lesson 03); độ ưu tiên và thứ tự viết (Session 05 Lesson 03); dùng lại thành phần bằng lớp biến thể

Tệp phát: `S08_B08.zip`, giải nén rồi mở thư mục `S08_B08/bai_08` (link tải gắn trên LMS)

## 1. Bối cảnh

Trang của tiệm Đèn Đom Đóm đã hoàn chỉnh với ba đèn. Tiệm muốn thêm đèn ngủ N4 đang hết hàng, có nhãn "Hết hàng" ở góc trên bên **trái** thẻ (dùng lại thành phần nhãn với một biến thể), và một nút nhỏ "Lên đầu trang" luôn ở góc dưới bên phải màn hình. Tiệm, sản phẩm, câu chữ đều là hư cấu.

## 2. Bạn nhận được

- `starter/`: dự án hoàn chỉnh: `index.html` có ba thẻ sản phẩm (hai thẻ có nhãn `badge` "SALE 30%"), phần đầu trang dính khi cuộn; `css/style.css` có đủ quy tắc (`*`, chữ, màu, khoảng cách, `.product-card`, `.badge`, `header` sticky); `images/` có ba ảnh đèn.
- `ban_giao_thiet_ke/den-ngu-n4.png`: ảnh đèn N4.
- `ban_giao_thiet_ke/thiet_ke.md`: mục 5 có chữ của thẻ N4 và bản thiết kế của Badge / Sold Out, Back To Top.
- `kiem_tra.py`: script tự kiểm.

## 3. Việc cần làm

1. Chép `den-ngu-n4.png` vào `starter/images`. Thêm thẻ thứ tư (đèn N4) sau đèn S3, cùng cấu trúc và lớp như các thẻ khác; nhãn "Hết hàng" mang hai lớp `badge badge-soldout`.
2. Viết quy tắc `.badge-soldout`: đưa nhãn sang góc trái (`right: auto;` để bỏ tọa độ phải của `.badge`, rồi `left`) và đổi nền.
3. Đặt quy tắc `.badge-soldout` **sau** `.badge` (hai bộ chọn cùng độ ưu tiên, quy tắc viết sau thắng).
4. Thêm `id="dau-trang"` cho `body`, rồi liên kết `<a class="back-to-top" href="#dau-trang">Lên đầu trang</a>` ở cuối `footer`.
5. Viết quy tắc `.back-to-top` theo dòng Back To Top của `thiet_ke.md` (`position: fixed`, cách mép phải và mép dưới khung nhìn, lớp 20, đệm, bo góc, bóng, chữ, màu).

Lưu ý: không Flexbox, Grid, `float`, `display`, media query, `!important`, bộ chọn theo `id` để định kiểu (`id="dau-trang"` chỉ để liên kết nhảy tới).

## 4. Kết quả mong đợi

Nhãn "Hết hàng" cách mép trên và mép trái thẻ N4 12 px; nút "Lên đầu trang" cách mép phải và mép dưới khung nhìn 16 px khi chưa cuộn và khi đã cuộn 500 px; bấm nút, trang về đầu. Tương phản: nhãn hết hàng khoảng 6,70 : 1, nút khoảng 12,36 : 1. Script báo mọi mục đạt.

Ở điện thoại (390 px):

![Kết quả mong đợi, 390 px](mau/nang_cao_390.png)

Ở máy tính (1280 px):

![Kết quả mong đợi, 1280 px](mau/nang_cao_1280.png)

## 5. Tự kiểm trước khi nộp

Cách chạy script: (1) VS Code, File > Open Folder, chọn thư mục `bai_08`; (2) Terminal > New Terminal; (3) gõ lệnh dưới rồi Enter. Windows báo không có `python` thì thử `py`, macOS thử `python3`.

```text
python kiem_tra.py nang-cao
```

- Script báo mọi mục đạt.
- Trình kiểm W3C: HTML 0 lỗi, 0 cảnh báo; CSS 0 lỗi. Chế độ thiết bị 390 px, cuộn hết trang.

Lỗi thường gặp:

- Viết `.badge-soldout` trước `.badge`: `right: 0.75rem` của `.badge` viết sau nên thắng, nhãn "Hết hàng" vẫn ở góc phải (script chỉ ra quy tắc thắng).
- Nhãn "Hết hàng" chỉ mang `badge-soldout`, thiếu lớp gốc `badge`.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S08_B08` (ví dụ `CNTT1_IT104_S08_B08`). Gốc kho là các tệp trong `starter`: `index.html`, `css/style.css`, `images/` (có `den-ngu-n4.png`). Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
