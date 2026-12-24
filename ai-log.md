# Nhật ký giao việc · Bài 04

## 1. Lời giao đã dùng

| Lượt | Lời giao | Agent trả về gì | Cách kiểm |
|---|---|---|---|
| Rà độc lập | Đọc spec và biên bản. Liệt kê câu bỏ ngỏ, tự thêm, đổi điều đã chốt, và điều còn thiếu. Ghi rõ đề xuất nào cần người duyệt quyết định. Chưa sửa file. | Tìm các lệch về 14 ngày, tính ngày cuối, giữ lịch cũ, kiểm server, lỗi và màn quản trị. Nêu thêm câu về hạn mức theo người và duyệt ngoại lệ. | So với bảng lập trước ở [answers.md](answers.md) và sáu quyết định của nhóm. |
| Sửa spec | Sửa spec dựa trên sáu quyết định nhóm. Dùng ngày lịch Asia/Ho_Chi_Minh, HTTP 400, chỉ tạo mới, giữ đổi giờ cùng ngày. Với hôm nay 14/12/2026, ngày 13 và 29 bị từ chối, ngày 14 và 28 được, lịch cũ 30 được giữ. Nêu phép gọi thẳng API và kiểm dữ liệu sau từ chối. | Sửa một tệp spec, giữ đúng năm mục, ghi rõ kiểm máy chủ và tiêu chí với mốc ngày cụ thể. | Xem diff, kiểm từng mục với nguồn. Bổ sung mã 201 và số bản ghi cho ca thành công. |

## 2. Quyết định đã chốt

| Tình huống | Lựa chọn của người làm bài | Lý do |
|---|---|---|
| Múi giờ | Asia/Ho_Chi_Minh | Đồng nhất cách tính ngày ở máy chủ và giao diện. |
| Tạo mới ngoài khoảng | HTTP 400, nêu ngày xa nhất, không tạo bản ghi | Đầu vào không hợp lệ, kết quả đo được. |
| Đổi giờ cùng ngày | Giữ luồng hiện tại | Lịch đã có phải được giữ và cửa sổ này chỉ áp dụng khi tạo mới. |

## 3. Chỗ agent bỏ sót

Lượt rà không làm rõ cách đồng nhất ngày ở máy chủ khi gần nửa đêm và không ghi ca đối chiếu số bản ghi sau lỗi. Hai điểm này được làm rõ ở lượt sửa. Dùng Codex trong một hội thoại độc lập với lần lập bảng đầu.
