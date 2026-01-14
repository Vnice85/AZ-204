# Azure Functions

## Khám phá Azure Functions

Azure Functions cho phép bạn phát triển các ứng dụng không máy chủ trên Microsoft Azure. Bạn có thể viết đúng đoạn mã mình cần cho vấn đề đang gặp phải, mà không phải lo lắng về toàn bộ ứng dụng hay cơ sở hạ tầng để chạy nó.

### Khám phá Azure Functions

Azure Functions là một giải pháp không máy chủ cho phép bạn viết ít mã hơn, duy trì ít cơ sở hạ tầng hơn và tiết kiệm chi phí. Thay vì lo lắng về việc triển khai và duy trì máy chủ, cơ sở hạ tầng đám mây cung cấp tất cả các tài nguyên cập nhật cần thiết để giữ cho các ứng dụng của bạn hoạt động.

Chúng tôi thường xây dựng các hệ thống để phản ứng với một loạt các sự kiện quan trọng. Cho dù bạn đang xây dựng một API web, phản hồi các thay đổi cơ sở dữ liệu, xử lý luồng dữ liệu IoT hay thậm chí quản lý hàng đợi thông điệp - mọi ứng dụng đều cần một cách để chạy một số mã khi các sự kiện này xảy ra.

Azure Functions hỗ trợ _triggers_ (kích hoạt), là các cách để bắt đầu thực thi mã của bạn, và _bindings_ (ràng buộc), là các cách để đơn giản hóa việc viết mã cho dữ liệu đầu vào và đầu ra. Có các dịch vụ tích hợp và tự động hóa khác trong Azure và tất cả chúng đều có thể giải quyết các vấn đề tích hợp và tự động hóa các quy trình kinh doanh. Tất cả chúng đều có thể định nghĩa đầu vào, hành động, điều kiện và đầu ra.

#### So sánh Azure Functions và Azure Logic Apps

Cả Functions và Logic Apps đều là các dịch vụ Azure cho phép khối lượng công việc không máy chủ. Azure Functions là một dịch vụ tính toán không máy chủ, trong khi Azure Logic Apps là một nền tảng tích hợp quy trình làm việc không máy chủ. Cả hai đều có thể tạo ra các _orchestrations_ (điều phối) phức tạp. Một orchestration là một tập hợp các hàm hoặc các bước, được gọi là các hành động trong Logic Apps, được thực thi để hoàn thành một tác vụ phức tạp.

Đối với Azure Functions, bạn phát triển các orchestration bằng cách viết mã và sử dụng [tiện ích mở rộng Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview). Đối với Logic Apps, bạn tạo các orchestration bằng cách sử dụng giao diện người dùng đồ họa (GUI) hoặc chỉnh sửa các tệp cấu hình.

Bảng sau liệt kê một số khác biệt chính giữa Functions và Logic Apps:

| Chủ đề             | Azure Functions                                                       | Logic Apps                                                                                             |
| ----------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Phát triển       | Ưu tiên mã (mệnh lệnh)                                               | Ưu tiên thiết kế (khai báo)                                                                           |
| Kết nối      | Khoảng một tá loại ràng buộc tích hợp, viết mã cho các ràng buộc tùy chỉnh  | Bộ sưu tập lớn các trình kết nối, Gói tích hợp doanh nghiệp cho các kịch bản B2B, xây dựng các trình kết nối tùy chỉnh |
| Hành động           | Mỗi hoạt động là một Azure function; viết mã cho các hàm hoạt động | Bộ sưu tập lớn các hành động có sẵn                                                                 |
| Giám sát        | Azure Application Insights                                            | Cổng thông tin Azure, nhật ký Azure Monitor                                                                       |
| Quản lý        | API REST, Visual Studio                                               | Cổng thông tin Azure, API REST, PowerShell, Visual Studio                                |
| Ngữ cảnh thực thi | Chạy trong Azure, hoặc cục bộ                                             | Chạy trong Azure, cục bộ, hoặc tại chỗ                                                                |

#### So sánh Functions và WebJobs

Giống như Azure Functions, Azure App Service WebJobs với WebJobs SDK là một dịch vụ tích hợp ưu tiên mã được thiết kế cho các nhà phát triển. Cả hai đều được xây dựng trên Azure App Service và hỗ trợ các tính năng như tích hợp kiểm soát nguồn, xác thực và giám sát với tích hợp Application Insights.

Azure Functions được xây dựng trên WebJobs SDK, vì vậy nó chia sẻ nhiều trình kích hoạt sự kiện và kết nối đến các dịch vụ Azure khác. Dưới đây là một số yếu tố cần xem xét khi bạn đang chọn giữa Azure Functions và WebJobs với WebJobs SDK:

| Yếu tố                                      | Functions                                                                                                                                                                 | WebJobs với WebJobs SDK                                                                                                             |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Mô hình ứng dụng không máy chủ với khả năng tự động thay đổi quy mô | Có                                                                                                                                                                       | Không                                                                                                                                   |
| Phát triển và kiểm tra trong trình duyệt                 | Có                                                                                                                                                                       | Không                                                                                                                                   |
| Định giá theo mức sử dụng                         | Có                                                                                                                                                                       | Không                                                                                                                                   |
| Tích hợp với Logic Apps                 | Có                                                                                                                                                                       | Không                                                                                                                                   |
| Kích hoạt sự kiện                              | Hẹn giờ<br>Hàng đợi và blob Azure Storage<br>Hàng đợi và chủ đề Azure Service Bus<br>Azure Cosmos DB<br>Azure Event Hubs<br>HTTP/Webhook (GitHub, Slack)<br>Azure Event Grid | Hẹn giờ<br>Hàng đợi và blob Azure Storage<br>Hàng đợi và chủ đề Azure Service Bus<br>Azure Cosmos DB<br>Azure Event Hubs<br>Hệ thống tệp |

Azure Functions mang lại năng suất phát triển cao hơn so với Azure App Service WebJobs. Nó cũng cung cấp nhiều tùy chọn hơn cho ngôn ngữ lập trình, môi trường phát triển, tích hợp dịch vụ Azure và định giá. Đối với hầu hết các kịch bản, đây là lựa chọn tốt nhất.

### So sánh các tùy chọn lưu trữ Azure Functions

Khi bạn tạo một ứng dụng hàm trong Azure, bạn phải chọn một gói lưu trữ cho ứng dụng của mình. Azure cung cấp cho bạn các tùy chọn lưu trữ này cho mã hàm của bạn:

| Tùy chọn lưu trữ                                                                                                 | Dịch vụ              | Tính khả dụng             | Hỗ trợ container |
| -------------------------------------------------------------------------------------------------------------- | -------------------- | ------------------------ | ----------------- |
| **[Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/consumption-plan)**               | Azure Functions      | Khả dụng rộng rãi (GA) | Không              |
| **[Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)**     | Azure Functions      | GA                       | Không              |
| **[Premium plan](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan)**             | Azure Functions      | GA                       | Linux             |
| **[Dedicated plan](https://learn.microsoft.com/en-us/azure/azure-functions/dedicated-plan)**                   | Azure Functions      | GA                       | Linux             |
| **[Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting)** | Azure Container Apps | GA                       | Linux             |

Cơ sở hạ tầng Azure App Service tạo điều kiện cho việc lưu trữ Azure Functions trên cả máy ảo Linux và Windows. Tùy chọn lưu trữ bạn chọn quyết định các hành vi sau:

- Cách ứng dụng hàm của bạn được mở rộng quy mô.
- Các tài nguyên có sẵn cho mỗi phiên bản ứng dụng hàm.
- Hỗ trợ các chức năng nâng cao, chẳng hạn như kết nối Mạng ảo Azure.
- Hỗ trợ các container Linux.

Gói bạn chọn cũng ảnh hưởng đến chi phí chạy mã hàm của bạn.

#### Tổng quan về các gói

Sau đây là tóm tắt các lợi ích của các tùy chọn lưu trữ khác nhau:

##### Gói Consumption

Gói Consumption là gói lưu trữ mặc định. Thanh toán cho các tài nguyên tính toán chỉ khi các hàm của bạn đang chạy (trả tiền theo mức sử dụng) với khả năng tự động thay đổi quy mô. Trên gói Consumption, các phiên bản của máy chủ Functions được thêm và xóa động dựa trên số lượng sự kiện đến.

##### Gói Flex Consumption

Có được khả năng mở rộng cao với các lựa chọn tính toán, mạng ảo và thanh toán theo mức sử dụng. Trên gói Flex Consumption, các phiên bản của máy chủ Functions được thêm và xóa động dựa trên đồng thời mỗi phiên bản đã cấu hình và số lượng sự kiện đến.

Bạn có thể giảm thời gian khởi động nguội bằng cách chỉ định số lượng phiên bản được cung cấp trước (luôn sẵn sàng). Tự động thay đổi quy mô dựa trên nhu cầu.

##### Gói Premium

Tự động thay đổi quy mô dựa trên nhu cầu sử dụng các worker được làm nóng trước, chạy các ứng dụng không bị trễ sau khi không hoạt động, chạy trên các phiên bản mạnh mẽ hơn và kết nối với các mạng ảo.

Xem xét gói Azure Functions Premium trong các tình huống sau:

- Ứng dụng hàm của bạn chạy liên tục hoặc gần như liên tục.
- Bạn muốn kiểm soát nhiều hơn các phiên bản của mình và muốn triển khai nhiều ứng dụng hàm trên cùng một gói với khả năng thay đổi quy mô theo sự kiện.
- Bạn có số lượng thực thi nhỏ lớn và hóa đơn thực thi cao, nhưng GB-giây thấp trong gói Consumption.
- Bạn cần nhiều tùy chọn CPU hoặc bộ nhớ hơn so với các gói Consumption.
- Mã của bạn cần chạy lâu hơn thời gian thực thi tối đa cho phép trên gói Consumption.
- Bạn yêu cầu kết nối mạng ảo.
- Bạn muốn cung cấp một hình ảnh Linux tùy chỉnh để chạy các hàm của mình.

##### Gói Dedicated

Chạy các hàm của bạn trong một gói App Service với mức giá gói App Service thông thường. Tốt nhất cho các kịch bản chạy dài nơi Durable Functions không thể được sử dụng.

Xem xét một gói App Service trong các tình huống sau:

- Bạn phải có hóa đơn có thể dự đoán hoàn toàn, hoặc bạn cần mở rộng quy mô các phiên bản theo cách thủ công.
- Bạn muốn chạy nhiều ứng dụng web và ứng dụng hàm trên cùng một gói
- Bạn cần truy cập vào các lựa chọn kích thước tính toán lớn hơn.
- Cô lập tính toán hoàn toàn và truy cập mạng an toàn được cung cấp bởi một App Service Environment (ASE).
- Sử dụng bộ nhớ cao và quy mô lớn (ASE).

##### Container Apps

Tạo và triển khai các ứng dụng hàm được đóng gói trong một môi trường được quản lý hoàn toàn được lưu trữ bởi Azure Container Apps.

Sử dụng mô hình lập trình Azure Functions để xây dựng các ứng dụng hàm gốc đám mây, không máy chủ, dựa trên sự kiện. Chạy các hàm của bạn cùng với các vi dịch vụ, API, trang web và quy trình làm việc khác dưới dạng các chương trình được lưu trữ trong container.

Xem xét lưu trữ các hàm của bạn trên Container Apps trong các tình huống sau:

- Bạn muốn đóng gói các thư viện tùy chỉnh với mã hàm của bạn để hỗ trợ các ứng dụng nghiệp vụ.
- Bạn cần di chuyển việc thực thi mã từ các ứng dụng tại chỗ hoặc cũ sang các vi dịch vụ gốc đám mây chạy trong các container.
- Bạn muốn tránh chi phí và sự phức tạp của việc quản lý các cụm Kubernetes và tính toán chuyên dụng.
- Bạn cần sức mạnh xử lý cao cấp được cung cấp bởi các tài nguyên tính toán CPU chuyên dụng cho các hàm của bạn.

#### Thời gian chờ của ứng dụng hàm

Thuộc tính `functionTimeout` trong tệp dự án _host.json_ chỉ định thời gian chờ cho các hàm trong một ứng dụng hàm. Thuộc tính này áp dụng cụ thể cho việc thực thi hàm. Sau khi trình kích hoạt bắt đầu thực thi hàm, hàm cần trả về/phản hồi trong thời gian chờ.

Bảng sau cho thấy các giá trị mặc định và tối đa (tính bằng phút) cho các gói cụ thể:

| Gói                  | Mặc định | Tối đa¹   |
| --------------------- | ------- | ---------- |
| Gói Flex Consumption | 30      | Không giới hạn² |
| Gói Premium          | 30⁴     | Không giới hạn² |
| Gói Dedicated        | 30⁴     | Không giới hạn³ |
| Container Apps        | 30      | Không giới hạn⁵ |
| Gói Consumption      | 5       | 10         |

¹ Bất kể cài đặt thời gian chờ của ứng dụng hàm, 230 giây là thời gian tối đa mà một hàm được kích hoạt HTTP có thể mất để phản hồi một yêu cầu. Điều này là do thời gian chờ không hoạt động mặc định của Azure Load Balancer. Đối với thời gian xử lý dài hơn, hãy xem xét sử dụng [mô hình không đồng bộ Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview#async-http) hoặc hoãn công việc thực tế và trả về một phản hồi ngay lập tức.  
² Không có thời gian chờ thực thi tối đa nào được áp dụng. Tuy nhiên, thời gian gia hạn được cấp cho một lần thực thi hàm là 60 phút trong quá trình mở rộng quy mô cho các gói Flex Consumption và Premium, và thời gian gia hạn là 10 phút trong quá trình cập nhật nền tảng.  
³ Yêu cầu gói App Service được đặt thành [Always On](https://learn.microsoft.com/en-us/azure/azure-functions/dedicated-plan#always-on). Thời gian gia hạn là 10 phút trong quá trình cập nhật nền tảng.  
⁴ Thời gian chờ mặc định cho phiên bản 1.x của thời gian chạy máy chủ Functions là _không giới hạn_.  
⁵ Khi số lượng bản sao tối thiểu được đặt thành 0, thời gian chờ mặc định phụ thuộc vào các trình kích hoạt cụ thể được sử dụng trong ứng dụng.

#### Yêu cầu tài khoản lưu trữ

Trên bất kỳ gói nào, một ứng dụng hàm yêu cầu một tài khoản Azure Storage chung, hỗ trợ Azure Blob, Queue, Files và Table storage. Điều này là do Functions dựa vào Azure Storage cho các hoạt động như quản lý trình kích hoạt và ghi nhật ký thực thi hàm, nhưng một số tài khoản lưu trữ không hỗ trợ hàng đợi và bảng.

Cùng một tài khoản lưu trữ được sử dụng bởi ứng dụng hàm của bạn cũng có thể được sử dụng bởi các trình kích hoạt và ràng buộc của bạn để lưu trữ dữ liệu ứng dụng của bạn. Tuy nhiên, đối với các hoạt động yêu cầu lưu trữ nhiều, bạn nên sử dụng một tài khoản lưu trữ riêng biệt.

### Mở rộng quy mô Azure Functions

Bảng sau so sánh hành vi mở rộng quy mô của các gói lưu trữ khác nhau. Số lượng phiên bản tối đa được cung cấp trên cơ sở mỗi ứng dụng hàm (Consumption) hoặc mỗi gói (Premium/Dedicated), trừ khi có quy định khác.

| Gói                  | Mở rộng quy mô                                                                                                                                                                                                   | Số lượng phiên bản tối đa                                                            |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Gói Consumption      | Theo sự kiện. Tự động mở rộng quy mô, ngay cả trong thời gian tải cao. Cơ sở hạ tầng Functions mở rộng quy mô tài nguyên CPU và bộ nhớ bằng cách thêm nhiều phiên bản dựa trên số lượng sự kiện kích hoạt đến. | Windows: 200<br>Linux: 100¹                                                |
| Gói Flex Consumption | Mở rộng quy mô theo hàm. Các quyết định mở rộng quy mô theo sự kiện được tính toán trên cơ sở từng hàm, cung cấp một cách xác định hơn để mở rộng quy mô các hàm trong ứng dụng của bạn.                                       | Chỉ giới hạn bởi tổng bộ nhớ sử dụng của tất cả các phiên bản trên một khu vực nhất định. |
| Gói Premium          | Theo sự kiện. Tự động mở rộng quy mô dựa trên số lượng sự kiện mà các hàm của nó được kích hoạt.                                                                                                    | Windows: 100<br>Linux: 20-100²                                             |
| Gói Dedicated³       | Thủ công/tự động thay đổi quy mô                                                                                                                                                                                            | 10-30<br>100 (ASE)                                                         |
| Container Apps        | Theo sự kiện. Tự động mở rộng quy mô bằng cách thêm nhiều phiên bản của máy chủ Functions, dựa trên số lượng sự kiện mà các hàm của nó được kích hoạt.                                                    | 10-300⁴                                                                    |

1. Trong quá trình mở rộng quy mô, hiện có giới hạn 500 phiên bản mỗi đăng ký mỗi giờ cho các ứng dụng Linux 1. trên gói Consumption.
2. Ở một số khu vực, các ứng dụng Linux trên gói Premium có thể mở rộng quy mô lên 100 phiên bản.
3. Để biết các giới hạn cụ thể cho các tùy chọn gói App Service khác nhau, hãy xem [giới hạn gói App Service](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#app-service-limits).
4. Trên Container Apps, bạn có thể đặt số lượng bản sao tối đa, được tôn trọng miễn là có đủ quota lõi.

## Phát triển Azure Functions

Functions chia sẻ một vài khái niệm và thành phần kỹ thuật cốt lõi, bất kể ngôn ngữ hoặc ràng buộc bạn sử dụng.

### Khám phá phát triển Azure Functions

Một ứng dụng hàm cung cấp một ngữ cảnh thực thi trong Azure nơi các hàm của bạn chạy. Do đó, nó là đơn vị triển khai và quản lý cho các hàm của bạn. Một ứng dụng hàm được cấu thành từ một hoặc nhiều hàm riêng lẻ được quản lý, triển khai và mở rộng quy mô cùng nhau. Tất cả các hàm trong một ứng dụng hàm chia sẻ cùng một gói định giá, phương pháp triển khai và phiên bản thời gian chạy. Hãy nghĩ về một ứng dụng hàm như một cách để tổ chức và quản lý chung các hàm của bạn.

:information_source: Trong Functions 2.x, tất cả các hàm trong một ứng dụng hàm phải được viết bằng cùng một ngôn ngữ. Trong các phiên bản trước của thời gian chạy Azure Functions, điều này không bắt buộc.

#### Phát triển và kiểm tra Azure Functions cục bộ

Functions giúp dễ dàng sử dụng trình chỉnh sửa mã và công cụ phát triển yêu thích của bạn để tạo và kiểm tra các hàm trên máy tính cục bộ của bạn. Các hàm cục bộ của bạn có thể kết nối với các dịch vụ Azure trực tiếp, và bạn có thể gỡ lỗi chúng trên máy tính cục bộ của mình bằng cách sử dụng toàn bộ thời gian chạy Functions.

Cách bạn phát triển các hàm trên máy tính cục bộ của bạn phụ thuộc vào ngôn ngữ và sở thích công cụ của bạn. Để biết thêm thông tin, hãy xem [Mã hóa và kiểm tra Azure Functions cục bộ](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local).

:information_source: Do các hạn chế trong việc chỉnh sửa mã hàm trong cổng thông tin Azure, bạn nên phát triển các hàm của mình cục bộ và xuất bản dự án mã của bạn lên một ứng dụng hàm trong Azure. Để biết thêm thông tin, hãy xem [Các hạn chế phát triển trong cổng thông tin Azure](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings#development-limitations-in-the-azure-portal)

##### Các tệp dự án cục bộ

Một thư mục dự án Functions chứa các tệp sau trong thư mục gốc của dự án, bất kể ngôn ngữ:

- `host.json`
- `local.settings.json`
- Các tệp khác trong dự án phụ thuộc vào ngôn ngữ và các hàm cụ thể của bạn.

Tệp siêu dữ liệu `host.json` chứa các tùy chọn cấu hình ảnh hưởng đến tất cả các hàm trong một phiên bản ứng dụng hàm. Các tùy chọn cấu hình ứng dụng hàm khác được quản lý tùy thuộc vào nơi ứng dụng hàm chạy:

- **Được triển khai lên Azure:** trong cài đặt ứng dụng của bạn
- **Trên máy tính cục bộ của bạn:** trong tệp `local.settings.json`.

Các cấu hình trong `host.json` liên quan đến các ràng buộc được áp dụng như nhau cho mỗi hàm trong ứng dụng hàm. Bạn cũng có thể ghi đè hoặc áp dụng các cài đặt cho mỗi môi trường bằng cách sử dụng cài đặt ứng dụng. Để tìm hiểu thêm, hãy xem [tham chiếu host.json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json).

Tệp `local.settings.json` lưu trữ các cài đặt ứng dụng và các cài đặt được sử dụng bởi các công cụ phát triển cục bộ. Các cài đặt trong tệp `local.settings.json` chỉ được sử dụng khi bạn đang chạy dự án của mình cục bộ. Khi bạn xuất bản dự án của mình lên Azure, hãy đảm bảo cũng thêm bất kỳ cài đặt bắt buộc nào vào cài đặt ứng dụng cho ứng dụng hàm.

:bangbang: Vì `local.settings.json` có thể chứa các bí mật, chẳng hạn như chuỗi kết nối, bạn không nên lưu trữ nó trong một kho lưu trữ từ xa.

##### Đồng bộ hóa cài đặt

Khi bạn phát triển các hàm của mình cục bộ, bất kỳ cài đặt cục bộ nào được yêu cầu bởi ứng dụng của bạn cũng phải có mặt trong cài đặt ứng dụng của ứng dụng hàm đã triển khai. Bạn cũng có thể tải xuống các cài đặt hiện tại từ ứng dụng hàm về dự án cục bộ của mình.

### Tạo các trình kích hoạt và ràng buộc

Một trình kích hoạt định nghĩa cách một hàm được gọi và một hàm phải có chính xác một trình kích hoạt. Các trình kích hoạt có dữ liệu liên quan, thường được cung cấp dưới dạng tải trọng của hàm.

Ràng buộc với một hàm là một cách kết nối khai báo một tài nguyên khác với hàm; các ràng buộc có thể được kết nối dưới dạng _ràng buộc đầu vào_, _ràng buộc đầu ra_ hoặc cả hai. Dữ liệu từ các ràng buộc được cung cấp cho hàm dưới dạng các tham số.

Bạn có thể kết hợp các ràng buộc khác nhau để phù hợp với nhu cầu của mình. Các ràng buộc là tùy chọn và một hàm có thể có một hoặc nhiều ràng buộc đầu vào và/hoặc đầu ra.

Các trình kích hoạt và ràng buộc cho phép bạn tránh mã hóa cứng quyền truy cập vào các dịch vụ khác. Hàm của bạn nhận dữ liệu (ví dụ: nội dung của một thông điệp hàng đợi) trong các tham số hàm. Bạn gửi dữ liệu (ví dụ: để tạo một thông điệp hàng đợi) bằng cách sử dụng giá trị trả về của hàm.

Khi bạn phát triển các hàm của mình cục bộ, bạn cần xem xét hành vi của trình kích hoạt và ràng buộc. Đối với các trình kích hoạt HTTP, bạn có thể gọi điểm cuối HTTP trên máy tính cục bộ, sử dụng `http://localhost/`. Đối với các hàm không kích hoạt HTTP, có một số tùy chọn để chạy cục bộ:

- Cách dễ nhất để kiểm tra các ràng buộc trong quá trình phát triển cục bộ là sử dụng các chuỗi kết nối nhắm mục tiêu các dịch vụ Azure trực tiếp. Bạn có thể nhắm mục tiêu các dịch vụ trực tiếp bằng cách thêm các cài đặt chuỗi kết nối thích hợp vào mảng `Values` trong tệp local.settings.json. Khi bạn làm điều này, các lần thực thi cục bộ trong quá trình kiểm tra sử dụng dữ liệu dịch vụ trực tiếp. Vì lý do này, hãy xem xét thiết lập các dịch vụ riêng biệt để sử dụng trong quá trình phát triển và kiểm tra, và sau đó chuyển sang các dịch vụ khác trong quá trình sản xuất.
- Đối với các trình kích hoạt dựa trên lưu trữ, bạn có thể sử dụng [trình giả lập Azurite cục bộ](/en-us/azure/storage/common/storage-use-azurite) khi kiểm tra các hàm với các ràng buộc Azure Storage (Queue Storage, Blob Storage và Table Storage), mà không cần phải kết nối với các dịch vụ lưu trữ từ xa.
- Bạn có thể chạy thủ công các hàm kích hoạt không phải HTTP bằng cách sử dụng các điểm cuối quản trị đặc biệt. Để biết thêm thông tin, hãy xem [Chạy thủ công một hàm không kích hoạt HTTP](/en-us/azure/azure-functions/functions-manually-run-non-http).

#### Định nghĩa trình kích hoạt và ràng buộc

Các trình kích hoạt và ràng buộc được định nghĩa khác nhau tùy thuộc vào ngôn ngữ phát triển.

| Ngôn ngữ                                | Định cấu hình các trình kích hoạt và ràng buộc bằng cách...                   |
| --------------------------------------- | ------------------------------------------------------- |
| Thư viện lớp C#                        | Trang trí các phương thức và tham số bằng các thuộc tính C#    |
| Java                                    | Trang trí các phương thức và tham số bằng các chú thích Java |
| JavaScript/PowerShell/Python/TypeScript | Cập nhật lược đồ _function.json_                         |

Đối với các ngôn ngữ dựa vào _function.json_, cổng thông tin cung cấp giao diện người dùng để thêm các ràng buộc trong tab **Tích hợp**. Bạn cũng có thể chỉnh sửa trực tiếp tệp trong cổng thông tin trong tab **Mã + kiểm tra** của hàm của bạn.

Trong .NET và Java, loại tham số định nghĩa kiểu dữ liệu cho dữ liệu đầu vào. Ví dụ, sử dụng `string` để ràng buộc với văn bản của một trình kích hoạt hàng đợi, một mảng byte để đọc dưới dạng nhị phân, và một kiểu tùy chỉnh để giải tuần tự hóa thành một đối tượng. Vì các hàm thư viện lớp .NET và các hàm Java không dựa vào _function.json_ cho các định nghĩa ràng buộc, chúng không thể được tạo và chỉnh sửa trong cổng thông tin. Việc chỉnh sửa cổng thông tin C# dựa trên tập lệnh C#, sử dụng _function.json_ thay vì các thuộc tính.

Đối với các ngôn ngữ được nhập động như JavaScript, hãy sử dụng thuộc tính `dataType` trong tệp _function.json_. Ví dụ, để đọc nội dung của một yêu cầu HTTP ở định dạng nhị phân, hãy đặt `dataType` thành `binary`:

```json
{
  "dataType": "binary",
  "type": "httpTrigger",
  "name": "req",
  "direction": "in"
}
```

Các tùy chọn khác cho `dataType` là `stream` và `string`.

#### Hướng ràng buộc

Tất cả các trình kích hoạt và ràng buộc đều có một thuộc tính hướng trong tệp _function.json_:

- Đối với các trình kích hoạt, hướng luôn là `in`
- Các ràng buộc đầu vào và đầu ra sử dụng `in` và `out`
- Một số ràng buộc hỗ trợ một hướng đặc biệt `inout`. Nếu bạn sử dụng `inout`, chỉ có **trình chỉnh sửa Nâng cao** là có sẵn thông qua tab **Tích hợp** trong cổng thông tin.

Khi bạn sử dụng các thuộc tính trong một thư viện lớp để cấu hình các trình kích hoạt và ràng buộc, hướng được cung cấp trong một hàm tạo thuộc tính hoặc được suy ra từ loại tham số.

#### Ví dụ về trình kích hoạt và ràng buộc Azure Functions

Giả sử bạn muốn ghi một hàng mới vào Azure Table storage bất cứ khi nào một thông điệp mới xuất hiện trong Azure Queue storage. Kịch bản này có thể được triển khai bằng cách sử dụng một trình kích hoạt Azure Queue storage và một ràng buộc đầu ra Azure Table storage.

Đây là một tệp _function.json_ cho kịch bản này.

```json
{
  "disabled": false,
  "bindings": [
    {
      "type": "queueTrigger",
      "direction": "in",
      "name": "myQueueItem",
      "queueName": "myqueue-items",
      "connection": "MyStorageConnectionAppSetting"
    },
    {
      "tableName": "Person",
      "connection": "MyStorageConnectionAppSetting",
      "name": "tableBinding",
      "type": "table",
      "direction": "out"
    }
  ]
}
```

Phần tử đầu tiên trong mảng `bindings` là trình kích hoạt Queue storage. Các thuộc tính `type` và `direction` xác định trình kích hoạt. Thuộc tính `name` xác định tham số hàm nhận nội dung thông điệp hàng đợi. Tên hàng đợi để giám sát nằm trong `queueName`, và chuỗi kết nối nằm trong cài đặt ứng dụng được xác định bởi `connection`.

Phần tử thứ hai trong mảng `bindings` là ràng buộc đầu ra Azure Table Storage. Các thuộc tính `type` và `direction` xác định ràng buộc. Thuộc tính `name` chỉ định cách hàm cung cấp hàng bảng mới, trong trường hợp này bằng cách sử dụng giá trị trả về của hàm. Tên bảng nằm trong `tableName`, và chuỗi kết nối nằm trong cài đặt ứng dụng được xác định bởi `connection`.

##### Ví dụ về hàm C#

Sau đây là ví dụ tương tự được biểu diễn trong một hàm C#. Cùng thông tin trình kích hoạt và ràng buộc, tên hàng đợi và bảng, tài khoản lưu trữ và tham số hàm cho đầu vào và đầu ra được cung cấp bởi các thuộc tính thay vì tệp _function.json_.

```csharp
public static class QueueTriggerTableOutput
{
    [FunctionName("QueueTriggerTableOutput")]
    [return: Table("outTable", Connection = "MY_TABLE_STORAGE_ACCT_APP_SETTING")]
    public static Person Run(
        [QueueTrigger("myqueue-items", Connection = "MY_STORAGE_ACCT_APP_SETTING")]JObject order,
        ILogger log)
    {
        return new Person() {
                PartitionKey = "Orders",
                RowKey = Guid.NewGuid().ToString(),
                Name = order["Name"].ToString(),
                MobileNumber = order["MobileNumber"].ToString() };
    }
}

public class Person
{
    public string PartitionKey { get; set; }
    public string RowKey { get; set; }
    public string Name { get; set; }
    public string MobileNumber { get; set; }
}
```

### Kết nối các hàm với các dịch vụ Azure

Là một thực hành bảo mật tốt nhất, Azure Functions tận dụng chức năng cài đặt ứng dụng của Azure App Service để giúp bạn lưu trữ các chuỗi, khóa và các mã thông báo khác cần thiết để kết nối với các dịch vụ khác một cách an toàn hơn. Các cài đặt ứng dụng trong Azure được lưu trữ mã hóa và được truy cập tại thời gian chạy bởi ứng dụng của bạn dưới dạng các cặp `name` `value` biến môi trường. Đối với các trình kích hoạt và ràng buộc yêu cầu một thuộc tính kết nối, bạn đặt tên cài đặt ứng dụng thay vì chuỗi kết nối thực tế. Bạn không thể cấu hình một ràng buộc trực tiếp bằng một chuỗi kết nối hoặc khóa.

Nhà cung cấp cấu hình mặc định sử dụng các biến môi trường. Các biến này được định nghĩa trong cài đặt ứng dụng khi chạy trong Azure và trong tệp cài đặt cục bộ khi phát triển cục bộ.

#### Cấu hình kết nối dựa trên danh tính

Một số kết nối trong Azure Functions được cấu hình để sử dụng một danh tính thay vì một bí mật. Hỗ trợ phụ thuộc vào tiện ích mở rộng sử dụng kết nối. Trong một số trường hợp, một chuỗi kết nối vẫn có thể được yêu cầu trong Functions mặc dù dịch vụ mà bạn đang kết nối hỗ trợ các kết nối dựa trên danh tính.

:information_source: Một ứng dụng chạy trong gói Consumption hoặc Elastic Premium, sử dụng các cài đặt `WEBSITE_AZUREFILESCONNECTIONSTRING` và `WEBSITE_CONTENTSHARE` khi kết nối với Azure Files trên tài khoản lưu trữ được sử dụng bởi ứng dụng hàm của bạn. Azure Files không hỗ trợ sử dụng danh tính được quản lý khi truy cập chia sẻ tệp.

Khi được lưu trữ trong dịch vụ Azure Functions, các kết nối dựa trên danh tính sử dụng một danh tính được quản lý. Danh tính được gán hệ thống được sử dụng theo mặc định, mặc dù một danh tính được gán người dùng có thể được chỉ định bằng các thuộc tính `credential` và `clientID`. Việc cấu hình một danh tính được gán người dùng với một ID tài nguyên **không** được hỗ trợ. Khi chạy trong các ngữ cảnh khác, chẳng hạn như phát triển cục bộ, danh tính nhà phát triển của bạn được sử dụng thay thế, mặc dù điều này có thể được tùy chỉnh.

#### Cấp quyền cho danh tính

Các danh tính phải có quyền để thực hiện các hành động dự định. Điều này thường được thực hiện bằng cách gán một vai trò trong kiểm soát truy cập dựa trên vai trò của Azure hoặc chỉ định danh tính trong một chính sách truy cập, tùy thuộc vào dịch vụ mà bạn đang kết nối.

:bangbang: Một số quyền có thể được phơi bày bởi dịch vụ mục tiêu mà không cần thiết cho tất cả các ngữ cảnh. Khi có thể, hãy tuân thủ **nguyên tắc ít đặc quyền nhất**, chỉ cấp cho danh tính các đặc quyền cần thiết.