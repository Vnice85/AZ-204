# API Management

## Khám phá API Management

API Management giúp các tổ chức xuất bản API cho các nhà phát triển bên ngoài, đối tác và nội bộ để khai phá tiềm năng của dữ liệu và dịch vụ của họ.

### Khám phá dịch vụ API Management

API Management cung cấp các chức năng cốt lõi để đảm bảo một chương trình API thành công thông qua sự tham gia của nhà phát triển, thông tin chi tiết kinh doanh, phân tích, bảo mật và bảo vệ. Mỗi API bao gồm một hoặc nhiều hoạt động và mỗi API có thể được thêm vào một hoặc nhiều sản phẩm. Để sử dụng một API, các nhà phát triển đăng ký một sản phẩm có chứa API đó, và sau đó họ có thể gọi hoạt động của API, tuân theo bất kỳ chính sách sử dụng nào có thể có hiệu lực.

#### Các thành phần của API Management

Azure API Management được tạo thành từ một _API gateway_, một _management plane_, và một _developer portal_. Các thành phần này được lưu trữ trên Azure và được quản lý hoàn toàn theo mặc định. API Management có sẵn ở nhiều [bậc](https://learn.microsoft.com/en-us/azure/api-management/api-management-features) khác nhau về dung lượng và tính năng.

- **API gateway** là điểm cuối có chức năng:
  - Chấp nhận các cuộc gọi API và định tuyến chúng đến các backend thích hợp
  - Xác minh các khóa API và các thông tin xác thực khác được trình bày cùng với các yêu cầu
  - Thực thi hạn ngạch sử dụng và giới hạn tốc độ
  - Chuyển đổi các yêu cầu và phản hồi được chỉ định trong các câu lệnh chính sách
  - Lưu vào bộ nhớ đệm các phản hồi để cải thiện độ trễ phản hồi và giảm thiểu tải cho các dịch vụ backend
  - Phát ra nhật ký, số liệu và dấu vết để giám sát, báo cáo và khắc phục sự cố
- **Management plane** là giao diện quản trị nơi bạn thiết lập chương trình API của mình. Sử dụng nó để:
  - Cung cấp và định cấu hình các cài đặt dịch vụ API Management
  - Định nghĩa hoặc nhập lược đồ API
  - Đóng gói các API thành các sản phẩm
  - Thiết lập các chính sách như hạn ngạch hoặc chuyển đổi trên các API
  - Nhận thông tin chi tiết từ phân tích
  - Quản lý người dùng
- **Developer portal** là một trang web được tạo tự động, hoàn toàn có thể tùy chỉnh với tài liệu về các API của bạn. Sử dụng developer portal, các nhà phát triển có thể:
  - Đọc tài liệu API
  - Gọi một API thông qua giao diện điều khiển tương tác
  - Tạo một tài khoản và đăng ký để nhận các khóa API
  - Truy cập phân tích về việc sử dụng của chính họ
  - Tải xuống các định nghĩa API
  - Quản lý các khóa API

#### Products

Products là cách các API được hiển thị cho các nhà phát triển. Products trong API Management có một hoặc nhiều API, và được định cấu hình với một tiêu đề, mô tả và các điều khoản sử dụng. Products có thể là **Open** hoặc **Protected**. Các sản phẩm được bảo vệ phải được đăng ký trước khi có thể sử dụng, trong khi các sản phẩm mở có thể được sử dụng mà không cần đăng ký. Việc phê duyệt đăng ký được định cấu hình ở cấp độ sản phẩm và có thể yêu cầu sự chấp thuận của quản trị viên hoặc được tự động phê duyệt.

#### Groups

Groups được sử dụng để quản lý khả năng hiển thị của các sản phẩm đối với các nhà phát triển. API Management có các nhóm hệ thống bất biến sau:

- **Administrators** - Quản lý các phiên bản dịch vụ API Management và tạo ra các API, hoạt động và sản phẩm được các nhà phát triển sử dụng. Các quản trị viên đăng ký Azure là thành viên của nhóm này.
- **Developers** - Những người dùng developer portal đã được xác thực xây dựng các ứng dụng bằng API của bạn. Các nhà phát triển được cấp quyền truy cập vào developer portal và xây dựng các ứng dụng gọi các hoạt động của một API.
- **Guests** - Những người dùng developer portal chưa được xác thực. Họ có thể được cấp một số quyền truy cập chỉ đọc nhất định, chẳng hạn như khả năng xem các API nhưng không thể gọi chúng.

Ngoài các nhóm hệ thống này, quản trị viên có thể tạo các nhóm tùy chỉnh hoặc sử dụng các nhóm bên ngoài trong các đối tượng thuê Microsoft Entra được liên kết.

#### Developers

Developers đại diện cho các tài khoản người dùng trong một phiên bản dịch vụ API Management. Các nhà phát triển có thể được tạo hoặc mời tham gia bởi quản trị viên, hoặc họ có thể đăng ký từ Developer portal. Mỗi nhà phát triển là thành viên của một hoặc nhiều nhóm, và có thể đăng ký các sản phẩm cấp quyền hiển thị cho các nhóm đó.

#### Policies

Policies là một tập hợp các câu lệnh được thực thi tuần tự theo yêu cầu hoặc phản hồi của một API. Các câu lệnh phổ biến bao gồm chuyển đổi định dạng từ XML sang JSON và giới hạn tốc độ cuộc gọi để hạn chế số lượng cuộc gọi đến từ một nhà phát triển, và nhiều chính sách khác có sẵn.

Các biểu thức chính sách có thể được sử dụng làm giá trị thuộc tính hoặc giá trị văn bản trong bất kỳ chính sách API Management nào, trừ khi chính sách đó quy định khác. Một số chính sách như các chính sách Control flow và Set variable được dựa trên các biểu thức chính sách.

Các chính sách có thể được áp dụng ở các phạm vi khác nhau, tùy thuộc vào nhu cầu của bạn: toàn cục (tất cả các API), một sản phẩm, một API cụ thể, hoặc một hoạt động API.

### Khám phá các API gateways

Giải pháp của bạn có thể chứa một số dịch vụ front-end và back-end. Trong trường hợp này, làm thế nào để một máy khách biết điểm cuối nào để gọi? Điều gì xảy ra khi các dịch vụ mới được giới thiệu, hoặc các dịch vụ hiện có được tái cấu trúc? Làm thế nào để các dịch vụ xử lý việc chấm dứt SSL, xác thực và các mối quan tâm khác?

API Management gateway (còn gọi là data plane hoặc runtime) là thành phần dịch vụ chịu trách nhiệm ủy quyền các yêu cầu API, áp dụng các chính sách và thu thập đo lường từ xa.

Một API gateway nằm giữa các máy khách và dịch vụ. Nó hoạt động như một proxy ngược, định tuyến các yêu cầu từ máy khách đến dịch vụ. Nó cũng có thể thực hiện các tác vụ chéo khác nhau như xác thực, chấm dứt SSL và giới hạn tốc độ. Nếu bạn không triển khai một gateway, các máy khách phải gửi yêu cầu trực tiếp đến các dịch vụ back-end. Tuy nhiên, có một số vấn đề tiềm ẩn với việc phơi bày các dịch vụ trực tiếp cho các máy khách:

- Nó có thể dẫn đến mã máy khách phức tạp. Máy khách phải theo dõi nhiều điểm cuối, và xử lý các lỗi một cách linh hoạt.
- Nó tạo ra sự kết nối chặt chẽ giữa máy khách và backend. Máy khách cần biết các dịch vụ riêng lẻ được phân tách như thế nào. Điều đó làm cho việc duy trì máy khách và cũng khó khăn hơn trong việc tái cấu trúc các dịch vụ.
- Một hoạt động duy nhất có thể yêu cầu các cuộc gọi đến nhiều dịch vụ.
- Mỗi dịch vụ hướng ra công chúng phải xử lý các mối quan tâm như xác thực, SSL và giới hạn tốc độ của máy khách.
- Các dịch vụ phải phơi bày một giao thức thân thiện với máy khách như HTTP hoặc WebSocket. Điều này giới hạn sự lựa chọn các giao thức truyền thông.
- Các dịch vụ có điểm cuối công cộng là một bề mặt tấn công tiềm ẩn và phải được củng cố.

Một gateway giúp giải quyết những vấn đề này bằng cách tách rời các máy khách khỏi các dịch vụ.

#### Managed and self-hosted

API Management cung cấp cả các gateway được quản lý và tự lưu trữ:

- **Managed** - Gateway được quản lý là thành phần gateway mặc định được triển khai trong Azure cho mỗi phiên bản API Management ở mọi bậc dịch vụ. Với gateway được quản lý, tất cả lưu lượng API đều đi qua Azure bất kể các backend thực hiện các API được lưu trữ ở đâu.
- **Self-hosted** - Gateway tự lưu trữ là một phiên bản được đóng gói tùy chọn của gateway được quản lý mặc định. Nó hữu ích cho các kịch bản hybrid và multicloud nơi có yêu cầu chạy các gateway ngoài Azure trong cùng một môi trường nơi các API backend được lưu trữ. Gateway tự lưu trữ cho phép khách hàng có cơ sở hạ tầng CNTT hybrid quản lý các API được lưu trữ tại chỗ và trên các đám mây từ một dịch vụ API Management duy nhất trong Azure.

### Khám phá các chính sách của API Management

Trong Azure API Management, các chính sách cho phép nhà xuất bản thay đổi hành vi của API thông qua cấu hình. Các chính sách là một tập hợp các Câu lệnh được thực thi tuần tự theo yêu cầu hoặc phản hồi của một API.

Các chính sách được áp dụng bên trong gateway nằm giữa người tiêu dùng API và API được quản lý. Gateway nhận tất cả các yêu cầu và thường chuyển tiếp chúng không thay đổi đến API cơ bản. Tuy nhiên, một chính sách có thể áp dụng các thay đổi cho cả yêu cầu đến và phản hồi đi. Các biểu thức chính sách có thể được sử dụng làm giá trị thuộc tính hoặc giá trị văn bản trong bất kỳ chính sách nào của API Management, trừ khi chính sách đó quy định khác.

#### Hiểu cấu hình chính sách

Định nghĩa chính sách là một tài liệu XML đơn giản mô tả một chuỗi các câu lệnh đến và đi. XML có thể được chỉnh sửa trực tiếp trong cửa sổ định nghĩa.

Cấu hình được chia thành `inbound`, `backend`, `outbound`, và `on-error`. Chuỗi các câu lệnh chính sách được chỉ định được thực thi theo thứ tự cho một yêu cầu và một phản hồi.

```xml
<policies>
  <inbound>
    <!-- statements to be applied to the request go here -->
  </inbound>
  <backend>
    <!-- statements to be applied before the request is forwarded to
         the backend service go here -->
  </backend>
  <outbound>
    <!-- statements to be applied to the response go here -->
  </outbound>
  <on-error>
    <!-- statements to be applied if there is an error condition go here -->
  </on-error>
</policies>
```

Nếu có lỗi trong quá trình xử lý yêu cầu, mọi bước còn lại trong các phần `inbound`, `backend`, hoặc `outbound` sẽ bị bỏ qua và việc thực thi sẽ chuyển đến các câu lệnh trong phần `on-error`. Bằng cách đặt các câu lệnh chính sách trong phần `on-error`, bạn có thể xem xét lỗi bằng cách sử dụng thuộc tính `context.LastError`, kiểm tra và tùy chỉnh phản hồi lỗi bằng cách sử dụng chính sách `set-body`, và định cấu hình những gì sẽ xảy ra nếu có lỗi.

#### Biểu thức chính sách

Trừ khi chính sách chỉ định khác, các biểu thức chính sách có thể được sử dụng làm giá trị thuộc tính hoặc giá trị văn bản trong bất kỳ chính sách API Management nào. Một biểu thức chính sách là:

- một câu lệnh C# duy nhất được đặt trong `@(expression)`, hoặc
- một khối mã C# nhiều câu lệnh, được đặt trong `@{expression}`, trả về một giá trị

Mỗi biểu thức có quyền truy cập vào biến `context` được cung cấp ngầm và một tập hợp con được phép của các loại .NET Framework.

[Biểu thức chính sách](https://learn.microsoft.com/en-us/azure/api-management/api-management-policy-expressions) cung cấp một phương tiện tinh vi để kiểm soát lưu lượng và sửa đổi hành vi của API mà không yêu cầu bạn viết mã chuyên biệt hoặc sửa đổi các dịch vụ backend.

Ví dụ sau đây sử dụng các biểu thức chính sách và chính sách set-header để thêm dữ liệu người dùng vào yêu cầu đến. Tiêu đề được thêm vào bao gồm ID người dùng được liên kết với khóa đăng ký trong yêu cầu và khu vực nơi gateway xử lý yêu cầu được lưu trữ.

```xml
<policies>
    <inbound>
        <base />
        <set-header name="x-request-context-data" exists-action="override">
            <value>@(context.User.Id)</value>
            <value>@(context.Deployment.Region)</value>
      </set-header>
    </inbound>
</policies>
```

#### Áp dụng các chính sách được chỉ định ở các phạm vi khác nhau

Nếu bạn có một chính sách ở cấp độ toàn cục và một chính sách được định cấu hình cho một API, thì bất cứ khi nào API cụ thể đó được sử dụng, cả hai chính sách đều được áp dụng. API Management cho phép sắp xếp thứ tự xác định của các câu lệnh chính sách kết hợp thông qua phần tử base.

```xml
<policies>
    <inbound>
        <cross-domain />
        <base />
        <find-and-replace from="xyz" to="abc" />
    </inbound>
</policies>
```

Trong định nghĩa chính sách ví dụ trước, câu lệnh `cross-domain` sẽ thực thi trước. Chính sách `find-and-replace` sẽ thực thi sau bất kỳ chính sách nào ở phạm vi rộng hơn.

### Lọc nội dung phản hồi

Chính sách được định nghĩa trong ví dụ sau đây minh họa cách lọc các phần tử dữ liệu khỏi tải trọng phản hồi dựa trên sản phẩm được liên kết với yêu cầu.

Đoạn mã giả định rằng nội dung phản hồi được định dạng dưới dạng JSON và chứa các thuộc tính cấp gốc có tên là _minutely_, _hourly_, _daily_ và _flags_.

```xml
<policies>
  <inbound>
    <base />
  </inbound>
  <backend>
    <base />
  </backend>
  <outbound>
    <base />
    <choose>
      <when condition="@(context.Response.StatusCode == 200 && context.Product.Name.Equals("Starter"))">
        <!-- NOTE that we are not using preserveContent=true when deserializing response body stream into a JSON object since we don't intend to access it again. See details on https://learn.microsoft.com/azure/api-management/api-management-transformation-policies#SetBody -->
        <set-body>
          @{
            var response = context.Response.Body.As<JObject>();
            foreach (var key in new [] {"minutely", "hourly", "daily", "flags"}) {
            response.Property (key).Remove ();
           }
          return response.ToString();
          }
        </set-body>
      </when>
    </choose>
  </outbound>
  <on-error>
    <base />
  </on-error>
</policies>
```

### Tạo các chính sách nâng cao

Đơn vị này cung cấp một tài liệu tham khảo cho các chính sách API Management sau đây:

- Control flow - Áp dụng có điều kiện các câu lệnh chính sách dựa trên kết quả đánh giá các biểu thức Boolean.
- Forward request - Chuyển tiếp yêu cầu đến dịch vụ backend.
- Limit concurrency - Ngăn chặn các chính sách được đính kèm thực thi bởi nhiều hơn số lượng yêu cầu được chỉ định tại một thời điểm.
- Log to Event Hub - Gửi tin nhắn ở định dạng được chỉ định đến một Event Hub được định nghĩa bởi một thực thể Logger.
- Mock response - Hủy bỏ thực thi đường ống và trả về một phản hồi giả trực tiếp cho người gọi.
- Retry - Thử lại thực thi các câu lệnh chính sách được đính kèm, nếu và cho đến khi điều kiện được đáp ứng. Việc thực thi lặp lại ở các khoảng thời gian được chỉ định và cho đến số lần thử lại được chỉ định.

#### Control flow

Chính sách `choose` áp dụng các câu lệnh chính sách được đính kèm dựa trên kết quả đánh giá các biểu thức boolean, tương tự như một cấu trúc if-then-else hoặc switch trong một ngôn ngữ lập trình.

```xml
<choose>
    <when condition="Boolean expression | Boolean constant">
        <!— one or more policy statements to be applied if the above condition is true  -->
    </when>
    <when condition="Boolean expression | Boolean constant">
        <!— one or more policy statements to be applied if the above condition is true  -->
    </when>
    <otherwise>
        <!— one or more policy statements to be applied if none of the above conditions are true  -->
</otherwise>
</choose>
```

Chính sách luồng điều khiển phải chứa ít nhất một phần tử `<when/>`. Phần tử `<otherwise/>` là tùy chọn. Các điều kiện trong các phần tử `<when/>` được đánh giá theo thứ tự xuất hiện của chúng trong chính sách. Các câu lệnh chính sách được đính kèm trong phần tử `<when/>` đầu tiên được áp dụng khi thuộc tính điều kiện là true. Các chính sách được đính kèm trong phần tử `<otherwise/>`, nếu có, được áp dụng nếu tất cả các thuộc tính điều kiện của phần tử `<when/>` đều là false.

#### Forward request

Chính sách `forward-request` chuyển tiếp yêu cầu đến dịch vụ backend được chỉ định trong ngữ cảnh yêu cầu. URL dịch vụ backend được chỉ định trong cài đặt API và có thể được thay đổi bằng cách sử dụng chính sách set backend service.

Việc xóa chính sách này dẫn đến yêu cầu không được chuyển tiếp đến dịch vụ backend. Các chính sách trong phần outbound được đánh giá ngay lập tức sau khi hoàn thành thành công các chính sách trong phần inbound.

```xml
<forward-request timeout="time in seconds" follow-redirects="true | false"/>
```

#### Limit concurrency

Chính sách `limit-concurrency` ngăn chặn các chính sách được đính kèm thực thi bởi nhiều hơn số lượng yêu cầu được chỉ định tại bất kỳ thời điểm nào. Khi các yêu cầu vượt quá số lượng đó, các yêu cầu mới sẽ thất bại ngay lập tức với mã trạng thái _429 Too Many Requests_.

```xml
<limit-concurrency key="expression" max-count="number">
        <!— nested policy statements -->
</limit-concurrency>
```

#### Log to Event Hub

Chính sách `log-to-eventhub` gửi tin nhắn ở định dạng được chỉ định đến một Event Hub được định nghĩa bởi một thực thể Logger. Như tên của nó cho thấy, chính sách này được sử dụng để lưu thông tin ngữ cảnh yêu cầu hoặc phản hồi đã chọn để phân tích trực tuyến hoặc ngoại tuyến.

```xml
<log-to-eventhub logger-id="id of the logger entity" partition-id="index of the partition where messages are sent" partition-key="value used for partition assignment">
  Expression returning a string to be logged
</log-to-eventhub>
```

#### Mock response

Chính sách `mock-response`, như tên của nó cho thấy, được sử dụng để giả lập các API và hoạt động. Nó hủy bỏ thực thi đường ống bình thường và trả về một phản hồi giả cho người gọi. Chính sách này luôn cố gắng trả về các phản hồi có độ trung thực cao nhất. Nó ưu tiên các ví dụ nội dung phản hồi, bất cứ khi nào có sẵn. Nó tạo ra các phản hồi mẫu từ các lược đồ, khi các lược đồ được cung cấp và không có ví dụ. Nếu không tìm thấy ví dụ hoặc lược đồ, các phản hồi không có nội dung sẽ được trả về.

```xml
<mock-response status-code="code" content-type="media type"/>
```

#### Retry

Chính sách `retry` thực thi các chính sách con của nó một lần và sau đó thử lại thực thi của chúng cho đến khi `condition` thử lại trở thành `false` hoặc `count` thử lại đã hết.

```xml
<retry
    condition="boolean expression or literal"
    count="number of retry attempts"
    interval="retry interval in seconds"
    max-interval="maximum retry interval in seconds"
    delta="retry interval delta in seconds"
    first-fast-retry="boolean expression or literal">
        <!-- One or more child policies. No restrictions -->
</retry>
```

#### Return response

Chính sách `return-response` hủy bỏ thực thi đường ống và trả về một phản hồi mặc định hoặc tùy chỉnh cho người gọi. Phản hồi mặc định là `200 OK` không có nội dung. Phản hồi tùy chỉnh có thể được chỉ định thông qua một biến ngữ cảnh hoặc các câu lệnh chính sách. Khi cả hai được cung cấp, câu lệnh chính sách sẽ sửa đổi biến ngữ cảnh trước khi được trả về cho người gọi.

```xml
<return-response response-variable-name="existing context variable">
  <set-header/>
  <set-body/>
  <set-status/>
</return-response>
```

#### Other resources

- Truy cập [chính sách API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies) để biết thêm ví dụ về chính sách.
- [Xử lý lỗi trong các chính sách API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-error-handling-policies)

### Bảo mật API bằng cách sử dụng các subscription

Khi bạn xuất bản các API thông qua API Management, việc bảo mật quyền truy cập vào các API đó bằng cách sử dụng các khóa subscription là dễ dàng và phổ biến. Các nhà phát triển cần sử dụng các API đã xuất bản phải bao gồm một khóa subscription hợp lệ trong các yêu cầu HTTP khi họ thực hiện các cuộc gọi đến các API đó. Cổng API Management từ chối các cuộc gọi không có khóa subscription và các cuộc gọi không được chuyển tiếp đến các dịch vụ back-end.

Để có được một khóa subscription để truy cập các API, cần phải có một subscription. Một subscription về cơ bản là một bộ chứa có tên cho một cặp khóa subscription. Các nhà phát triển cần sử dụng các API đã xuất bản có thể nhận được các subscription. Và họ không cần sự chấp thuận từ các nhà xuất bản API. Các nhà xuất bản API cũng có thể tạo các subscription trực tiếp cho người tiêu dùng API.

:information_source: API Management cũng hỗ trợ các cơ chế khác để bảo mật quyền truy cập vào các API, bao gồm: OAuth2.0, chứng chỉ khách hàng và danh sách cho phép IP.

#### Subscriptions and Keys

Một khóa subscription là một khóa được tạo tự động duy nhất có thể được chuyển qua trong các tiêu đề của yêu cầu của khách hàng hoặc dưới dạng một tham số chuỗi truy vấn. Khóa này liên quan trực tiếp đến một subscription, có thể được giới hạn ở các khu vực khác nhau. Các subscription cung cấp cho bạn quyền kiểm soát chi tiết đối với các quyền và chính sách.

Ba phạm vi subscription chính là:

| Phạm vi      | Chi tiết                                                                                                                                                                                                                                                                     |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tất cả các API   | Áp dụng cho mọi API có thể truy cập từ cổng. Phạm vi này cung cấp quyền truy cập vào tất cả các API được định cấu hình trong dịch vụ API Management.                                                                                                                                          |
| Một API duy nhất | Phạm vi này áp dụng cho một API được nhập duy nhất và tất cả các điểm cuối của nó. Nó cho phép kiểm soát truy cập chi tiết và có thể được sử dụng để giới hạn quyền truy cập vào các API cụ thể trong dịch vụ API Management.                                                                             |
| Sản phẩm    | Một sản phẩm là một tập hợp của một hoặc nhiều API mà bạn định cấu hình trong API Management. Bạn có thể gán các API cho nhiều hơn một sản phẩm. Các sản phẩm có thể có các quy tắc truy cập, hạn ngạch sử dụng và điều khoản sử dụng khác nhau. Phạm vi này áp dụng cho một sản phẩm cụ thể trong API Management. |

Các ứng dụng gọi một API được bảo vệ phải bao gồm khóa trong mọi yêu cầu.

Bạn có thể tạo lại các khóa subscription này bất cứ lúc nào, ví dụ, nếu bạn nghi ngờ rằng một khóa đã được chia sẻ với những người dùng không được ủy quyền.

![Image showing the Subscriptions screen.](https://learn.microsoft.com/en-us/training/wwl-azure/explore-api-management/media/subscription-keys.png)

Mỗi subscription có hai khóa, một khóa chính và một khóa phụ. Có hai khóa giúp dễ dàng hơn khi bạn cần tạo lại một khóa. Ví dụ, nếu bạn muốn thay đổi khóa chính và tránh thời gian chết, hãy sử dụng khóa phụ trong các ứng dụng của bạn.

Đối với các sản phẩm có bật subscription, khách hàng phải cung cấp một khóa khi thực hiện các cuộc gọi đến các API trong sản phẩm đó. Các nhà phát triển có thể có được một khóa bằng cách gửi một yêu cầu subscription. Nếu bạn chấp thuận yêu cầu, bạn phải gửi cho họ khóa subscription một cách an toàn, ví dụ, trong một tin nhắn được mã hóa. Bước này là một phần cốt lõi của quy trình làm việc của API Management.

#### Gọi một API với khóa subscription

Các ứng dụng phải bao gồm một khóa hợp lệ trong tất cả các yêu cầu HTTP khi chúng thực hiện các cuộc gọi đến các điểm cuối API được bảo vệ bởi một subscription. Các khóa có thể được chuyển trong tiêu đề yêu cầu, hoặc dưới dạng một chuỗi truy vấn trong URL.

Tên tiêu đề mặc định là **Ocp-Apim-Subscription-Key**, và chuỗi truy vấn mặc định là **subscription-key**.

Để kiểm tra các cuộc gọi API của bạn, bạn có thể sử dụng cổng thông tin dành cho nhà phát triển, hoặc các công cụ dòng lệnh, chẳng hạn như curl. Dưới đây là một ví dụ về một yêu cầu `GET` sử dụng cổng thông tin dành cho nhà phát triển, cho thấy tiêu đề khóa subscription:

![Call API from developer portal](https://learn.microsoft.com/en-us/training/wwl-azure/explore-api-management/media/key-header-portal.png)

Đây là cách bạn có thể chuyển một khóa trong tiêu đề yêu cầu bằng **curl**:

```sh
curl --header "Ocp-Apim-Subscription-Key: <key string>" https://<apim gateway>.azure-api.net/api/path
```

Đây là một ví dụ lệnh curl chuyển một khóa trong URL dưới dạng một chuỗi truy vấn:

```sh
curl https://<apim gateway>.azure-api.net/api/path?subscription-key=<key string>
```

Nếu khóa không được chuyển trong tiêu đề, hoặc dưới dạng một chuỗi truy vấn trong URL, bạn sẽ nhận được một phản hồi **401 Access Denied** từ cổng API.

### Bảo mật API bằng cách sử dụng chứng chỉ

Chứng chỉ có thể được sử dụng để cung cấp xác thực lẫn nhau Transport Layer Security (TLS) giữa máy khách và cổng API. Bạn có thể định cấu hình cổng API Management để chỉ cho phép các yêu cầu có chứng chỉ chứa một dấu vân tay cụ thể. Việc ủy quyền ở cấp cổng được xử lý thông qua các chính sách đến.

#### Xác thực máy khách Transport Layer Security

Với xác thực máy khách TLS, cổng API Management có thể kiểm tra chứng chỉ có trong yêu cầu của máy khách và kiểm tra các thuộc tính như:

| Thuộc tính                   | Mô tả                                          |
| -------------------------- | ---------------------------------------------------- |
| Certificate Authority (CA) | Chỉ cho phép các chứng chỉ được ký bởi một CA cụ thể    |
| Thumbprint                 | Cho phép các chứng chỉ chứa một dấu vân tay được chỉ định |
| Subject                    | Chỉ cho phép các chứng chỉ có một chủ đề được chỉ định     |
| Expiration Date            | Không cho phép các chứng chỉ đã hết hạn                     |

Các thuộc tính này không loại trừ lẫn nhau và chúng có thể được kết hợp với nhau để tạo thành các yêu cầu chính sách của riêng bạn. Ví dụ, bạn có thể chỉ định rằng chứng chỉ được chuyển trong yêu cầu được ký và không hết hạn.

Chứng chỉ máy khách được ký để đảm bảo rằng chúng không bị giả mạo. Khi một đối tác gửi cho bạn một chứng chỉ, hãy xác minh rằng nó đến từ họ chứ không phải là một kẻ mạo danh. Có hai cách phổ biến để xác minh một chứng chỉ:

- Kiểm tra ai đã cấp chứng chỉ. Nếu nhà phát hành là một cơ quan cấp chứng chỉ mà bạn tin tưởng, bạn có thể sử dụng chứng chỉ đó. Bạn có thể định cấu hình các cơ quan cấp chứng chỉ đáng tin cậy trong cổng thông tin Azure để tự động hóa quy trình này.
- Nếu chứng chỉ được cấp bởi đối tác, hãy xác minh rằng nó đến từ họ. Ví dụ, nếu họ giao chứng chỉ trực tiếp, bạn có thể chắc chắn về tính xác thực của nó. Đây được gọi là các chứng chỉ tự ký.

#### Chấp nhận chứng chỉ máy khách trong bậc Consumption

Bậc Consumption trong API Management được thiết kế để tuân thủ các nguyên tắc thiết kế không có máy chủ. Nếu bạn xây dựng các API của mình từ các công nghệ không có máy chủ, chẳng-hạn-như-Azure-Functions, bậc này là một lựa chọn tốt. Trong bậc Consumption, bạn phải bật rõ ràng việc sử dụng chứng chỉ máy khách, điều này bạn có thể thực hiện trên trang **Custom domains**. Bước này không cần thiết ở các bậc khác.

![Configure the gateway to request certificates](https://learn.microsoft.com/en-us/training/wwl-azure/explore-api-management/media/configure-request-certificates.png)

#### Chính sách ủy quyền chứng chỉ

Tạo các chính sách này trong tệp chính sách xử lý đến trong cổng API Management:

![Inbound processing policy button](https://learn.microsoft.com/en-us/training/wwl-azure/explore-api-management/media/inbound-policy.png)

##### Kiểm tra dấu vân tay của chứng chỉ máy khách

Mỗi chứng chỉ máy khách bao gồm một dấu vân tay, là một hàm băm, được tính toán từ các thuộc tính chứng chỉ khác. Dấu vân tay đảm bảo rằng các giá trị trong chứng chỉ không bị thay đổi kể từ khi chứng chỉ được cấp bởi cơ quan cấp chứng chỉ. Bạn có thể kiểm tra dấu vân tay trong chính sách của mình. Ví dụ sau đây kiểm tra dấu vân tay của chứng chỉ được chuyển trong yêu cầu:

```xml
<choose>
    <when condition="@(context.Request.Certificate == null || context.Request.Certificate.Thumbprint != "desired-thumbprint")" >
        <return-response>
            <set-status code="403" reason="Invalid client certificate" />
        </return-response>
    </when>
</choose>
```

##### Kiểm tra dấu vân tay so với các chứng chỉ được tải lên API Management

Trong ví dụ trước, chỉ một dấu vân tay sẽ hoạt động, vì vậy chỉ một chứng chỉ sẽ được xác thực. Thông thường, mỗi khách hàng hoặc công ty đối tác sẽ chuyển một chứng chỉ khác nhau với một dấu vân tay khác nhau. Để hỗ trợ kịch bản này, hãy lấy chứng chỉ từ các đối tác của bạn và sử dụng trang **Client certificates** trong cổng thông tin Azure để tải chúng lên tài nguyên API Management. Sau đó, thêm mã này vào chính sách của bạn:

```xml
<choose>
    <when condition="@(context.Request.Certificate == null || !context.Request.Certificate.Verify()  || !context.Deployment.Certificates.Any(c => c.Value.Thumbprint == context.Request.Certificate.Thumbprint))" >
        <return-response>
            <set-status code="403" reason="Invalid client certificate" />
        </return-response>
    </when>
</choose>
```

##### Kiểm tra nhà phát hành và chủ đề của chứng chỉ máy khách

Ví dụ này kiểm tra nhà phát hành và chủ đề của chứng chỉ được chuyển trong yêu cầu:

```xml
<choose>
    <when condition="@(context.Request.Certificate == null || context.Request.Certificate.Issuer != "trusted-issuer" || context.Request.Certificate.SubjectName.Name != "expected-subject-name")" >
        <return-response>
            <set-status code="403" reason="Invalid client certificate" />
        </return-response>
    </when>
</choose>
```