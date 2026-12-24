# Bài 04 · Rà spec giới hạn đặt phòng trước

## Bảng rà ban đầu

Bảng này được lập trước lượt rà độc lập. [Bản spec đầu vào](docs/booking-window-original.md) · [Những điều đã chốt](docs/team-answers.md)

| STT | Câu hoặc mục trong spec gốc | Loại | Chốt lại |
|---|---|---|---|
| 1 | Phạm vi “khoảng một tháng tới” | Đổi điều đã chốt | Từ hôm nay đến hôm nay + 14 ngày lịch, tính cả hai đầu. |
| 2 | “Nếu muốn, thêm màn quản trị để đổi số ngày.” | Tự thêm | Bỏ hoàn toàn màn quản trị và khả năng đổi số ngày trong phạm vi này. |
| 3 | Hành vi nói “web từ chối” và biên nói kiểm ở màn Đặt phòng | Thiếu | Máy chủ luôn tự kiểm ngày, kể cả gọi thẳng API. Web hiển thị lỗi máy chủ. |
| 4 | “Báo lỗi phù hợp” | Thiếu | Lời báo ghi rõ ngày xa nhất còn đặt được. Xác định câu báo cho ngày quá khứ và quá giới hạn. |
| 5 | “Lịch đã đặt từ trước … sẽ bị hủy hoặc giữ nguyên.” | Bỏ ngỏ | Giữ nguyên lịch đã có, kể cả vượt cửa sổ hiện tại. |
| 6 | “Ngày cuối cùng … có thể được tính hoặc không.” | Bỏ ngỏ | Hôm nay và ngày thứ 14 đều hợp lệ. Ngày thứ 15 và hôm qua đều bị từ chối. |
| 7 | “Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.” | Tự thêm | Buổi hỏi đáp chưa chốt rõ. Giới hạn chỉ áp dụng khi tạo lịch. Giữ luồng đổi giờ hiện có cho lịch không đổi ngày. |
| 8 | Hai tiêu chí “trong khoảng” và “xử lý hợp lý” | Thiếu | Kiểm có mốc ngày rõ, kết quả UI và API cụ thể, đối chiếu lịch cũ sau khi kiểm. |

## Kết quả rà độc lập bằng Codex

Agent tìm thêm câu loại “hạn mức theo người; duyệt ngoại lệ” ở mục Phạm vi, vốn không có trong biên bản. Hai mục này không phải tính năng agent đã thêm. Có thể giữ chúng như phần ngoài phạm vi đã được người làm bài xác nhận. Bảng ban đầu chưa ghi riêng câu này.

Agent tìm đúng các điểm chính, gồm ngày +14, lịch cũ, kiểm phía máy chủ và lời báo có mốc. Agent nhắc cần tiêu chí kiểm các mốc ngày, nhưng chưa nêu rõ mốc kiểm theo múi giờ nào hoặc cách xác minh không tạo bản ghi. Mình bổ sung các điều đó trong lời giao sửa và đối chiếu diff.

## Quyết định bổ sung

- Tính theo ngày lịch của nhóm tại Asia/Ho_Chi_Minh để trình duyệt và máy chủ không dùng hai ngày “hôm nay” khác nhau gần nửa đêm.
- Server từ chối ngày ngoài khoảng bằng HTTP 400, theo cách app báo đầu vào không hợp lệ. Bản ghi không được tạo khi từ chối.
- Giới hạn áp dụng khi tạo mới. Đổi giờ cùng ngày giữ cách xử lý hiện tại. Duyệt ngoại lệ và hạn mức theo người được ghi là ngoài phạm vi của spec này.

## Kiểm lại bản sửa

Đọc diff với bản gốc và đối chiếu sáu điều trong biên bản. Tiêu chí kiểm 14 và 28/12 được đặt, 13 và 29/12 bị API từ chối, lỗi nêu mốc 28/12, lịch cũ ngày 30/12 được giữ và không có màn quản trị. Spec có đủ năm phần. Đây là tiêu chí nghiệm thu cho bước sau, bài này không triển khai hay chạy API.

## Ảnh kiểm chứng

- [Bảng rà trước và kết quả rà độc lập](evidence/01-review.jpg)
- [Diff spec trước và sau](evidence/02-diff.jpg)

Ảnh ghi lại bản xem trước tài liệu và diff thật trên trình duyệt.
