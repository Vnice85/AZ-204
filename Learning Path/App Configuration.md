# Azure App Configuration

## Triển khai Azure App Configuration

Azure App Configuration cung cấp một dịch vụ để quản lý tập trung các cài đặt ứng dụng và cờ tính năng.

### Khám phá dịch vụ Azure App Configuration

Azure App Configuration cung cấp một dịch vụ để quản lý tập trung các cài đặt ứng dụng và cờ tính năng. Các chương trình hiện đại, đặc biệt là các chương trình chạy trên đám mây, thường có nhiều thành phần được phân phối tự nhiên. Việc phân tán các cài đặt cấu hình trên các thành phần này có thể dẫn đến các lỗi khó khắc phục trong quá trình triển khai ứng dụng. Sử dụng App Configuration để lưu trữ tất cả các cài đặt cho ứng dụng của bạn và bảo mật quyền truy cập của chúng ở một nơi.

App Configuration cung cấp các lợi ích sau:

- Một dịch vụ được quản lý hoàn toàn có thể được thiết lập trong vài phút
- Biểu diễn và ánh xạ khóa linh hoạt
- Gắn thẻ với các nhãn
- Phát lại cài đặt tại một thời điểm nhất định
- Giao diện người dùng chuyên dụng để quản lý cờ tính năng
- So sánh hai bộ cấu hình trên các thứ nguyên do người dùng định nghĩa
- Tăng cường bảo mật thông qua các danh tính do Azure quản lý
- Mã hóa thông tin nhạy cảm ở trạng thái nghỉ và đang truyền
- Tích hợp gốc với các framework phổ biến

App Configuration bổ sung cho Azure Key Vault, được sử dụng để lưu trữ các bí mật ứng dụng. App Configuration giúp triển khai các kịch bản sau dễ dàng hơn:

- Tập trung quản lý và phân phối dữ liệu cấu hình phân cấp cho các môi trường và khu vực địa lý khác nhau
- Thay đổi động các cài đặt ứng dụng mà không cần triển khai lại hoặc khởi động lại ứng dụng
- Kiểm soát tính khả dụng của tính năng trong thời gian thực

#### Sử dụng App Configuration

Cách dễ nhất để thêm một kho App Configuration vào ứng dụng của bạn là thông qua một thư viện máy khách do Microsoft cung cấp. Dựa trên ngôn ngữ lập trình và framework, các phương pháp tốt nhất sau đây có sẵn cho bạn.

| Ngôn ngữ lập trình và Framework | Cách kết nối                                                                                                                                             |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| .NET                               | App Configuration [provider](https://learn.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Configuration.AzureAppConfiguration) for .NET               |
| ASP.NET Core                       | App Configuration [provider](https://learn.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Configuration.AzureAppConfiguration) for .NET               |
| .NET Framework và ASP.NET         | App Configuration [builder](https://github.com/aspnet/MicrosoftConfigurationBuilders/blob/main/README.md#azureappconfigurationbuilder) for .NET            |
| Java Spring                        | App Configuration [provider](https://microsoft.github.io/spring-cloud-azure/docs/azure-app-configuration/2.9.0/reference/html/index.html) for Spring Cloud |
| JavaScript/Node.js                 | App Configuration [provider](https://github.com/Azure/azure-sdk-for-js/tree/main/sdk/appconfiguration/app-configuration) for JavaScript                    |
| Python                             | App Configuration [provider](https://github.com/Azure/azure-sdk-for-python/tree/main/sdk/appconfiguration/azure-appconfiguration) for Python               |
| Khác                             | App Configuration [REST API](https://learn.microsoft.com/en-us/rest/api/appconfiguration/)                                                                 |

### Tạo các cặp khóa và giá trị

Azure App Configuration lưu trữ dữ liệu cấu hình dưới dạng các cặp khóa-giá trị.

#### Khóa

Khóa đóng vai trò là tên cho các cặp khóa-giá trị và được sử dụng để lưu trữ và truy xuất các giá trị tương ứng. Một thực hành phổ biến là tổ chức các khóa thành một không gian tên phân cấp bằng cách sử dụng một dấu phân cách ký tự, chẳng hạn như `/` hoặc `:`. Sử dụng một quy ước phù hợp nhất với ứng dụng của bạn. App Configuration coi các khóa là một tổng thể. Nó không phân tích cú pháp các khóa để tìm ra cách cấu trúc tên của chúng hoặc thực thi bất kỳ quy tắc nào đối với chúng.

Đây là một ví dụ về các tên khóa được cấu trúc thành một hệ thống phân cấp dựa trên các dịch vụ thành phần:

```txt
AppName:Service1:ApiEndpoint
AppName:Service2:ApiEndpoint
```

Việc sử dụng dữ liệu cấu hình trong các framework ứng dụng có thể quy định các lược đồ đặt tên cụ thể cho các giá trị khóa. Ví dụ, framework Spring Cloud của Java định nghĩa các tài nguyên `Environment` cung cấp các cài đặt cho một ứng dụng Spring. Các tài nguyên này được tham số hóa bởi các biến bao gồm _tên ứng dụng_ và _hồ sơ_. Các khóa cho dữ liệu cấu hình liên quan đến Spring Cloud thường bắt đầu bằng hai yếu tố này được phân tách bởi một dấu phân cách.

Các khóa được lưu trữ trong App Configuration là các chuỗi phân biệt chữ hoa chữ thường, dựa trên unicode. Các khóa `app1` và `App1` là khác biệt trong một kho App Configuration. Hãy ghi nhớ điều này khi bạn sử dụng các cài đặt cấu hình trong một ứng dụng vì một số framework xử lý các khóa cấu hình không phân biệt chữ hoa chữ thường.

Bạn có thể sử dụng bất kỳ ký tự unicode nào trong tên khóa được nhập vào App Configuration ngoại trừ `*`, `,`, và `\`. Các ký tự này được dành riêng. Nếu bạn cần bao gồm một ký tự dành riêng, bạn phải thoát nó bằng cách sử dụng `\{Ký tự dành riêng}`. Có một giới hạn kích thước kết hợp là 10.000 ký tự trên một cặp khóa-giá trị. Giới hạn này bao gồm tất cả các ký tự trong khóa, giá trị của nó, và tất cả các thuộc tính tùy chọn liên quan. Trong giới hạn này, bạn có thể có nhiều cấp phân cấp cho các khóa.

##### Thiết kế không gian tên khóa

Có hai cách tiếp cận chung để đặt tên các khóa được sử dụng cho dữ liệu cấu hình: phẳng hoặc phân cấp. Các phương pháp này tương tự nhau từ quan điểm sử dụng ứng dụng, nhưng việc đặt tên phân cấp mang lại nhiều lợi thế:

- Dễ đọc hơn. Thay vì một chuỗi ký tự dài, các dấu phân cách trong một tên khóa phân cấp hoạt động như các khoảng trắng trong một câu.
- Dễ quản lý hơn. Một hệ thống phân cấp tên khóa đại diện cho các nhóm logic của dữ liệu cấu hình.
- Dễ sử dụng hơn. Việc viết một truy vấn khớp mẫu các khóa trong một cấu trúc phân cấp và chỉ truy xuất một phần dữ liệu cấu hình sẽ đơn giản hơn.

##### Gắn nhãn các khóa

Các giá trị khóa trong App Configuration có thể tùy chọn có một thuộc tính nhãn. Các nhãn được sử dụng để phân biệt các giá trị khóa có cùng một khóa. Một khóa _app1_ với các nhãn _A_ và _B_ tạo thành hai khóa riêng biệt trong một kho App Configuration. Theo mặc định, một giá trị khóa không có nhãn. Để tham chiếu rõ ràng đến một giá trị khóa không có nhãn, hãy sử dụng `\0` (được mã hóa URL là `%00`).

Nhãn cung cấp một cách thuận tiện để tạo các biến thể của một khóa. Một cách sử dụng phổ biến của các nhãn là để chỉ định nhiều môi trường cho cùng một khóa:

```txt
Key = AppName:DbEndpoint & Label = Test
Key = AppName:DbEndpoint & Label = Staging
Key = AppName:DbEndpoint & Label = Production
```

##### Phiên bản giá trị khóa

App Configuration không tự động phiên bản các giá trị khóa khi chúng được sửa đổi. Sử dụng các nhãn như một cách để tạo nhiều phiên bản của một giá trị khóa. Ví dụ, bạn có thể nhập một số phiên bản ứng dụng hoặc một ID commit Git trong các nhãn để xác định các giá trị khóa được liên kết với một bản dựng phần mềm cụ thể.

##### Truy vấn giá trị khóa

Mỗi giá trị khóa được xác định duy nhất bởi khóa của nó cộng với một nhãn có thể là `\0`. Bạn truy vấn một kho App Configuration cho các giá trị khóa bằng cách chỉ định một mẫu. Kho App Configuration trả về tất cả các giá trị khóa khớp với mẫu bao gồm các giá trị và thuộc tính tương ứng của chúng.

#### Giá trị

Các giá trị được gán cho các khóa cũng là các chuỗi unicode. Bạn có thể sử dụng tất cả các ký tự unicode cho các giá trị. Có một loại nội dung do người dùng định nghĩa tùy chọn được liên kết với mỗi giá trị. Sử dụng thuộc tính này để lưu trữ thông tin, ví dụ như một lược đồ mã hóa, về một giá trị giúp ứng dụng của bạn xử lý nó một cách chính xác.

Dữ liệu cấu hình được lưu trữ trong một kho App Configuration, bao gồm tất cả các khóa và giá trị, được mã hóa khi nghỉ và đang truyền. App Configuration không phải là một giải pháp thay thế cho Azure Key Vault. Không lưu trữ các bí mật ứng dụng trong đó.

### Quản lý các tính năng ứng dụng

Quản lý tính năng là một thực hành phát triển phần mềm hiện đại giúp tách rời việc phát hành tính năng khỏi việc triển khai mã và cho phép thay đổi nhanh chóng tính khả dụng của tính năng theo yêu cầu. Nó sử dụng một kỹ thuật gọi là cờ tính năng (còn được gọi là công tắc tính năng, chuyển đổi tính năng, v.v.) để quản lý động vòng đời của một tính năng.

#### Các khái niệm cơ bản

Dưới đây là một số thuật ngữ mới liên quan đến quản lý tính năng:

- **Cờ tính năng**: Cờ tính năng là một biến có trạng thái nhị phân là bật hoặc tắt. Cờ tính năng cũng có một khối mã liên quan. Trạng thái của cờ tính năng sẽ kích hoạt việc khối mã có chạy hay không.
- **Trình quản lý tính năng**: Trình quản lý tính năng là một gói ứng dụng xử lý vòng đời của tất cả các cờ tính năng trong một ứng dụng. Trình quản lý tính năng thường cung cấp chức năng bổ sung, chẳng hạn như lưu trữ cờ tính năng và cập nhật trạng thái của chúng.
- **Bộ lọc**: Bộ lọc là một quy tắc để đánh giá trạng thái của một cờ tính năng. Một nhóm người dùng, một loại thiết bị hoặc trình duyệt, một vị trí địa lý và một cửa sổ thời gian đều là những ví dụ về những gì một bộ lọc có thể đại diện.

Một triển khai hiệu quả của quản lý tính năng bao gồm ít nhất hai thành phần hoạt động phối hợp:

- Một ứng dụng sử dụng các cờ tính năng.
- Một kho lưu trữ riêng biệt lưu trữ các cờ tính năng và trạng thái hiện tại của chúng.

Cách các thành phần này tương tác được minh họa trong các ví dụ sau.

#### Sử dụng cờ tính năng trong mã

Mô hình cơ bản để triển khai cờ tính năng trong một ứng dụng là đơn giản. Bạn có thể coi một cờ tính năng như một biến trạng thái Boolean được sử dụng với một câu lệnh điều kiện `if` trong mã của bạn:

```csharp
if (featureFlag) {
    // Run the following code
}
```

Trong trường hợp này, nếu `featureFlag` được đặt thành `True`, khối mã được đính kèm sẽ được thực thi; nếu không, nó sẽ bị bỏ qua. Bạn có thể đặt giá trị của `featureFlag` một cách tĩnh, như trong ví dụ mã sau:

```csharp
bool featureFlag = true;
```

Bạn cũng có thể đánh giá trạng thái của cờ dựa trên các quy tắc nhất định:

```csharp
bool featureFlag = isBetaUser();
```

Bạn có thể mở rộng điều kiện để đặt hành vi ứng dụng cho một trong hai trạng thái:

```csharp
if (featureFlag) {
    // This following code will run if the featureFlag value is true
} else {
    // This following code will run if the featureFlag value is false
}
```

#### Khai báo cờ tính năng

Mỗi cờ tính năng có hai phần: một tên và một danh sách một hoặc nhiều bộ lọc được sử dụng để đánh giá xem trạng thái của một tính năng có đang bật hay không (nghĩa là, khi giá trị của nó là `True`). Một bộ lọc định nghĩa một trường hợp sử dụng khi một tính năng nên được bật.

Khi một cờ tính năng có nhiều bộ lọc, danh sách bộ lọc được duyệt theo thứ tự cho đến khi một trong các bộ lọc xác định tính năng nên được bật. Tại thời điểm đó, cờ tính năng là _bật_, và bất kỳ kết quả bộ lọc còn lại nào cũng bị bỏ qua. Nếu không có bộ lọc nào chỉ ra rằng tính năng nên được bật, cờ tính năng là _tắt_.

Trình quản lý tính năng hỗ trợ _appsettings.json_ làm nguồn cấu hình cho các cờ tính năng. Ví dụ sau đây cho thấy cách thiết lập các cờ tính năng trong một tệp JSON:

```jsonc
"FeatureManagement": {
    "FeatureA": true, // Feature flag set to on
    "FeatureB": false, // Feature flag set to off
    "FeatureC": {
        "EnabledFor": [
            {
                "Name": "Percentage",
                "Parameters": {
                    "Value": 50
                }
            }
        ]
    }
}
```

#### Kho lưu trữ cờ tính năng

Để sử dụng các cờ tính năng một cách hiệu quả, bạn cần phải bên ngoài hóa tất cả các cờ tính năng được sử dụng trong một ứng dụng. Cách tiếp cận này cho phép bạn thay đổi trạng thái cờ tính năng mà không cần sửa đổi và triển khai lại chính ứng dụng đó.

Azure App Configuration được thiết kế để trở thành một kho lưu trữ tập trung cho các cờ tính năng. Bạn có thể sử dụng nó để định nghĩa các loại cờ tính năng khác nhau và thao tác trạng thái của chúng một cách nhanh chóng và tự tin. Sau đó, bạn có thể sử dụng các thư viện App Configuration cho các framework ngôn ngữ lập trình khác nhau để dễ dàng truy cập các cờ tính năng này từ ứng dụng của bạn.

### Bảo mật dữ liệu cấu hình ứng dụng

#### Mã hóa dữ liệu cấu hình bằng cách sử dụng các khóa do khách hàng quản lý

Azure App Configuration mã hóa thông tin nhạy cảm khi nghỉ bằng cách sử dụng khóa mã hóa AES 256-bit do Microsoft cung cấp. Mỗi phiên bản App Configuration có khóa mã hóa riêng do dịch vụ quản lý và được sử dụng để mã hóa thông tin nhạy cảm. Thông tin nhạy cảm bao gồm các giá trị được tìm thấy trong các cặp khóa-giá trị. Khi khả năng khóa do khách hàng quản lý được bật, App Configuration sử dụng một danh tính được quản lý được gán cho phiên bản App Configuration để xác thực với Microsoft Entra ID. Danh tính được quản lý sau đó gọi Azure Key Vault và bao bọc khóa mã hóa của phiên bản App Configuration. Khóa mã hóa được bao bọc sau đó được lưu trữ và khóa mã hóa không được bao bọc được lưu vào bộ nhớ đệm trong App Configuration trong một giờ. App Configuration làm mới phiên bản không được bao bọc của khóa mã hóa của phiên bản App Configuration hàng giờ. Điều này đảm bảo tính khả dụng trong điều kiện hoạt động bình thường.

##### Bật khả năng khóa do khách hàng quản lý

Các thành phần sau đây là cần thiết để bật thành công khả năng khóa do khách hàng quản lý cho Azure App Configuration:

- Phiên bản Azure App Configuration bậc Standard
- Azure Key Vault với các tính năng soft-delete và purge-protection được bật
- Một khóa RSA hoặc RSA-HSM trong Key Vault: Khóa không được hết hạn, phải được bật và phải có cả khả năng wrap và unwrap được bật

Sau khi các tài nguyên này được định cấu hình, còn lại hai bước để cho phép Azure App Configuration sử dụng khóa Key Vault:

- Gán một danh tính được quản lý cho phiên bản Azure App Configuration
- Cấp quyền `GET`, `WRAP`, và `UNWRAP` cho danh tính trong chính sách truy cập của Key Vault mục tiêu.

#### Sử dụng các điểm cuối riêng tư cho Azure App Configuration

Bạn có thể sử dụng các điểm cuối riêng tư cho Azure App Configuration để cho phép các máy khách trên một mạng ảo truy cập dữ liệu một cách an toàn qua một liên kết riêng. Điểm cuối riêng tư sử dụng một địa chỉ IP từ không gian địa chỉ mạng ảo cho kho App Configuration của bạn. Lưu lượng mạng giữa các máy khách trên mạng ảo và kho App Configuration đi qua mạng ảo bằng cách sử dụng một liên kết riêng trên mạng xương sống của Microsoft, loại bỏ việc tiếp xúc với internet công cộng.

Việc sử dụng các điểm cuối riêng tư cho kho App Configuration của bạn cho phép bạn:

- Bảo mật chi tiết cấu hình ứng dụng của bạn bằng cách định cấu hình tường lửa để chặn tất cả các kết nối đến App Configuration trên điểm cuối công cộng.
- Tăng cường bảo mật cho mạng ảo đảm bảo dữ liệu không thoát ra ngoài.
- Kết nối an toàn đến kho App Configuration từ các mạng tại chỗ kết nối với mạng ảo bằng VPN hoặc ExpressRoutes với private-peering.

#### Danh tính được quản lý

Một danh tính được quản lý từ Microsoft Entra ID cho phép Azure App Configuration dễ dàng truy cập các tài nguyên được bảo vệ khác của Microsoft Entra ID, chẳng hạn như Azure Key Vault. Danh tính được quản lý bởi nền tảng Azure. Nó không yêu cầu bạn phải cung cấp hoặc xoay vòng bất kỳ bí mật nào.

Ứng dụng của bạn có thể được cấp hai loại danh tính:

- Một **danh tính do hệ thống gán** được gắn với kho cấu hình của bạn. Nó sẽ bị xóa nếu kho cấu hình của bạn bị xóa. Một kho cấu hình chỉ có thể có một danh tính do hệ thống gán.
- Một **danh tính do người dùng gán** là một tài nguyên Azure độc lập có thể được gán cho kho cấu hình của bạn. Một kho cấu hình có thể có nhiều danh tính do người dùng gán.

##### Thêm một danh tính do hệ thống gán

Để thiết lập một danh tính được quản lý bằng Azure CLI, hãy sử dụng lệnh `az appconfig identity assign` đối với một kho cấu hình hiện có. Ví dụ Azure CLI sau đây tạo một danh tính do hệ thống gán cho một kho Azure App Configuration có tên `myTestAppConfigStore`.

```sh
az appconfig identity assign \
    --name myTestAppConfigStore \
    --resource-group myResourceGroup
```

##### Thêm một danh tính do người dùng gán

Việc tạo một kho App Configuration với một danh tính do người dùng gán yêu cầu bạn tạo danh tính và sau đó gán định danh tài nguyên của nó cho kho của bạn. Các ví dụ Azure CLI sau đây tạo một danh tính do người dùng gán có tên `myUserAssignedIdentity` và gán nó cho một kho Azure App Configuration có tên `myTestAppConfigStore`.

Tạo một danh tính bằng lệnh `az identity create`:

```sh
az identity create --resource-group myResourceGroup --name myUserAssignedIdentity
```

Gán danh tính do người dùng gán mới cho kho cấu hình `myTestAppConfigStore`:

```sh
az appconfig identity assign --name myTestAppConfigStore \
    --resource-group myResourceGroup \
    --identities /subscriptions/[subscription id]/resourcegroups/myResourceGroup/providers/Microsoft.ManagedId
```