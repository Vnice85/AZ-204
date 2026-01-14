# Microsoft Graph

## Khám phá Microsoft Graph

Sử dụng kho dữ liệu phong phú trong Microsoft Graph để xây dựng các ứng dụng cho các tổ chức và người tiêu dùng tương tác với hàng triệu người dùng.

### Khám phá Microsoft Graph

Microsoft Graph là cổng dẫn đến dữ liệu và thông tin tình báo trong Microsoft 365. Nó cung cấp một mô hình lập trình thống nhất mà bạn có thể sử dụng để truy cập một lượng lớn dữ liệu trong Microsoft 365, Windows 10 và Enterprise Mobility + Security.

![Microsoft Graph, Microsoft Graph data connect, and Microsoft Graph connectors enable extending Microsoft 365 experiences and building intelligent apps.](https://learn.microsoft.com/en-us/training/wwl-azure/microsoft-graph/media/microsoft-graph-data-connectors.png)

Trong nền tảng Microsoft 365, ba thành phần chính hỗ trợ việc truy cập và luồng dữ liệu:

- Microsoft Graph API cung cấp một điểm cuối duy nhất, `https://graph.microsoft.com`. Bạn có thể sử dụng các API REST hoặc SDK để truy cập điểm cuối. Microsoft Graph cũng bao gồm các dịch vụ quản lý danh tính người dùng và thiết bị, quyền truy cập, tuân thủ và bảo mật.

- [Microsoft Graph connectors](https://learn.microsoft.com/en-us/microsoftsearch/connectors-overview) hoạt động theo hướng đầu vào, **cung cấp dữ liệu bên ngoài đám mây của Microsoft vào các dịch vụ và ứng dụng của Microsoft Graph**, để nâng cao trải nghiệm Microsoft 365 như Microsoft Search. Các trình kết nối tồn tại cho nhiều nguồn dữ liệu được sử dụng phổ biến như Box, Google Drive, Jira và Salesforce.

- [Microsoft Graph Data Connect](https://learn.microsoft.com/en-us/graph/overview#access-microsoft-graph-data-at-scale-using-microsoft-graph-data-connect) cung cấp một bộ công cụ để hợp lý hóa việc cung cấp **dữ liệu Microsoft Graph một cách an toàn và có thể mở rộng cho các kho dữ liệu Azure phổ biến**. Dữ liệu được lưu vào bộ nhớ đệm đóng vai trò là nguồn dữ liệu cho các công cụ phát triển Azure mà bạn có thể sử dụng để xây dựng các ứng dụng thông minh.

### Truy vấn Microsoft Graph bằng cách sử dụng REST

Microsoft Graph là một API web RESTful cho phép bạn truy cập các tài nguyên dịch vụ Đám mây của Microsoft. Sau khi bạn đăng ký ứng dụng của mình và nhận mã thông báo xác thực cho người dùng hoặc dịch vụ, bạn có thể thực hiện các yêu cầu đến Microsoft Graph API.

Microsoft Graph API định nghĩa hầu hết các tài nguyên, phương thức và liệt kê của nó trong không gian tên OData, `microsoft.graph`, trong [siêu dữ liệu Microsoft Graph](https://learn.microsoft.com/en-us/graph/traverse-the-graph#microsoft-graph-api-metadata). Một vài bộ API được định nghĩa trong các không gian tên con của chúng, chẳng hạn như [API bản ghi cuộc gọi](https://learn.microsoft.com/en-us/graph/api/resources/callrecords-api-overview) định nghĩa các tài nguyên như [callRecord](https://learn.microsoft.com/en-us/graph/api/resources/callrecords-callrecord) trong `microsoft.graph.callRecords`.

Trừ khi được chỉ định rõ ràng trong chủ đề tương ứng, hãy giả định các loại, phương thức và liệt kê là một phần của không gian tên `microsoft.graph`.

#### Gọi một phương thức REST API

Để đọc hoặc ghi vào một tài nguyên như người dùng hoặc thư điện tử, hãy xây dựng một yêu cầu trông giống như ví dụ sau:

```http
{HTTP method} https://graph.microsoft.com/{version}/{resource}?{query-parameters}
```

Các thành phần của một yêu cầu bao gồm:

- `{HTTP method}` - Phương thức HTTP được sử dụng trong yêu cầu đến Microsoft Graph.
- `{version}` - Phiên bản của Microsoft Graph API mà ứng dụng của bạn đang sử dụng.
- `{resource}` - Tài nguyên trong Microsoft Graph mà bạn đang tham chiếu.
- `{query-parameters}` - Các tùy chọn truy vấn OData tùy chọn hoặc các tham số phương thức REST tùy chỉnh phản hồi.

Sau khi bạn thực hiện một yêu cầu, một phản hồi được trả về bao gồm:

- Mã trạng thái - Mã trạng thái HTTP cho biết thành công hay thất bại.
- Thông điệp phản hồi - Dữ liệu bạn yêu cầu hoặc kết quả của hoạt động. Thông điệp phản hồi có thể trống cho một số hoạt động.
- `nextLink` - Nếu yêu cầu của bạn trả về nhiều dữ liệu, bạn cần phân trang thông qua nó bằng cách sử dụng URL được trả về trong `@odata.nextLink`.

#### Các phương thức HTTP

Microsoft Graph sử dụng phương thức HTTP trên yêu cầu của bạn để xác định yêu cầu của bạn đang làm gì. API hỗ trợ các phương thức sau.

| Phương thức | Mô tả                                                 |
| ----------- | ----------------------------------------------------- |
| GET         | Đọc dữ liệu từ một tài nguyên.                        |
| POST        | Tạo một tài nguyên mới, hoặc thực hiện một hành động. |
| PATCH       | Cập nhật một tài nguyên với các giá trị mới.          |
| PUT         | Thay thế một tài nguyên bằng một tài nguyên mới.      |
| DELETE      | Xóa một tài nguyên.                                   |

- Đối với các phương thức CRUD `GET` và `DELETE`, không yêu cầu phần thân yêu cầu.
- Các phương thức `POST`, `PATCH` và `PUT` yêu cầu phần thân yêu cầu được chỉ định ở định dạng JSON chứa thông tin bổ sung. Chẳng hạn như các giá trị cho các thuộc tính của tài nguyên.

#### Phiên bản

Microsoft Graph hiện hỗ trợ hai phiên bản: `v1.0` và `beta`.

- `v1.0` bao gồm các API khả dụng rộng rãi. Sử dụng phiên bản v1.0 cho tất cả các ứng dụng sản xuất.
- `beta` bao gồm các API hiện đang ở dạng xem trước. Vì chúng tôi có thể giới thiệu các thay đổi phá vỡ cho các API beta của mình, chúng tôi khuyên bạn chỉ nên sử dụng phiên bản beta để kiểm tra các ứng dụng đang được phát triển; không sử dụng các API beta trong các ứng dụng sản xuất của bạn.

#### Tài nguyên

Một tài nguyên có thể là một thực thể hoặc kiểu phức tạp, thường được định nghĩa với các thuộc tính. Các thực thể khác với các kiểu phức tạp ở chỗ chúng luôn bao gồm một thuộc tính **id**.

URL của bạn bao gồm tài nguyên mà bạn đang tương tác trong yêu cầu, chẳng hạn như `me`, **user**, **group**, **drive** và **site**. Thông thường, các tài nguyên cấp cao nhất cũng bao gồm _mối quan hệ_, mà bạn có thể sử dụng để truy cập các tài nguyên khác, như `me/messages` hoặc `me/drive`. Bạn cũng có thể tương tác với các tài nguyên bằng cách sử dụng _phương thức_; ví dụ, để gửi email, hãy sử dụng `me/sendMail`.

Mỗi tài nguyên có thể yêu cầu các quyền khác nhau để truy cập nó. Bạn thường cần mức quyền cao hơn để tạo hoặc cập nhật một tài nguyên hơn là để đọc nó. Để biết chi tiết về các quyền bắt buộc, hãy xem chủ đề tham chiếu phương thức.

#### Tham số truy vấn

Các tham số truy vấn có thể là các tùy chọn truy vấn hệ thống OData, hoặc các chuỗi khác mà một phương thức chấp nhận để tùy chỉnh phản hồi của nó.

Bạn có thể sử dụng các tùy chọn truy vấn hệ thống OData tùy chọn để bao gồm nhiều hoặc ít thuộc tính hơn so với phản hồi mặc định. Bạn có thể lọc phản hồi cho các mục khớp với một truy vấn tùy chỉnh, hoặc cung cấp các tham số khác cho một phương thức.

Ví dụ, việc thêm tham số `filter` sau đây hạn chế các thông điệp được trả về với thuộc tính `emailAddress` của `jon@contoso.com`.

```http
GET https://graph.microsoft.com/v1.0/me/messages?filter=emailAddress eq 'jon@contoso.com'
```

#### Các tài nguyên khác

Sau đây là các liên kết đến một số công cụ bạn có thể sử dụng để xây dựng và kiểm tra các yêu cầu bằng cách sử dụng Microsoft Graph API.

- [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer)
- [Postman](https://www.getpostman.com/)

### Truy vấn Microsoft Graph bằng cách sử dụng SDK

Các SDK của Microsoft Graph được thiết kế để đơn giản hóa việc xây dựng các ứng dụng chất lượng cao, hiệu quả và linh hoạt truy cập Microsoft Graph. Các SDK bao gồm hai thành phần: một thư viện dịch vụ và một thư viện cốt lõi.

Thư viện dịch vụ chứa các mô hình và trình xây dựng yêu cầu được tạo từ siêu dữ liệu Microsoft Graph để cung cấp trải nghiệm phong phú và dễ khám phá.

Thư viện cốt lõi cung cấp một tập hợp các tính năng nâng cao việc làm việc với tất cả các dịch vụ Microsoft Graph. Hỗ trợ tích hợp cho việc xử lý thử lại, chuyển hướng an toàn, xác thực minh bạch và nén tải trọng, cải thiện chất lượng tương tác của ứng dụng với Microsoft Graph, mà không làm tăng độ phức tạp, đồng thời vẫn giữ bạn hoàn toàn kiểm soát. Thư viện cốt lõi cũng cung cấp hỗ trợ cho các tác vụ phổ biến như phân trang thông qua các bộ sưu tập và tạo các yêu cầu theo lô.

Trong đơn vị này, bạn sẽ tìm hiểu về các SDK có sẵn và xem một số ví dụ mã về các hoạt động phổ biến nhất.

:information_source: Các mẫu mã trong đơn vị này dựa trên phiên bản 5.65 của Microsoft Graph .NET SDK.

#### Cài đặt Microsoft Graph .NET SDK

Microsoft Graph .NET SDK được bao gồm trong các gói NuGet sau:

- [Microsoft.Graph](https://github.com/microsoftgraph/msgraph-sdk-dotnet) - Chứa các mô hình và trình xây dựng yêu cầu để truy cập điểm cuối `v1.0` bằng API fluent. Microsoft.Graph có phụ thuộc vào Microsoft.Graph.Core.
- [Microsoft.Graph.Beta](https://github.com/microsoftgraph/msgraph-beta-sdk-dotnet) - Chứa các mô hình và trình xây dựng yêu cầu để truy cập điểm cuối `beta` bằng API fluent. Microsoft.Graph.Beta có phụ thuộc vào Microsoft.Graph.Core.
- [Microsoft.Graph.Core](https://github.com/microsoftgraph/msgraph-sdk-dotnet) - Thư viện cốt lõi để thực hiện các cuộc gọi đến Microsoft Graph.

#### Tạo một máy khách Microsoft Graph

Máy khách Microsoft Graph được thiết kế để đơn giản hóa việc thực hiện các cuộc gọi đến Microsoft Graph. Bạn có thể sử dụng một phiên bản máy khách duy nhất trong suốt vòng đời của ứng dụng. Các ví dụ mã sau đây cho thấy cách tạo một phiên bản máy khách Microsoft Graph. Nhà cung cấp xác thực xử lý việc lấy mã thông báo truy cập cho ứng dụng. Các nhà cung cấp ứng dụng khác nhau hỗ trợ các kịch bản máy khách khác nhau. Để biết chi tiết về nhà cung cấp và các tùy chọn phù hợp với kịch bản của bạn, hãy xem [Chọn Nhà cung cấp xác thực](https://learn.microsoft.com/en-us/graph/sdks/choose-authentication-providers).

```csharp
var scopes = new[] { "User.Read" };

// Multi-tenant apps can use "common",
// single-tenant apps must use the tenant ID from the Azure portal
var tenantId = "common";

// Value from app registration
var clientId = "YOUR_CLIENT_ID";

// using Azure.Identity;
var options = new TokenCredentialOptions
{
    AuthorityHost = AzureAuthorityHosts.AzurePublicCloud
};

// Callback function that receives the user prompt
// Prompt contains the generated device code that you must
// enter during the auth process in the browser
Func<DeviceCodeInfo, CancellationToken, Task> callback = (code, cancellation) => {
    Console.WriteLine(code.Message);
    return Task.FromResult(0);
};

// https://learn.microsoft.com/dotnet/api/azure.identity.devicecodecredential
var deviceCodeCredential = new DeviceCodeCredential(
    callback, tenantId, clientId, options);

var graphClient = new GraphServiceClient(deviceCodeCredential, scopes);
```

#### Đọc thông tin từ Microsoft Graph

Để đọc thông tin từ Microsoft Graph, trước tiên bạn cần tạo một đối tượng yêu cầu, và sau đó chạy phương thức `GET` trên yêu cầu.

```csharp
// GET https://graph.microsoft.com/v1.0/me

var user = await graphClient.Me
    .Request()
    .GetAsync();
```

#### Truy xuất danh sách các thực thể

Truy xuất danh sách các thực thể tương tự như truy xuất một thực thể đơn lẻ ngoại trừ có các tùy chọn khác để cấu hình yêu cầu. Tham số truy vấn `$filter` có thể được sử dụng để giảm tập hợp kết quả xuống chỉ còn những hàng khớp với điều kiện được cung cấp. Tham số truy vấn `$orderBy` yêu cầu máy chủ cung cấp danh sách các thực thể được sắp xếp theo các thuộc tính đã chỉ định.

```csharp
// GET https://graph.microsoft.com/v1.0/me/messages?
// $select=subject,sender&$filter=subject eq 'Hello world'
var messages = await graphClient.Me.Messages
    .GetAsync(requestConfig =>
    {
        requestConfig.QueryParameters.Select =
            ["subject", "sender"];
        requestConfig.QueryParameters.Filter =
            "subject eq 'Hello world'";
    });
```

#### Xóa một thực thể

Các yêu cầu xóa được xây dựng tương tự như các yêu cầu truy xuất một thực thể, nhưng sử dụng yêu cầu `DELETE` thay vì `GET`.

```csharp
// DELETE https://graph.microsoft.com/v1.0/me/messages/{message-id}
// messageId is a string containing the id property of the message
await graphClient.Me.Messages[messageId]
    .DeleteAsync();
```

#### Tạo một thực thể mới

Đối với các SDK kiểu fluent và dựa trên mẫu, các mục mới có thể được thêm vào bộ sưu tập bằng phương thức `POST`.

```csharp
// POST https://graph.microsoft.com/v1.0/me/calendars
var calendar = new Calendar
{
    Name = "Volunteer",
};

var newCalendar = await graphClient.Me.Calendars
    .PostAsync(calendar);
```

#### Các tài nguyên khác

- [Tham chiếu Microsoft Graph REST API v1.0](https://learn.microsoft.com/en-us/graph/api/overview)

### Áp dụng các phương pháp hay nhất cho Microsoft Graph

Đơn vị này mô tả các phương pháp hay nhất mà bạn có thể áp dụng để giúp các ứng dụng của bạn khai thác tối đa Microsoft Graph và làm cho ứng dụng của bạn đáng tin cậy hơn cho người dùng cuối.

#### Xác thực

Để truy cập dữ liệu trong Microsoft Graph, ứng dụng của bạn cần lấy mã thông báo truy cập OAuth 2.0, và trình bày nó cho Microsoft Graph theo một trong các phương pháp sau:

- Tiêu đề yêu cầu HTTP _Authorization_, dưới dạng mã thông báo _Bearer_
- Hàm tạo máy khách đồ thị, khi sử dụng thư viện máy khách Microsoft Graph

Sử dụng API Thư viện xác thực của Microsoft, [MSAL](https://learn.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-libraries) để lấy mã thông báo truy cập vào Microsoft Graph.

#### Sự đồng ý và ủy quyền

Áp dụng các phương pháp hay nhất sau đây cho sự đồng ý và ủy quyền trong ứng dụng của bạn:

- **Sử dụng ít đặc quyền nhất**. Chỉ yêu cầu các quyền cần thiết, và chỉ khi bạn cần chúng. Đối với các API, ứng dụng của bạn gọi kiểm tra phần quyền trong các chủ đề phương thức. Ví dụ, xem [tạo người dùng](https://learn.microsoft.com/en-us/graph/api/user-post-users) và chọn các quyền ít đặc quyền nhất.
- **Sử dụng đúng loại quyền dựa trên các kịch bản**. Nếu bạn đang xây dựng một ứng dụng tương tác có người dùng đã đăng nhập, ứng dụng của bạn nên sử dụng các quyền được ủy quyền. Tuy nhiên, nếu ứng dụng của bạn chạy mà không có người dùng đã đăng nhập, chẳng hạn như dịch vụ nền hoặc daemon, ứng dụng của bạn nên sử dụng các quyền ứng dụng.

  :stop_sign: Việc sử dụng các quyền ứng dụng cho các kịch bản tương tác có thể khiến ứng dụng của bạn gặp rủi ro về tuân thủ và bảo mật. Hãy đảm bảo kiểm tra các đặc quyền của người dùng để đảm bảo họ không có quyền truy cập không mong muốn vào thông tin, hoặc đang đi vòng các chính sách được quản trị viên cấu hình.

- **Xem xét trải nghiệm người dùng cuối và quản trị viên**. Điều này sẽ ảnh hưởng trực tiếp đến trải nghiệm người dùng cuối và quản trị viên. Ví dụ:

  - Xem xét ai đang đồng ý với ứng dụng của bạn, người dùng cuối hay quản trị viên, và cấu hình ứng dụng của bạn để [yêu cầu quyền một cách thích hợp](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent).
  - Đảm bảo rằng bạn hiểu sự khác biệt giữa [sự đồng ý tĩnh, động và tăng dần](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent#consent-types).

- **Xem xét các ứng dụng đa đối tượng thuê**. Kỳ vọng khách hàng có nhiều ứng dụng và kiểm soát sự đồng ý ở các trạng thái khác nhau. Ví dụ:

  - Quản trị viên đối tượng thuê có thể tắt khả năng cho người dùng cuối đồng ý với các ứng dụng. Trong trường hợp này, quản trị viên sẽ cần đồng ý thay mặt cho người dùng của họ.
  - Quản trị viên đối tượng thuê có thể đặt các chính sách ủy quyền tùy chỉnh như chặn người dùng đọc hồ sơ của người dùng khác, hoặc giới hạn việc tạo nhóm tự phục vụ cho một tập hợp người dùng giới hạn. Trong trường hợp này, ứng dụng của bạn nên mong đợi xử lý phản hồi lỗi 403 khi hành động thay mặt cho người dùng.

#### Xử lý phản hồi hiệu quả

Tùy thuộc vào các yêu cầu bạn gửi đến Microsoft Graph, các ứng dụng của bạn nên được chuẩn bị để xử lý các loại phản hồi khác nhau. Sau đây là một số thực hành quan trọng nhất cần tuân theo để đảm bảo rằng ứng dụng của bạn hoạt động đáng tin cậy và có thể dự đoán được cho người dùng cuối của bạn. Ví dụ:

- **Phân trang**: Khi truy vấn các bộ sưu tập tài nguyên, bạn nên mong đợi rằng Microsoft Graph sẽ trả về tập hợp kết quả trong nhiều trang, do giới hạn kích thước trang phía máy chủ. Ứng dụng của bạn luôn nên xử lý khả năng rằng các phản hồi có tính chất phân trang, và sử dụng thuộc tính `@odata.nextLink` để lấy tập hợp kết quả được phân trang tiếp theo, cho đến khi tất cả các trang của tập hợp kết quả đã được đọc. Trang cuối cùng sẽ không chứa thuộc tính `@odata.nextLink`. Để biết thêm thông tin, hãy truy cập [phân trang](https://learn.microsoft.com/en-us/graph/paging).
- **Các liệt kê có thể phát triển**: Việc thêm các thành viên vào các liệt kê hiện có có thể làm hỏng các ứng dụng đã sử dụng các enum này. Các enum có thể phát triển là một cơ chế mà Microsoft Graph API sử dụng để thêm các thành viên mới vào các liệt kê hiện có mà không gây ra thay đổi phá vỡ cho các ứng dụng. Theo mặc định, một hoạt động GET chỉ trả về các thành viên đã biết cho các thuộc tính của các loại enum có thể phát triển và ứng dụng của bạn chỉ cần xử lý các thành viên đã biết. Nếu bạn thiết kế ứng dụng của mình để xử lý các thành viên không xác định, bạn có thể chọn nhận các thành viên đó bằng cách sử dụng tiêu đề yêu cầu HTTP `Prefer`.

#### Lưu trữ dữ liệu cục bộ

Ứng dụng của bạn lý tưởng nên thực hiện các cuộc gọi đến Microsoft Graph để truy xuất dữ liệu trong thời gian thực khi cần thiết. Bạn chỉ nên lưu vào bộ nhớ đệm hoặc lưu trữ dữ liệu cục bộ cần thiết cho một kịch bản cụ thể. Nếu trường hợp sử dụng đó được bao phủ bởi các điều khoản sử dụng và chính sách quyền riêng tư của bạn, và không vi phạm [Điều khoản sử dụng API của Microsoft](https://learn.microsoft.com/en-us/legal/microsoft-apis/terms-of-use?context=/graph/context), ứng dụng của bạn cũng nên triển khai các chính sách lưu giữ và xóa thích hợp.
