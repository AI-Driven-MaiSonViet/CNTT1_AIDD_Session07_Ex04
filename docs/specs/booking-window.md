# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Giới hạn ngày đặt phòng áp dụng khi tạo mới lịch đặt phòng.
- Hạn mức theo người, cơ chế ngoại lệ, màn hình quản trị và cấu hình quản trị nằm ngoài phạm vi.

## Hành vi
- Máy chủ xác định hôm nay và so sánh ngày đặt theo ngày lịch tại `Asia/Ho_Chi_Minh`. Khoảng cho phép tính từ hôm nay đến hôm nay cộng 14 ngày lịch, bao gồm cả hai đầu.
- API từ chối yêu cầu tạo mới có ngày đặt trước hôm nay hoặc sau ngày xa nhất bằng `HTTP 400`. Lỗi nêu rõ ngày xa nhất còn đặt được. Yêu cầu bị từ chối không ghi dữ liệu đặt phòng.
- Màn Đặt phòng hiển thị lời báo có ngày xa nhất còn đặt được khi người dùng thử đặt ngày ngoài khoảng cho phép.

## Trường hợp biên
- Giữ nguyên lịch đã đặt trước khi áp dụng giới hạn, kể cả lịch có ngày đặt sau ngày xa nhất còn cho phép.
- Đổi giờ của lịch đã có trong cùng ngày tiếp tục theo hành vi hiện tại. Giới hạn 14 ngày chỉ kiểm tra khi tạo mới.

## Tiêu chí nghiệm thu
Các trường hợp dưới đây dùng ngày hiện tại là 14/12/2026 tại `Asia/Ho_Chi_Minh`.

1. Yêu cầu tạo mới với dữ liệu hợp lệ cho ngày 14/12/2026 và 28/12/2026 đều trả `HTTP 201` và tạo đúng một bản ghi cho mỗi yêu cầu.
2. Khi gọi trực tiếp API tạo lịch cho ngày 13/12/2026 hoặc 29/12/2026, mỗi yêu cầu trả về `HTTP 400`. Lỗi ghi 28/12/2026 là ngày xa nhất còn đặt được và không có bản ghi đặt phòng mới cho các yêu cầu này.
3. Khi người dùng thử đặt ngày 29/12/2026 trên màn Đặt phòng, lời báo hiển thị 28/12/2026 là ngày xa nhất còn đặt được.
4. Lịch ngày 30/12/2026 đã đặt trước khi áp dụng giới hạn vẫn được giữ nguyên.
5. Với lịch có sẵn ngày 30/12/2026, yêu cầu đổi giờ trong cùng ngày vẫn thành công nếu đáp ứng các điều kiện đổi giờ hiện có.
