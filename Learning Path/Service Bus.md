# Khám phá Azure Service Bus

Azure Service Bus là một hệ thống truyền tin doanh nghiệp được quản lý hoàn toàn với hàng đợi tin nhắn và chủ đề xuất bản-đăng ký. Service Bus được sử dụng để tách rời các ứng dụng và dịch vụ. Dữ liệu được truyền giữa các ứng dụng và dịch vụ khác nhau bằng cách sử dụng **tin nhắn**. Một tin nhắn là một vùng chứa được trang trí bằng siêu dữ liệu và chứa dữ liệu. Dữ liệu có thể là bất kỳ loại thông tin nào, bao gồm dữ liệu có cấu trúc được mã hóa bằng các định dạng phổ biến như sau: JSON, XML, Apache Avro và Plain Text.

Một số kịch bản nhắn tin phổ biến là:

- _Nhắn tin_. Truyền dữ liệu kinh doanh, chẳng hạn như đơn đặt hàng hoặc mua hàng, nhật ký hoặc các chuyển động hàng tồn kho.
- _Tách rời ứng dụng_. Cải thiện độ tin cậy và khả năng mở rộng của các ứng dụng và dịch vụ. Máy khách và dịch vụ không cần phải trực tuyến cùng lúc.
- _Chủ đề và đăng ký_. Cho phép mối quan hệ 1:n giữa nhà xuất bản và người đăng ký.
- _Phiên tin nhắn_. Triển khai các quy trình làm việc yêu cầu thứ tự tin nhắn hoặc trì hoãn tin nhắn.

## Các bậc của Service Bus

Service Bus cung cấp các bậc cơ bản, tiêu chuẩn và cao cấp. Bậc _cao cấp_ của Service Bus Messaging giải quyết các yêu cầu chung của khách hàng về quy mô, hiệu suất và tính khả dụng cho các ứng dụng quan trọng. Bậc cao cấp được khuyến nghị cho các kịch bản sản xuất. Mặc dù các bộ tính năng gần như giống hệt nhau, nhưng hai bậc này của Service Bus Messaging được thiết kế để phục vụ các trường hợp sử dụng khác nhau. Để biết thêm thông tin về các bậc có sẵn, hãy truy cập [định giá Service Bus](https://azure.microsoft.com/pricing/details/service-bus/).

Một số khác biệt cấp cao giữa các bậc cao cấp và tiêu chuẩn được nhấn mạnh trong bảng sau.

| Premium                               | Standard                       |
| ------------------------------------- | ------------------------------ |
| Thông lượng cao                       | Thông lượng biến đổi            |
| Hiệu suất có thể dự đoán               | Độ trễ biến đổi               |
| Định giá cố định                         | Định giá biến đổi theo mức sử dụng |
| Khả năng mở rộng khối lượng công việc lên và xuống | N/A                            |
| Kích thước tin nhắn lên đến 100 MB             | Kích thước tin nhắn lên đến 256 KB      |

## Các tính năng nâng cao

Service Bus bao gồm các tính năng nâng cao cho phép bạn giải quyết các vấn đề nhắn tin phức tạp hơn. Bảng sau mô tả một số tính năng này.

| Tính năng               | Mô tả                                                                                                                                                                                                                                                 |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Phiên tin nhắn      | Để tạo một đảm bảo vào trước ra trước (FIFO) trong Service Bus, hãy sử dụng các phiên. Các phiên tin nhắn cho phép xử lý độc quyền, có thứ tự các chuỗi tin nhắn liên quan không giới hạn.                                                                              |
| Tự động chuyển tiếp        | Tính năng tự động chuyển tiếp liên kết một hàng đợi hoặc đăng ký với một hàng đợi hoặc chủ đề khác nằm trong cùng một không gian tên.                                                                                                                                          |
| Hàng đợi dead-letter     | Service Bus hỗ trợ một hàng đợi dead-letter (DLQ). Một DLQ chứa các tin nhắn không thể gửi đến bất kỳ người nhận nào. Service Bus cho phép bạn xóa tin nhắn khỏi DLQ và kiểm tra chúng.                                                                           |
| Phân phối theo lịch    | Bạn có thể gửi tin nhắn đến một hàng đợi hoặc chủ đề để xử lý chậm trễ. Bạn có thể lên lịch một công việc để trở nên khả dụng cho hệ thống xử lý vào một thời điểm nhất định.                                                                                                |
| Trì hoãn tin nhắn      | Một máy khách hàng đợi hoặc đăng ký có thể trì hoãn việc truy xuất một tin nhắn cho đến thời điểm sau. Tin nhắn vẫn nằm trong hàng đợi hoặc đăng ký, nhưng được đặt sang một bên.                                                                                                     |
| Giao dịch          | Một giao dịch nhóm hai hoặc nhiều hoạt động lại với nhau trong một phạm vi thực thi. Service Bus hỗ trợ nhóm các hoạt động chống lại một thực thể nhắn tin duy nhất trong phạm vi một giao dịch duy nhất. Một thực thể tin nhắn có thể là một hàng đợi, chủ đề hoặc đăng ký. |
| Lọc và hành động | Người đăng ký có thể định nghĩa những tin nhắn họ muốn nhận từ một chủ đề. Các tin nhắn này được chỉ định dưới dạng một hoặc nhiều quy tắc đăng ký được đặt tên.                                                                                                  |
| Tự động xóa khi không hoạt động    | Tính năng tự động xóa khi không hoạt động cho phép bạn chỉ định một khoảng thời gian không hoạt động mà sau đó một hàng đợi sẽ tự động bị xóa. Thời lượng tối thiểu là 5 phút.                                                                                                                 |
| Phát hiện trùng lặp   | Lỗi có thể khiến máy khách nghi ngờ về kết quả của một hoạt động gửi. Phát hiện trùng lặp cho phép người gửi gửi lại cùng một tin nhắn, hoặc hàng đợi hoặc chủ đề loại bỏ bất kỳ bản sao trùng lặp nào.                                        |
| Các giao thức bảo mật    | Service Bus hỗ trợ các giao thức bảo mật như Shared Access Signatures (SAS), Role Based Access Control (RBAC) và danh tính được quản lý cho tài nguyên Azure.                                                                                                |
| Phục hồi địa lý-thảm họa | Khi các khu vực hoặc trung tâm dữ liệu Azure gặp thời gian ngừng hoạt động, Phục hồi địa lý-thảm họa cho phép xử lý dữ liệu tiếp tục hoạt động ở một khu vực hoặc trung tâm dữ liệu khác.                                                                                             |
| Bảo mật              | Service Bus hỗ trợ các giao thức AMQP 1.0 và HTTP/REST tiêu chuẩn.                                                                                                                                                                                             |

## Tuân thủ các tiêu chuẩn và giao thức

Giao thức dây chính cho Service Bus là [Advanced Messaging Queueing Protocol (AMQP) 1.0](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-amqp-overview), một tiêu chuẩn mở ISO/IEC. Nó cho phép khách hàng viết các ứng dụng hoạt động trên Service Bus và các broker tại chỗ như ActiveMQ hoặc RabbitMQ. [Hướng dẫn giao thức AMQP](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-amqp-protocol-guide) cung cấp thông tin chi tiết trong trường hợp bạn muốn xây dựng một lớp trừu tượng như vậy.

Service Bus Premium hoàn toàn tương thích với API [Java Message Service (JMS) 2.0](https://learn.microsoft.com/en-us/azure/service-bus-messaging/how-to-use-java-message-service-20) của Java/Jakarta EE.

## Thư viện máy khách

Các thư viện máy khách Service Bus được hỗ trợ đầy đủ có sẵn thông qua Azure SDK.

- [Azure Service Bus cho .NET](https://learn.microsoft.com/en-us/dotnet/api/overview/azure/service-bus)
- [Thư viện Azure Service Bus cho Java](https://learn.microsoft.com/en-us/java/api/overview/azure/servicebus)
- [Nhà cung cấp Azure Service Bus cho Java JMS 2.0](https://learn.microsoft.com/en-us/azure/service-bus-messaging/how-to-use-java-message-service-20)
- [Các mô-đun Azure Service Bus cho JavaScript và TypeScript](https://learn.microsoft.com/en-us/javascript/api/overview/azure/service-bus)
- [Thư viện Azure Service Bus cho Python](https://learn.microsoft.com/en-us/python/api/overview/azure/servicebus)

## Khám phá hàng đợi, chủ đề và đăng ký của Service Bus

Các thực thể nhắn tin tạo thành cốt lõi của khả năng nhắn tin trong Service Bus là **hàng đợi**, **chủ đề và đăng ký**, và các quy tắc/hành động.

### Hàng đợi

Hàng đợi cung cấp khả năng phân phối tin nhắn **Vào trước, Ra trước** (FIFO) cho một hoặc nhiều người tiêu dùng cạnh tranh. Nghĩa là, người nhận thường nhận và xử lý tin nhắn theo thứ tự chúng được thêm vào hàng đợi. Và, chỉ một người tiêu dùng tin nhắn nhận và xử lý mỗi tin nhắn. Bởi vì tin nhắn được lưu trữ bền vững trong hàng đợi, các nhà sản xuất (người gửi) và người tiêu dùng (người nhận) không cần phải xử lý tin nhắn đồng thời.

Một lợi ích liên quan là **cân bằng tải**, cho phép các nhà sản xuất và người tiêu dùng gửi và nhận tin nhắn với các tốc độ khác nhau. Trong nhiều ứng dụng, tải hệ thống thay đổi theo thời gian. Tuy nhiên, thời gian xử lý cần thiết cho mỗi đơn vị công việc thường là không đổi. Việc trung gian hóa các nhà sản xuất và người tiêu dùng tin nhắn bằng một hàng đợi có nghĩa là ứng dụng tiêu thụ chỉ cần có khả năng xử lý tải trung bình thay vì tải cao điểm.

Sử dụng hàng đợi để trung gian giữa các nhà sản xuất và người tiêu dùng tin nhắn cung cấp một sự kết nối lỏng lẻo vốn có giữa các thành phần. Bởi vì các nhà sản xuất và người tiêu dùng không biết về nhau, một người tiêu dùng có thể được nâng cấp mà không ảnh hưởng đến nhà sản xuất.

Bạn có thể tạo hàng đợi bằng cách sử dụng cổng thông tin Azure, PowerShell, CLI hoặc các mẫu Resource Manager. Sau đó, gửi và nhận tin nhắn bằng cách sử dụng các máy khách được viết bằng C#, Java, Python và JavaScript.

### Chế độ nhận

Bạn có thể chỉ định hai chế độ khác nhau trong đó Service Bus nhận tin nhắn: **Nhận và xóa** hoặc **Khóa xem trước**.

#### Nhận và xóa

Ở chế độ này, khi Service Bus nhận được yêu cầu từ người tiêu dùng, nó đánh dấu tin nhắn là đã tiêu thụ và trả về cho ứng dụng tiêu dùng. Chế độ này là mô hình đơn giản nhất. Nó hoạt động tốt nhất cho các kịch bản trong đó ứng dụng có thể chấp nhận việc không xử lý tin nhắn nếu xảy ra lỗi. Ví dụ, hãy xem xét một kịch bản trong đó người tiêu dùng phát hành yêu cầu nhận và sau đó gặp sự cố trước khi xử lý nó. Khi Service Bus đánh dấu tin nhắn là đã tiêu thụ, ứng dụng bắt đầu tiêu thụ tin nhắn khi khởi động lại. Nó bỏ lỡ tin nhắn mà nó đã tiêu thụ trước khi gặp sự cố.

#### Khóa xem trước

Ở chế độ này, thao tác nhận trở thành hai giai đoạn, điều này giúp hỗ trợ các ứng dụng không thể chấp nhận việc thiếu tin nhắn.

1. Tìm tin nhắn tiếp theo sẽ được tiêu thụ, _khóa_ nó để ngăn các người tiêu dùng khác nhận nó, và sau đó, trả tin nhắn về cho ứng dụng.
1. Sau khi ứng dụng hoàn tất việc xử lý tin nhắn, nó yêu cầu dịch vụ Service Bus hoàn thành giai đoạn thứ hai của quy trình nhận. Sau đó, dịch vụ **đánh dấu tin nhắn là đã tiêu thụ**.

Nếu ứng dụng không thể xử lý tin nhắn vì một lý do nào đó, nó có thể yêu cầu dịch vụ Service Bus **hủy bỏ** tin nhắn. Service Bus **mở khóa** tin nhắn và làm cho nó có sẵn để được nhận lại, bởi cùng một người tiêu dùng hoặc bởi một người tiêu dùng cạnh tranh khác. Thứ hai, có một **thời gian chờ** liên quan đến khóa. Nếu ứng dụng không xử lý tin nhắn trước khi thời gian chờ khóa hết hạn, Service Bus sẽ mở khóa tin nhắn và làm cho nó có sẵn để được nhận lại.

### Chủ đề và đăng ký

Một hàng đợi cho phép xử lý một tin nhắn bởi một người tiêu dùng duy nhất. Ngược lại với hàng đợi, các chủ đề và đăng ký cung cấp một hình thức giao tiếp một-đến-nhiều trong một mô hình **xuất bản và đăng ký**. Nó hữu ích cho việc mở rộng quy mô đến số lượng lớn người nhận. Mỗi tin nhắn được xuất bản được cung cấp cho mỗi đăng ký được đăng ký với chủ đề. Nhà xuất bản gửi một tin nhắn đến một chủ đề và một hoặc nhiều người đăng ký nhận được một bản sao của tin nhắn.

Các đăng ký có thể sử dụng nhiều bộ lọc hơn để hạn chế các tin nhắn mà họ muốn nhận. Các nhà xuất bản gửi tin nhắn đến một chủ đề theo cùng một cách mà họ gửi tin nhắn đến một hàng đợi. Nhưng, người tiêu dùng không nhận tin nhắn trực tiếp từ chủ đề. Thay vào đó, người tiêu dùng nhận tin nhắn từ các đăng ký của chủ đề. Một đăng ký chủ đề giống như một hàng đợi ảo nhận các bản sao của các tin nhắn được gửi đến chủ đề. Người tiêu dùng nhận tin nhắn từ một đăng ký giống hệt cách họ nhận tin nhắn từ một hàng đợi.

Chức năng gửi tin nhắn của một hàng đợi ánh xạ trực tiếp đến một chủ đề và chức năng nhận tin nhắn của nó ánh xạ đến một đăng ký. Trong số những thứ khác, tính năng này có nghĩa là các đăng ký hỗ trợ các mô hình tương tự đã được mô tả trước đó trong phần này liên quan đến hàng đợi: người tiêu dùng cạnh tranh, tách rời tạm thời, cân bằng tải và cân bằng tải.

## Các quy tắc và hành động

Trong nhiều kịch bản, các tin nhắn có đặc điểm cụ thể phải được xử lý theo những cách khác nhau. Để kích hoạt quá trình xử lý này, bạn có thể cấu hình các đăng ký để tìm các tin nhắn có thuộc tính mong muốn và sau đó thực hiện một số sửa đổi cho các thuộc tính đó. Mặc dù các đăng ký Service Bus thấy tất cả các tin nhắn được gửi đến chủ đề, bạn chỉ có thể sao chép một tập hợp con các tin nhắn đó vào hàng đợi đăng ký ảo. Việc lọc này được thực hiện bằng cách sử dụng các bộ lọc đăng ký. Các sửa đổi như vậy được gọi là **hành động bộ lọc**. Khi một đăng ký được tạo, bạn có thể cung cấp một biểu thức bộ lọc hoạt động trên các thuộc tính của tin nhắn. Các thuộc tính có thể là cả thuộc tính hệ thống (ví dụ: **Label**) và thuộc tính ứng dụng tùy chỉnh (ví dụ: **StoreName**.) Biểu thức bộ lọc SQL là tùy chọn trong trường hợp này. Không có biểu thức bộ lọc SQL, bất kỳ hành động bộ lọc nào được định nghĩa trên một đăng ký đều được thực hiện trên tất cả các tin nhắn cho đăng ký đó.

## Khám phá tải trọng tin nhắn và tuần tự hóa của Service Bus

Các tin nhắn mang theo một tải trọng và siêu dữ liệu. Siêu dữ liệu dưới dạng các thuộc tính cặp khóa-giá trị, mô tả tải trọng và cung cấp hướng dẫn xử lý cho Service Bus và các ứng dụng. Đôi khi, chỉ riêng siêu dữ liệu đó đã đủ để mang thông tin mà người gửi muốn truyền đạt cho người nhận, và tải trọng vẫn trống.

Mô hình đối tượng của các máy khách Service Bus chính thức cho .NET và Java ánh xạ đến và từ các giao thức dây mà Service Bus hỗ trợ.

Một tin nhắn Service Bus bao gồm một phần tải trọng nhị phân mà Service Bus không bao giờ xử lý dưới bất kỳ hình thức nào ở phía dịch vụ, và hai tập hợp các thuộc tính. Các _thuộc tính broker_ được định nghĩa bởi hệ thống. Các thuộc tính được định nghĩa trước này kiểm soát chức năng cấp tin nhắn bên trong broker, hoặc chúng ánh xạ đến các mục siêu dữ liệu phổ biến và tiêu chuẩn hóa. Các _thuộc tính người dùng_ là một bộ sưu tập các cặp khóa-giá trị được định nghĩa và đặt bởi ứng dụng.

### Định tuyến và tương quan tin nhắn

Một tập hợp con các thuộc tính broker, cụ thể là `To`, `ReplyTo`, `ReplyToSessionId`, `MessageId`, `CorrelationId` và `SessionId`, giúp các ứng dụng định tuyến tin nhắn đến các đích cụ thể. Các mẫu sau đây mô tả việc định tuyến:

- **Yêu cầu/phản hồi đơn giản**: Một nhà xuất bản gửi một tin nhắn vào một hàng đợi và mong đợi một phản hồi từ người tiêu dùng tin nhắn. Nhà xuất bản sở hữu một hàng đợi để nhận các phản hồi. Địa chỉ của hàng đợi đó nằm trong thuộc tính `ReplyTo` của tin nhắn đi. Khi người tiêu dùng phản hồi, nó sao chép `MessageId` của tin nhắn đã xử lý vào thuộc tính `CorrelationId` của tin nhắn phản hồi và gửi tin nhắn đến đích được chỉ định bởi thuộc tính `ReplyTo`. Một tin nhắn có thể tạo ra nhiều phản hồi, tùy thuộc vào ngữ cảnh ứng dụng.
- **Yêu cầu/phản hồi đa hướng**: Là một biến thể của mẫu trước, một nhà xuất bản gửi tin nhắn vào một chủ đề và nhiều người đăng ký trở nên đủ điều kiện để tiêu thụ tin nhắn. Mỗi người đăng ký có thể phản hồi theo cách đã mô tả trước đó. Nếu `ReplyTo` trỏ đến một chủ đề, một tập hợp các phản hồi khám phá như vậy có thể được phân phối cho một đối tượng.
- **Ghép kênh**: Tính năng phiên này cho phép ghép kênh các luồng tin nhắn liên quan thông qua một hàng đợi hoặc đăng ký duy nhất sao cho mỗi phiên (hoặc nhóm) các tin nhắn liên quan, được xác định bằng cách khớp các giá trị `SessionId`, được định tuyến đến một người nhận cụ thể trong khi người nhận giữ phiên dưới khóa. Tìm hiểu thêm về chi tiết các phiên [tại đây](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions).
- **Yêu cầu/phản hồi ghép kênh:** Tính năng phiên này cho phép các phản hồi ghép kênh, cho phép nhiều nhà xuất bản chia sẻ một hàng đợi phản hồi. Bằng cách đặt `ReplyToSessionId`, nhà xuất bản có thể hướng dẫn một hoặc nhiều người tiêu dùng sao chép giá trị đó vào thuộc tính `SessionId` của tin nhắn phản hồi. Hàng đợi hoặc chủ đề xuất bản không cần phải nhận biết phiên. Khi tin nhắn được gửi, nhà xuất bản có thể đợi một phiên với `SessionId` đã cho xuất hiện trên hàng đợi bằng cách chấp nhận một cách có điều kiện một người nhận phiên.

Định tuyến bên trong một không gian tên Service Bus sử dụng chuỗi tự động chuyển tiếp và các quy tắc đăng ký chủ đề. Định tuyến giữa các không gian tên có thể được thực hiện bằng cách sử dụng Azure LogicApps. Thuộc tính `To` được dành riêng cho việc sử dụng trong tương lai. Các ứng dụng triển khai định tuyến nên làm như vậy dựa trên các thuộc tính người dùng và không dựa vào thuộc tính `To`; tuy nhiên, việc làm như vậy bây giờ sẽ không gây ra vấn đề tương thích.

### Tuần tự hóa tải trọng

Khi đang truyền hoặc được lưu trữ bên trong Service Bus, tải trọng luôn là một khối nhị phân, không rõ ràng. Thuộc tính `ContentType` cho phép các ứng dụng mô tả tải trọng, với định dạng được đề xuất cho các giá trị thuộc tính là mô tả loại nội dung MIME theo IETF RFC2045; ví dụ: `application/json;charset=utf-8`.

Không giống như các biến thể Java hoặc .NET Standard, phiên bản .NET Framework của Service Bus API hỗ trợ tạo các phiên bản `BrokeredMessage` bằng cách truyền các đối tượng .NET tùy ý vào hàm tạo.

Giao thức SBMP cũ tuần tự hóa các đối tượng bằng bộ tuần tự hóa nhị phân mặc định, hoặc bằng bộ tuần tự hóa được cung cấp bên ngoài. Giao thức AMQP tuần tự hóa các đối tượng thành một đối tượng AMQP. Người nhận có thể truy xuất các đối tượng đó bằng phương thức `GetBody<T>()`, cung cấp loại mong muốn. Với AMQP, các đối tượng được tuần tự hóa thành một đồ thị AMQP của các đối tượng `ArrayList` và `IDictionary<string,object>`, và bất kỳ máy khách AMQP nào cũng có thể giải mã chúng.

Mặc dù điều kỳ diệu tuần tự hóa ẩn này tiện lợi, nhưng nếu các ứng dụng nên kiểm soát rõ ràng việc tuần tự hóa đối tượng và chuyển đồ thị đối tượng của chúng thành luồng trước khi bao gồm chúng vào một thông điệp, chúng nên thực hiện thao tác ngược lại ở phía người nhận. Mặc dù AMQP có một mô hình mã hóa nhị phân mạnh mẽ, nó gắn liền với hệ sinh thái nhắn tin AMQP và các máy khách HTTP gặp khó khăn trong việc giải mã các tải trọng như vậy.