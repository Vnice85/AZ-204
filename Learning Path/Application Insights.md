# Application Insights

## Giám sát hiệu suất ứng dụng

Việc đo lường và giám sát các ứng dụng của bạn giúp bạn tối đa hóa tính khả dụng và hiệu suất của chúng.

### Khám phá Application Insights

Application Insights là một phần mở rộng của Azure Monitor và cung cấp các tính năng Giám sát hiệu suất ứng dụng (APM). Các công cụ APM hữu ích để giám sát các ứng dụng từ giai đoạn phát triển, qua thử nghiệm và đến sản xuất theo các cách sau:

- Chủ động hiểu cách một ứng dụng đang hoạt động.
- Xem lại dữ liệu thực thi ứng dụng một cách phản ứng để xác định nguyên nhân của một sự cố.

Ngoài việc thu thập các số liệu và dữ liệu đo lường từ xa của ứng dụng, mô tả các hoạt động và tình trạng của ứng dụng, Application Insights cũng có thể được sử dụng để thu thập và lưu trữ dữ liệu ghi nhật ký theo dõi ứng dụng.

Dấu vết nhật ký được liên kết với các dữ liệu đo lường từ xa khác để cung cấp một cái nhìn chi tiết về hoạt động. Việc thêm ghi nhật ký theo dõi vào các ứng dụng hiện có chỉ yêu cầu cung cấp một đích đến cho các nhật ký; framework ghi nhật ký hiếm khi cần phải thay đổi.

#### Tổng quan về tính năng của Application Insights

Các tính năng bao gồm, nhưng không giới hạn ở:

| Tính năng                            | Mô tả                                                                                                                                                 |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Live Metrics                       | Quan sát hoạt động từ ứng dụng đã triển khai của bạn trong thời gian thực mà không ảnh hưởng đến môi trường máy chủ.                                                        |
| Availability                       | Còn được gọi là _Synthetic Transaction Monitoring_, thăm dò các điểm cuối bên ngoài của ứng dụng của bạn để kiểm tra tính khả dụng và khả năng phản hồi tổng thể theo thời gian. |
| Tích hợp GitHub hoặc Azure DevOps | Tạo các mục công việc GitHub hoặc Azure DevOps trong ngữ cảnh của dữ liệu Application Insights.                                                                       |
| Usage                              | Hiểu những tính năng nào phổ biến với người dùng và cách người dùng tương tác và sử dụng ứng dụng của bạn.                                                           |
| Smart Detection                    | Tự động phát hiện lỗi và bất thường thông qua phân tích đo lường từ xa chủ động.                                                                               |
| Application Map                    | Một cái nhìn tổng quan từ trên xuống về kiến trúc ứng dụng và các tham chiếu trực quan nhanh chóng về tình trạng và khả năng phản hồi của các thành phần.                        |
| Distributed Tracing                | Tìm kiếm và trực quan hóa một luồng từ đầu đến cuối của một lần thực thi hoặc giao dịch nhất định.                                                                                |

#### Application Insights giám sát những gì

Application Insights thu thập các chỉ số và dữ liệu đo lường ứng dụng, mô tả các hoạt động và tình trạng của ứng dụng, cũng như dữ liệu ghi nhật ký theo dõi.

- **Tỷ lệ yêu cầu, thời gian phản hồi và tỷ lệ lỗi** - Tìm hiểu xem trang nào phổ biến nhất, vào thời điểm nào trong ngày và người dùng của bạn ở đâu. Xem trang nào hoạt động tốt nhất. Nếu thời gian phản hồi và tỷ lệ lỗi của bạn tăng cao khi có nhiều yêu cầu hơn, thì có thể bạn đang gặp vấn đề về tài nguyên.
- **Tỷ lệ phụ thuộc, thời gian phản hồi và tỷ lệ lỗi** - Tìm hiểu xem các dịch vụ bên ngoài có đang làm chậm bạn không.
- **Ngoại lệ** - Phân tích các số liệu thống kê tổng hợp, hoặc chọn các trường hợp cụ thể và đi sâu vào dấu vết ngăn xếp và các yêu cầu liên quan. Cả ngoại lệ phía máy chủ và trình duyệt đều được báo cáo.
- **Lượt xem trang và hiệu suất tải** - được báo cáo bởi trình duyệt của người dùng.
- **Các cuộc gọi AJAX** từ các trang web - tỷ lệ, thời gian phản hồi và tỷ lệ lỗi.
- **Số lượng người dùng và phiên**.
- **Bộ đếm hiệu suất** từ các máy chủ Windows hoặc Linux của bạn, chẳng hạn như mức sử dụng CPU, bộ nhớ và mạng.
- **Chẩn đoán máy chủ** từ Docker hoặc Azure.
- **Nhật ký theo dõi chẩn đoán** từ ứng dụng của bạn - để bạn có thể tương quan các sự kiện theo dõi với các yêu cầu.
- **Các sự kiện và chỉ số tùy chỉnh** mà bạn tự viết trong mã máy khách hoặc máy chủ, để theo dõi các sự kiện kinh doanh như số lượng mặt hàng đã bán hoặc các trò chơi đã thắng.

#### Bắt đầu với Application Insights

Application Insights là một trong nhiều dịch vụ được lưu trữ trong Microsoft Azure, và dữ liệu đo lường được gửi đến đó để phân tích và trình bày. Việc đăng ký là miễn phí, và nếu bạn chọn gói giá cơ bản của Application Insights, sẽ không có phí cho đến khi ứng dụng của bạn phát triển đến mức có lượng sử dụng đáng kể.

Có một số cách để bắt đầu giám sát và phân tích hiệu suất ứng dụng:

- **Tại thời gian chạy**: đo lường ứng dụng web của bạn trên máy chủ. Lý tưởng cho các ứng dụng đã được triển khai. Tránh mọi cập nhật cho mã.
- **Tại thời gian phát triển**: thêm Application Insights vào mã của bạn. Cho phép bạn tùy chỉnh việc thu thập dữ liệu đo lường và gửi nhiều dữ liệu đo lường hơn.
- **Đo lường các trang web của bạn** cho lượt xem trang, AJAX và các dữ liệu đo lường phía máy khách khác.
- **Phân tích việc sử dụng ứng dụng di động** bằng cách tích hợp với Visual Studio App Center.
- **Kiểm tra tính khả dụng** - ping trang web của bạn thường xuyên từ các máy chủ của chúng tôi.

### Khám phá các chỉ số dựa trên nhật ký

Các chỉ số dựa trên nhật ký của Application Insights cho phép bạn phân tích tình trạng của các ứng dụng được giám sát, tạo các bảng điều khiển mạnh mẽ và định cấu hình các cảnh báo. Có hai loại chỉ số:

- **Các chỉ số dựa trên nhật ký** đằng sau hậu trường được dịch thành các [truy vấn Kusto](https://learn.microsoft.com/en-us/azure/kusto/query/) từ các sự kiện được lưu trữ.
- **Các chỉ số tiêu chuẩn** được lưu trữ dưới dạng chuỗi thời gian được tổng hợp trước.

Vì _các chỉ số tiêu chuẩn_ được tổng hợp trước trong quá trình thu thập, chúng có hiệu suất tốt hơn tại thời điểm truy vấn. Các chỉ số tiêu chuẩn là một lựa chọn tốt hơn cho việc tạo bảng điều khiển và cảnh báo trong thời gian thực. _Các chỉ số dựa trên nhật ký_ có nhiều thứ nguyên hơn, điều này làm cho chúng trở thành lựa chọn ưu việt để phân tích dữ liệu và chẩn đoán đột xuất. Sử dụng [bộ chọn không gian tên](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/metrics-getting-started#create-your-first-metric-chart) để chuyển đổi giữa các chỉ số dựa trên nhật ký và tiêu chuẩn trong [metrics explorer](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/metrics-getting-started).

#### Các chỉ số dựa trên nhật ký

Các nhà phát triển có thể sử dụng SDK để gửi các sự kiện theo cách thủ công (bằng cách viết mã gọi SDK một cách rõ ràng) hoặc họ có thể dựa vào việc thu thập các sự kiện tự động từ việc đo lường tự động. Trong cả hai trường hợp, backend của Application Insights lưu trữ tất cả các sự kiện được thu thập dưới dạng nhật ký và các lưỡi dao của Application Insights trong cổng thông tin Azure hoạt động như một công cụ phân tích và chẩn đoán để trực quan hóa dữ liệu dựa trên sự kiện từ nhật ký.

Việc sử dụng nhật ký để giữ lại một bộ sự kiện hoàn chỉnh có thể mang lại giá trị phân tích và chẩn đoán lớn. Ví dụ, bạn có thể nhận được một số lượng chính xác các yêu cầu đến một URL cụ thể với số lượng người dùng riêng biệt đã thực hiện các cuộc gọi đó. Hoặc bạn có thể nhận được các dấu vết chẩn đoán chi tiết, bao gồm các ngoại lệ và các cuộc gọi phụ thuộc cho bất kỳ phiên người dùng nào. Việc có loại thông tin này có thể cải thiện đáng kể khả năng hiển thị về tình trạng và việc sử dụng ứng dụng, cho phép giảm thời gian cần thiết để chẩn đoán các vấn đề với một ứng dụng.

Đồng thời, việc thu thập một bộ sự kiện hoàn chỉnh có thể không thực tế (hoặc thậm chí không thể) đối với các ứng dụng tạo ra một lượng lớn dữ liệu đo lường từ xa. Đối với các tình huống khi khối lượng sự kiện quá cao, Application Insights triển khai một số kỹ thuật giảm khối lượng dữ liệu đo lường từ xa, chẳng hạn như lấy mẫu và lọc làm giảm số lượng các sự kiện được thu thập và lưu trữ. Thật không may, việc giảm số lượng các sự kiện được lưu trữ cũng làm giảm độ chính xác của các chỉ số mà, đằng sau hậu trường, phải thực hiện các tổng hợp tại thời điểm truy vấn của các sự kiện được lưu trữ trong nhật ký.

#### Các chỉ số được tổng hợp trước

Các chỉ số được tổng hợp trước không được lưu trữ dưới dạng các sự kiện riêng lẻ với nhiều thuộc tính. Thay vào đó, chúng được lưu trữ dưới dạng chuỗi thời gian được tổng hợp trước và chỉ với các thứ nguyên chính. Điều này làm cho các chỉ số mới vượt trội hơn tại thời điểm truy vấn: việc truy xuất dữ liệu diễn ra nhanh hơn và yêu cầu ít sức mạnh tính toán hơn. Điều này cho phép các kịch bản mới như cảnh báo gần thời gian thực về các thứ nguyên của các chỉ số, các bảng điều khiển phản hồi nhanh hơn, và nhiều hơn nữa.

:bangbang: Cả hai, các chỉ số dựa trên nhật ký và được tổng hợp trước đều cùng tồn tại trong Application Insights. Để phân biệt hai loại này, trong giao diện người dùng Application Insights, các chỉ số được tổng hợp trước hiện được gọi là "Các chỉ số tiêu chuẩn (xem trước)", trong khi các chỉ số truyền thống từ các sự kiện đã được đổi tên thành "Các chỉ số dựa trên nhật ký".

Các SDK mới hơn ([Application Insights 2.7](https://www.nuget.org/packages/Microsoft.ApplicationInsights/2.7.2) SDK hoặc mới hơn cho .NET) tổng hợp trước các chỉ số trong quá trình thu thập. Điều này áp dụng cho [các chỉ số tiêu chuẩn được gửi theo mặc định](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/metrics-supported#microsoftinsightscomponents) vì vậy độ chính xác không bị ảnh hưởng bởi việc lấy mẫu hoặc lọc. Nó cũng áp dụng cho các chỉ số tùy chỉnh được gửi bằng cách sử dụng [GetMetric](https://learn.microsoft.com/en-us/azure/azure-monitor/app/api-custom-events-metrics#getmetric) dẫn đến việc nhập ít dữ liệu hơn và chi phí thấp hơn.

Đối với các SDK không triển khai tính năng tổng hợp trước, backend của Application Insights vẫn điền vào các chỉ số mới bằng cách tổng hợp các sự kiện nhận được bởi điểm cuối thu thập sự kiện của Application Insights. Mặc dù bạn không được hưởng lợi từ việc giảm khối lượng dữ liệu được truyền qua dây, bạn vẫn có thể sử dụng các chỉ số được tổng hợp trước và trải nghiệm hiệu suất tốt hơn cũng như hỗ trợ cảnh báo chiều gần thời gian thực với các SDK không tổng hợp trước các chỉ số trong quá trình thu thập.

Điều đáng nói là điểm cuối thu thập tổng hợp trước các sự kiện trước khi lấy mẫu nhập, điều này có nghĩa là [lấy mẫu nhập](https://learn.microsoft.com/en-us/azure/azure-monitor/app/sampling) sẽ không bao giờ ảnh hưởng đến độ chính xác của các chỉ số được tổng hợp trước, bất kể phiên bản SDK bạn sử dụng với ứng dụng của mình.

### Đo lường một ứng dụng để giám sát

Ở cấp độ cơ bản, "đo lường" đơn giản là cho phép một ứng dụng thu thập dữ liệu đo lường từ xa. Có hai phương pháp để đo lường ứng dụng của bạn:

- Đo lường tự động (autoinstrumentation)
- Đo lường thủ công

**Autoinstrumentation** cho phép thu thập dữ liệu đo lường từ xa thông qua cấu hình mà không cần chạm vào mã của ứng dụng. Mặc dù thuận tiện hơn, nó có xu hướng ít cấu hình hơn. Nó cũng không có sẵn ở tất cả các ngôn ngữ. Xem [Các môi trường và ngôn ngữ được hỗ trợ bởi Autoinstrumentation](https://learn.microsoft.com/en-us/azure/azure-monitor/app/codeless-overview). Khi có sẵn autoinstrumentation, đó là cách dễ nhất để bật Azure Monitor Application Insights.

**Đo lường thủ công** là lập trình dựa trên API của Application Insights hoặc OpenTelemetry. Trong bối cảnh của một người dùng, nó thường đề cập đến việc cài đặt một SDK dành riêng cho ngôn ngữ trong một ứng dụng. Điều này có nghĩa là bạn phải tự quản lý các bản cập nhật cho phiên bản gói mới nhất. Bạn có thể sử dụng tùy chọn này nếu bạn cần thực hiện các cuộc gọi phụ thuộc tùy chỉnh hoặc các cuộc gọi API không được thu thập theo mặc định với việc đo lường tự động. Có hai tùy chọn để đo lường thủ công:

- [Application Insights SDKs](https://learn.microsoft.com/en-us/azure/azure-monitor/app/asp-net-core)
- [Azure Monitor OpenTelemetry Distros](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable).

#### Bật thông qua SDK của Application Insights

Bạn chỉ cần cài đặt SDK Application Insights trong các trường hợp sau:

- Bạn yêu cầu các sự kiện và chỉ số tùy chỉnh
- Bạn yêu cầu kiểm soát luồng dữ liệu đo lường từ xa
- Auto-Instrumentation không khả dụng (thường do các hạn chế về ngôn ngữ hoặc nền tảng)

Để sử dụng SDK, bạn cài đặt một gói đo lường nhỏ trong ứng dụng của mình và sau đó đo lường ứng dụng web, bất kỳ thành phần nền nào và JavaScript trong các trang web. Ứng dụng và các thành phần của nó không cần phải được lưu trữ trên Azure. Việc đo lường giám sát ứng dụng của bạn và chuyển hướng dữ liệu đo lường đến một tài nguyên Application Insights bằng cách sử dụng một mã thông báo duy nhất.

Một danh sách các phiên bản và tên SDK được lưu trữ trên GitHub. Để biết thêm thông tin, hãy truy cập [Phiên bản SDK](https://github.com/microsoft/ApplicationInsights-dotnet/blob/develop/docs/versions_and_names.md).

#### Bật qua OpenTelemetry

Microsoft đã làm việc với các bên liên quan của dự án từ hai dự án đo lường từ xa nguồn mở phổ biến trước đây, [OpenCensus](https://opencensus.io/) và [OpenTracing](https://opentracing.io/). Cùng nhau, chúng tôi đã giúp tạo ra một dự án duy nhất, OpenTelemetry. OpenTelemetry bao gồm các đóng góp từ tất cả các nhà cung cấp đám mây lớn và Quản lý hiệu suất ứng dụng (APM) và nằm trong [Cloud Native Computing Foundation (CNCF)](https://www.cncf.io/). Microsoft là một Thành viên Bạch kim của CNCF.

Một số thuật ngữ cũ trong Application Insights gây nhầm lẫn do sự hội tụ của ngành công nghiệp đối với OpenTelemetry. Bảng sau đây làm nổi bật những khác biệt này. Các thuật ngữ OpenTelemetry đang thay thế các thuật ngữ của Application Insights.

| Application Insights      | OpenTelemetry                             |
| ------------------------- | ----------------------------------------- |
| Autocollectors            | Instrumentation libraries                 |
| Channel                   | Exporter                                  |
| Codeless / Agent-based    | Autoinstrumentation                       |
| Traces                    | Logs                                      |
| Requests                  | Server Spans                              |
| Dependencies              | Other Span Types (Client, Internal, etc.) |
| Operation ID              | Trace ID                                  |
| ID or Operation Parent ID | Span ID                                   |

### Chọn một bài kiểm tra tính khả dụng

Sau khi bạn triển khai ứng dụng web hoặc trang web của mình, bạn có thể thiết lập các bài kiểm tra định kỳ để giám sát tính khả dụng và khả năng phản hồi. Application Insights gửi các yêu cầu web đến ứng dụng của bạn theo các khoảng thời gian đều đặn từ các điểm trên khắp thế giới. Nó có thể cảnh báo bạn nếu ứng dụng của bạn không phản hồi hoặc phản hồi quá chậm. Bạn có thể tạo tối đa 100 bài kiểm tra tính khả dụng cho mỗi tài nguyên Application Insights.

Các bài kiểm tra tính khả dụng không yêu cầu bất kỳ thay đổi nào đối với trang web bạn đang kiểm tra và hoạt động cho bất kỳ điểm cuối HTTP hoặc HTTPS nào có thể truy cập từ internet công cộng. Bạn cũng có thể kiểm tra tính khả dụng của một API REST mà dịch vụ của bạn phụ thuộc vào.

Bạn có thể tạo tối đa 100 bài kiểm tra tính khả dụng cho mỗi tài nguyên Application Insights và có ba loại bài kiểm tra tính khả dụng:

- **Kiểm tra tiêu chuẩn:** Đây là một loại kiểm tra tính khả dụng kiểm tra tính khả dụng của một trang web bằng cách gửi một yêu cầu duy nhất, tương tự như kiểm tra ping URL đã lỗi thời. Ngoài việc xác thực xem một điểm cuối có đang phản hồi và đo lường hiệu suất hay không, các kiểm tra Tiêu chuẩn cũng bao gồm tính hợp lệ của chứng chỉ TLS/SSL, kiểm tra thời gian sống chủ động, động từ yêu cầu HTTP (ví dụ: `GET`,`HEAD`, và `POST`), các tiêu đề tùy chỉnh và dữ liệu tùy chỉnh được liên kết với yêu cầu HTTP của bạn.
- **Kiểm tra TrackAvailability tùy chỉnh:** Nếu bạn quyết định tạo một ứng dụng tùy chỉnh để chạy các bài kiểm tra tính khả dụng, bạn có thể sử dụng phương thức [TrackAvailability()](https://learn.microsoft.com/en-us/dotnet/api/microsoft.applicationinsights.telemetryclient.trackavailability) để gửi kết quả đến Application Insights.
- [Kiểm tra ping URL (cổ điển)](https://learn.microsoft.com/en-us/azure/azure-monitor/app/monitor-web-app-availability): Bạn có thể tạo bài kiểm tra này thông qua cổng thông tin để xác thực xem một điểm cuối có đang phản hồi và đo lường hiệu suất liên quan đến phản hồi đó hay không. Bạn cũng có thể đặt các tiêu chí thành công tùy chỉnh kết hợp với các tính năng nâng cao hơn, như phân tích cú pháp các yêu cầu phụ thuộc và cho phép thử lại.

:bangbang: **Kiểm tra ping URL:** Vào ngày 30 tháng 9 năm 2026, các bài kiểm tra ping URL trong Application Insights sẽ bị ngừng hoạt động. Các bài kiểm tra ping URL hiện có sẽ bị xóa khỏi tài nguyên của bạn. Xem lại [giá cả](https://azure.microsoft.com/pricing/details/monitor) cho các bài kiểm tra tiêu chuẩn và [chuyển đổi](https://aka.ms/availabilitytestmigration) sang sử dụng chúng trước ngày 30 tháng 9 năm 2026 để đảm bảo bạn có thể tiếp tục chạy các bài kiểm tra tính khả dụng một bước trong tài nguyên Application Insights của mình.

### Khắc phục sự cố hiệu suất ứng dụng bằng cách sử dụng Application Map

Application Map giúp bạn phát hiện các điểm nghẽn về hiệu suất hoặc các điểm nóng về lỗi trên tất cả các thành phần của ứng dụng phân tán của bạn. Mỗi nút trên bản đồ đại diện cho một thành phần ứng dụng hoặc các phụ thuộc của nó; và có chỉ số hiệu suất chính về tình trạng và trạng thái cảnh báo. Bạn có thể chọn thông qua từ bất kỳ thành phần nào đến các chẩn đoán chi tiết hơn, chẳng hạn như các sự kiện Application Insights. Nếu ứng dụng của bạn sử dụng các dịch vụ Azure, bạn cũng có thể chọn thông qua đến các chẩn đoán Azure, chẳng hạn như các khuyến nghị của SQL Database Advisor.

Các thành phần là các bộ phận có thể triển khai độc lập của ứng dụng phân tán/vi dịch vụ của bạn. Các nhóm nhà phát triển và vận hành có khả năng hiển thị hoặc truy cập ở cấp độ mã vào dữ liệu đo lường được tạo bởi các thành phần ứng dụng này.

- Các thành phần khác với các phụ thuộc bên ngoài "được quan sát" như SQL, Event Hubs, v.v. mà nhóm/tổ chức của bạn có thể không có quyền truy cập vào (mã hoặc dữ liệu đo lường).
- Các thành phần chạy trên bất kỳ số lượng phiên bản máy chủ/vai trò/vùng chứa nào.
- Các thành phần có thể là các khóa đo lường Application Insights riêng biệt (ngay cả khi các đăng ký khác nhau) hoặc các vai trò khác nhau báo cáo cho một khóa đo lường Application Insights duy nhất. Trải nghiệm bản đồ xem trước hiển thị các thành phần bất kể cấu hình của chúng.

Bạn có thể xem toàn bộ cấu trúc liên kết ứng dụng trên nhiều cấp độ của các thành phần ứng dụng có liên quan. Các thành phần có thể là các tài nguyên Application Insights khác nhau, hoặc các vai trò khác nhau trong một tài nguyên duy nhất. Bản đồ ứng dụng tìm thấy các thành phần bằng cách theo dõi các cuộc gọi phụ thuộc HTTP được thực hiện giữa các máy chủ có cài đặt SDK Application Insights.

Trải nghiệm này bắt đầu bằng việc khám phá dần dần các thành phần. Khi bạn tải bản đồ ứng dụng lần đầu tiên, một tập hợp các truy vấn được kích hoạt để khám phá các thành phần liên quan đến thành phần này. Một nút ở góc trên bên trái cập nhật với số lượng thành phần trong ứng dụng của bạn khi chúng được khám phá.

Việc chọn **Cập nhật các thành phần bản đồ** sẽ làm mới với tất cả các thành phần được khám phá cho đến thời điểm đó. Tùy thuộc vào sự phức tạp của ứng dụng của bạn, việc này có thể mất một phút để tải.

Nếu tất cả các thành phần đều là các vai trò trong một tài nguyên Application Insights duy nhất, thì bước khám phá này là không cần thiết. Tải ban đầu cho một ứng dụng như vậy có tất cả các thành phần của nó.

![Application Map screenshot showing the initial load of an app where all of the components are roles within a single Application Insights resource.](https://learn.microsoft.com/en-us/training/wwl-azure/monitor-app-performance/media/application-map.png)

Một trong những mục tiêu chính của trải nghiệm này là có thể trực quan hóa các cấu trúc liên kết phức tạp với hàng trăm thành phần. Nhấp vào bất kỳ thành phần nào để xem các thông tin chi tiết liên quan và đi đến trải nghiệm phân loại hiệu suất và lỗi cho thành phần đó.

![Screenshot showing component details in the Application Map.](https://learn.microsoft.com/en-us/training/wwl-azure/monitor-app-performance/media/application-map-component.png)

Application Map sử dụng thuộc tính tên vai trò đám mây để xác định các thành phần trên bản đồ. Bạn có thể đặt hoặc ghi đè tên vai trò đám mây theo cách thủ công và thay đổi những gì được hiển thị trên Application Map.