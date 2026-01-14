# Hàng đợi tin nhắn Azure

## Khám phá hàng đợi tin nhắn Azure

Azure hỗ trợ hai loại cơ chế hàng đợi: **Service Bus queues** và **Storage queues**.

Các hàng đợi Service Bus là một phần của cơ sở hạ tầng nhắn tin Azure rộng lớn hơn hỗ trợ xếp hàng, xuất bản/đăng ký và các mô hình tích hợp nâng cao hơn. Chúng được thiết kế để tích hợp các ứng dụng hoặc thành phần ứng dụng có thể trải rộng trên nhiều giao thức giao tiếp, hợp đồng dữ liệu, miền tin cậy hoặc môi trường mạng.

Hàng đợi lưu trữ là một phần của cơ sở hạ tầng Azure Storage. Chúng cho phép bạn lưu trữ một số lượng lớn thông điệp. Bạn truy cập thông điệp từ bất cứ đâu trên thế giới thông qua các cuộc gọi được xác thực bằng HTTP hoặc HTTPS. Một thông điệp hàng đợi có thể có kích thước lên đến 64 KB. Một hàng đợi có thể chứa hàng triệu thông điệp, lên đến giới hạn tổng dung lượng của một tài khoản lưu trữ. Hàng đợi thường được sử dụng để tạo một danh sách công việc tồn đọng để xử lý không đồng bộ.

### Chọn một giải pháp hàng đợi tin nhắn

Các hàng đợi lưu trữ và hàng đợi Service Bus có một tập hợp tính năng hơi khác nhau. Bạn có thể chọn một trong hai hoặc cả hai, tùy thuộc vào nhu cầu của giải pháp cụ thể của bạn.

Khi xác định công nghệ xếp hàng nào phù hợp với mục đích của một giải pháp nhất định, các kiến trúc sư giải pháp và nhà phát triển nên xem xét các khuyến nghị này.

#### Cân nhắc sử dụng hàng đợi Service Bus

Là một kiến trúc sư/nhà phát triển giải pháp, **bạn nên cân nhắc sử dụng hàng đợi Service Bus** khi:

- Giải pháp của bạn cần nhận thông điệp mà không cần thăm dò hàng đợi. Với Service Bus, bạn có thể đạt được điều đó bằng cách sử dụng thao tác nhận thăm dò dài hạn bằng cách sử dụng các giao thức dựa trên TCP mà Service Bus hỗ trợ.
- Giải pháp của bạn yêu cầu hàng đợi cung cấp việc phân phối có thứ tự đảm bảo vào trước ra trước (FIFO).
- Giải pháp của bạn cần hỗ trợ phát hiện trùng lặp tự động.
- Bạn muốn ứng dụng của mình xử lý các thông điệp dưới dạng các luồng chạy dài song song (các thông điệp được liên kết với một luồng bằng cách sử dụng thuộc tính **ID phiên** trên thông điệp). Trong mô hình này, mỗi nút trong ứng dụng tiêu thụ cạnh tranh để giành luồng, thay vì thông điệp. Khi một luồng được cấp cho một nút tiêu thụ, nút có thể kiểm tra trạng thái của luồng ứng dụng bằng cách sử dụng các giao dịch.
- Giải pháp của bạn yêu cầu hành vi giao dịch và tính nguyên tử khi gửi hoặc nhận nhiều thông điệp từ một hàng đợi.
- Ứng dụng của bạn xử lý các thông điệp có thể vượt quá 64 KB nhưng không có khả năng đạt đến giới hạn 256 KB hoặc 1 MB, tùy thuộc vào bậc dịch vụ đã chọn (mặc dù hàng đợi Service Bus có thể xử lý các thông điệp lên đến 100 MB).
- Bạn giải quyết một yêu cầu để cung cấp một mô hình truy cập dựa trên vai trò cho các hàng đợi, và các quyền/quyền hạn khác nhau cho người gửi và người nhận.

#### Cân nhắc sử dụng hàng đợi lưu trữ

Là một kiến trúc sư/nhà phát triển giải pháp, **bạn nên cân nhắc sử dụng hàng đợi lưu trữ** khi:

- Ứng dụng của bạn phải lưu trữ hơn 80 gigabyte thông điệp trong một hàng đợi.
- Ứng dụng của bạn muốn theo dõi tiến độ xử lý một thông điệp trong hàng đợi. Điều này hữu ích nếu worker xử lý một thông điệp gặp sự cố. Một worker khác sau đó có thể sử dụng thông tin đó để tiếp tục từ nơi worker trước đó đã dừng lại.
- Bạn yêu cầu nhật ký phía máy chủ của tất cả các giao dịch được thực hiện đối với các hàng đợi của bạn.