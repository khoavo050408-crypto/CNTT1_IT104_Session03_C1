## P2. Bảy lần bấm "Đặt chỗ" xe về quê dịp Tết

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: thuộc tính xác thực, thứ tự trình duyệt soát các ô (Lesson 02)

**Bối cảnh.** Hội đồng hương thuê xe đưa sinh viên về quê dịp Tết, đặt chỗ qua phiếu trên trang. Bạn trực điện thoại nhận nhiều cuộc gọi: "bấm Đặt chỗ mà không thấy gì", "gõ thiếu mà vẫn gửi được". Bạn cần hiểu phiếu chặn gì, cho qua gì.

**Yêu cầu.** Đọc `xe-ve-que.html` rồi làm:

1. Dự đoán từng lần bấm: gửi được hay bị chặn; bị chặn thì con trỏ dừng ở ô nào. Ghi lý do dựa vào thuộc tính trong mã.
2. Mở tệp, làm lại từng lần, ghi kết quả thật. Gửi được thì trình duyệt chuyển sang trang báo không tìm thấy tệp: phiếu đã qua bước kiểm.
3. Lần nào đoán sai, giải thích chỗ lệch.

Tệp phát: `P2.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `xe-ve-que.html`, `ghi-chu-150-ky-tu.txt`. Dữ liệu gốc: họ tên "Mạc Hoài Nam", số điện thoại `0905111222`, thư điện tử trống, 1 ghế, ngày đi 03/02/2027, đón ở Cổng trường, ghi chú trống. Mỗi lần chỉ đổi phần ghi trong bảng.

**Đầu ra.** Tệp `tra_loi.md` với bảng sau (dòng 1 đã điền mẫu):

| Lần | Thay đổi so với dữ liệu gốc | Dự đoán | Kết quả thật | Giải thích |
|---|---|---|---|---|
| 1 | Không đổi | Gửi được: ô trống duy nhất là thư điện tử, không bắt buộc | ... | ... |
| 2 | Số điện thoại `0905 111 222` | ... | ... | ... |
| 3 | Thư điện tử `nam.mac` | ... | ... | ... |
| 4 | Số ghế 5 | ... | ... | ... |
| 5 | Họ tên trống và số ghế 0 | ... | ... | ... |
| 6 | Không chọn điểm đón | ... | ... | ... |
| 7 | Dán cả nội dung `ghi-chu-150-ky-tu.txt` vào ghi chú | ... | ... | ... |
