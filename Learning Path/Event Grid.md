# Azure Event Grid

## Tổng quan

Azure Event Grid được tích hợp sâu với các dịch vụ Azure và có thể được tích hợp với các dịch vụ của bên thứ ba. Nó đơn giản hóa việc tiêu thụ sự kiện và giảm chi phí bằng cách loại bỏ nhu cầu thăm dò liên tục. Event Grid định tuyến các sự kiện từ các tài nguyên Azure và không phải Azure một cách hiệu quả và đáng tin cậy, và phân phối các sự kiện đến các điểm cuối đăng ký đã đăng ký.

### Khám phá Azure Event Grid

Azure Event Grid là một dịch vụ phân phối thông điệp Pub Sub có khả năng mở rộng cao, được quản lý hoàn toàn, cung cấp các mẫu tiêu thụ thông điệp linh hoạt bằng cách sử dụng các giao thức Hypertext Transfer Protocol (HTTP) và Message Queuing Telemetry Transport (MQTT). Với Azure Event Grid, bạn có thể xây dựng các đường ống dữ liệu với dữ liệu thiết bị, tích hợp các ứng dụng và xây dựng kiến trúc không máy chủ dựa trên sự kiện. Event Grid cho phép các máy khách xuất bản và đăng ký các thông điệp qua các giao thức MQTT v3.1.1 và v5.0 để hỗ trợ các giải pháp Internet of Things (IoT). Thông qua HTTP, Event Grid cho phép bạn xây dựng các giải pháp dựa trên sự kiện trong đó một dịch vụ xuất bản thông báo các thay đổi trạng thái hệ thống của nó (sự kiện) cho các ứng dụng đăng ký. Event Grid có thể được cấu hình để gửi các sự kiện đến các người đăng ký (phân phối đẩy) hoặc người đăng ký có thể kết nối với Event Grid để đọc các sự kiện (phân phối kéo). Event Grid hỗ trợ đặc tả CloudEvents 1.0 để cung cấp khả năng tương tác giữa các hệ thống.

#### Các khái niệm trong Azure Event Grid

Có một số khái niệm trong Azure Event Grid bạn cần hiểu để giúp bạn bắt đầu.

##### Nhà xuất bản

Một nhà xuất bản là ứng dụng gửi sự kiện đến Event Grid. Nó có thể là cùng một ứng dụng nơi các sự kiện bắt nguồn, nguồn sự kiện. Các dịch vụ Azure xuất bản các sự kiện đến Event Grid để thông báo một sự kiện xảy ra trong dịch vụ của họ. Bạn có thể xuất bản các sự kiện từ ứng dụng của riêng bạn. Các tổ chức lưu trữ các dịch vụ bên ngoài Azure cũng có thể xuất bản các sự kiện thông qua Event Grid.

Một _đối tác_ là một loại nhà xuất bản gửi các sự kiện từ hệ thống của mình để làm cho chúng có sẵn cho khách hàng Azure. Các đối tác không chỉ có thể xuất bản các sự kiện đến Azure Event Grid, mà họ còn có thể nhận các sự kiện từ đó. Các khả năng này được bật thông qua tính năng Sự kiện Đối tác.

##### Sự kiện và CloudEvents

Một sự kiện là lượng thông tin nhỏ nhất mô tả đầy đủ một điều gì đó đã xảy ra trong một hệ thống. Mọi sự kiện đều có thông tin chung như `source` của sự kiện, `time` sự kiện diễn ra và một định danh duy nhất. Mọi sự kiện cũng có thông tin cụ thể chỉ liên quan đến loại sự kiện cụ thể.

Event Grid tuân thủ tiêu chuẩn mở [CloudEvents 1.0](https://github.com/cloudevents/spec) của Cloud Native Computing Foundation bằng cách sử dụng [liên kết giao thức HTTP](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/bindings/http-protocol-binding.md) với [định dạng JSON](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/formats/json-format.md). Điều đó có nghĩa là các giải pháp của bạn xuất bản và tiêu thụ các thông điệp sự kiện bằng một định dạng như ví dụ sau:

```json
{
  "specversion": "1.0",
  "type": "com.yourcompany.order.created",
  "source": "https://yourcompany.com/orders/",
  "subject": "O-28964",
  "id": "A234-1234-1234",
  "time": "2018-04-05T17:31:00Z",
  "comexampleextension1": "value",
  "comexampleothervalue": 5,
  "datacontenttype": "application/json",
  "data": {
    "orderId": "O-28964",
    "URL": "https://com.yourcompany/orders/O-28964"
  }
}
```

Kích thước tối đa được phép cho một sự kiện là 1 MB. Các sự kiện trên 64 KB được tính phí theo gia số 64 KB.

##### Nguồn sự kiện

Nguồn sự kiện là nơi sự kiện xảy ra. Mỗi nguồn sự kiện liên quan đến một hoặc nhiều loại sự kiện. Ví dụ, Azure Storage là nguồn sự kiện cho các sự kiện blob được tạo. IoT Hub là nguồn sự kiện cho các sự kiện thiết bị được tạo. Ứng dụng của bạn là nguồn sự kiện cho các sự kiện tùy chỉnh mà bạn định nghĩa. Các nguồn sự kiện chịu trách nhiệm gửi các sự kiện đến Event Grid.

##### Chủ đề

Một chủ đề lưu giữ các sự kiện đã được xuất bản đến Event Grid. Bạn thường sử dụng tài nguyên chủ đề cho một bộ sưu tập các sự kiện liên quan. Để phản hồi các loại sự kiện nhất định, người đăng ký (một dịch vụ Azure hoặc các ứng dụng khác) quyết định đăng ký chủ đề nào. Có một số loại chủ đề: chủ đề tùy chỉnh, chủ đề hệ thống và chủ đề đối tác.

**Chủ đề hệ thống** là các chủ đề tích hợp được cung cấp bởi các dịch vụ Azure. Bạn không thấy các chủ đề hệ thống trong đăng ký Azure của mình vì nhà xuất bản sở hữu các chủ đề, nhưng bạn có thể đăng ký chúng. Để đăng ký, bạn cung cấp thông tin về tài nguyên bạn muốn nhận sự kiện từ đó. Miễn là bạn có quyền truy cập vào tài nguyên, bạn có thể đăng ký các sự kiện của nó.

**Chủ đề tùy chỉnh** là các chủ đề ứng dụng và bên thứ ba. Khi bạn tạo hoặc được gán quyền truy cập vào một chủ đề tùy chỉnh, bạn sẽ thấy chủ đề tùy chỉnh đó trong đăng ký của mình.

**Chủ đề đối tác** là một loại chủ đề được sử dụng để đăng ký các sự kiện được xuất bản bởi một đối tác. Tính năng cho phép loại tích hợp này được gọi là Sự kiện Đối tác. Thông qua tích hợp đó, bạn có được một chủ đề đối tác nơi các sự kiện từ một hệ thống đối tác được cung cấp. Khi bạn có một chủ đề đối tác, bạn tạo một đăng ký sự kiện như bạn sẽ làm cho bất kỳ loại chủ đề nào khác.

##### Đăng ký sự kiện

Một đăng ký cho Event Grid biết bạn quan tâm đến việc nhận các sự kiện nào trên một chủ đề. Khi tạo đăng ký, bạn cung cấp một điểm cuối để xử lý sự kiện. Bạn có thể lọc các sự kiện được gửi đến điểm cuối. Bạn có thể lọc theo loại sự kiện hoặc mẫu chủ đề. Đặt thời gian hết hạn cho các đăng ký sự kiện chỉ cần thiết trong một thời gian giới hạn và bạn không muốn lo lắng về việc dọn dẹp các đăng ký đó.

##### Trình xử lý sự kiện

Từ góc độ Event Grid, trình xử lý sự kiện là nơi sự kiện được gửi đến. Trình xử lý thực hiện một số hành động tiếp theo để xử lý sự kiện. Event Grid hỗ trợ một số loại trình xử lý. Bạn có thể sử dụng một dịch vụ Azure được hỗ trợ hoặc webhook của riêng bạn làm trình xử lý. Tùy thuộc vào loại trình xử lý, Event Grid tuân theo các cơ chế khác nhau để đảm bảo việc phân phối sự kiện. Đối với các trình xử lý sự kiện webhook HTTP, sự kiện được thử lại cho đến khi trình xử lý trả về mã trạng thái `200 – OK`. Đối với Hàng đợi lưu trữ Azure, các sự kiện được thử lại cho đến khi dịch vụ Hàng đợi xử lý thành công việc đẩy thông điệp vào hàng đợi.

##### Bảo mật

Event Grid cung cấp bảo mật cho việc đăng ký các chủ đề và khi xuất bản các sự kiện đến các chủ đề. Khi đăng ký, bạn phải có đủ quyền trên chủ đề Event Grid. Nếu sử dụng phân phối đẩy, trình xử lý sự kiện là một dịch vụ Azure, và một danh tính được quản lý được sử dụng để xác thực Event Grid, danh tính được quản lý đó phải có một vai trò RBAC thích hợp. Ví dụ, nếu gửi các sự kiện đến Event Hubs, danh tính được quản lý được sử dụng trong đăng ký sự kiện phải là thành viên của vai trò Event Hubs Data Sender.

### Khám phá lược đồ sự kiện

Azure Event Grid hỗ trợ hai loại lược đồ sự kiện: lược đồ sự kiện Event Grid và lược đồ sự kiện Cloud. Các sự kiện bao gồm một tập hợp bốn thuộc tính chuỗi bắt buộc. Các thuộc tính này là chung cho tất cả các sự kiện từ bất kỳ nhà xuất bản nào.

Đối tượng dữ liệu có các thuộc tính cụ thể cho mỗi nhà xuất bản. Đối với các chủ đề hệ thống, các thuộc tính này cụ thể cho nhà cung cấp tài nguyên, chẳng hạn như Azure Storage hoặc Azure Event Hubs.

Các nguồn sự kiện gửi các sự kiện đến Azure Event Grid trong một mảng, có thể có một số đối tượng sự kiện. Khi đăng các sự kiện lên một chủ đề Event Grid, mảng có thể có tổng kích thước lên đến 1 MB. Mỗi sự kiện trong mảng bị giới hạn ở 1 MB. Nếu một sự kiện hoặc mảng lớn hơn giới hạn kích thước, bạn sẽ nhận được phản hồi `413 Payload Too Large`. Tuy nhiên, các hoạt động được tính phí theo gia số 64 KB.

Event Grid gửi các sự kiện đến người đăng ký trong một mảng có một sự kiện duy nhất. Bạn có thể tìm thấy lược đồ JSON cho sự kiện Event Grid và tải trọng dữ liệu của mỗi nhà xuất bản Azure trong [kho lược đồ sự kiện](https://github.com/Azure/azure-rest-api-specs/tree/master/specification/eventgrid/data-plane).

#### Lược đồ sự kiện

Ví dụ sau đây cho thấy các thuộc tính được sử dụng bởi tất cả các nhà xuất bản sự kiện:

```ts
[
  {
    "topic": string,
    "subject": string,
    "id": string,
    "eventType": string,
    "eventTime": string,
    "data":{
      object-unique-to-each-publisher
    },
    "dataVersion": string,
    "metadataVersion": string
  }
]
```

#### Thuộc tính sự kiện

Tất cả các sự kiện đều có dữ liệu cấp cao nhất sau đây:

| Thuộc tính        | Loại   | Bắt buộc                                                                                                                                                 | Mô tả                                                                                                                          |
| --------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| topic           | string | Không. Nếu không được bao gồm, Event Grid sẽ đóng dấu vào sự kiện. Nếu được bao gồm, nó phải khớp chính xác với ID Azure Resource Manager của chủ đề Event Grid.                | Đường dẫn tài nguyên đầy đủ đến nguồn sự kiện. Trường này không thể ghi được. Event Grid cung cấp giá trị này.                                  |
| subject         | string | Có                                                                                                                                                      | Đường dẫn do nhà xuất bản định nghĩa đến chủ đề sự kiện.                                                                                         |
| eventType       | string | Có                                                                                                                                                      | Một trong các loại sự kiện đã đăng ký cho nguồn sự kiện này.                                                                             |
| eventTime       | string | Có                                                                                                                                                      | Thời gian sự kiện được tạo dựa trên thời gian UTC của nhà cung cấp.                                                                    |
| id              | string | Có                                                                                                                                                      | Định danh duy nhất cho sự kiện.                                                                                                     |
| data            | object | Không                                                                                                                                                       | Dữ liệu sự kiện cụ thể cho nhà cung cấp tài nguyên.                                                                                        |
| dataVersion     | string | Không. Nếu không được bao gồm, nó sẽ được đóng dấu bằng một giá trị trống.                                                                                                  | Phiên bản lược đồ của đối tượng dữ liệu. Nhà xuất bản định nghĩa phiên bản lược đồ.                                                     |
| metadataVersion | string | Không. Nếu không được bao gồm, Event Grid sẽ đóng dấu vào sự kiện. Nếu được bao gồm, phải khớp chính xác với `metadataVersion` của Event Grid Schema (hiện tại, chỉ `1`) | Phiên bản lược đồ của siêu dữ liệu sự kiện. Event Grid định nghĩa lược đồ của các thuộc tính cấp cao nhất. Event Grid cung cấp giá trị này. |

Đối với các chủ đề tùy chỉnh, nhà xuất bản sự kiện xác định đối tượng dữ liệu. Dữ liệu cấp cao nhất phải có các trường giống như các sự kiện được định nghĩa tài nguyên tiêu chuẩn.

Khi xuất bản các sự kiện đến các chủ đề tùy chỉnh, hãy tạo các chủ đề cho các sự kiện của bạn để người đăng ký dễ dàng biết liệu họ có quan tâm đến sự kiện đó hay không. Người đăng ký sử dụng chủ đề để lọc và định tuyến các sự kiện. Cân nhắc cung cấp đường dẫn nơi sự kiện xảy ra, để người đăng ký có thể lọc theo các phân đoạn của đường dẫn đó. Đường dẫn cho phép người đăng ký lọc các sự kiện một cách hẹp hoặc rộng. Ví dụ, nếu bạn cung cấp một đường dẫn ba phân đoạn như `/A/B/C` trong chủ đề, người đăng ký có thể lọc theo phân đoạn đầu tiên `/A` để nhận một tập hợp rộng các sự kiện. Những người đăng ký đó sẽ nhận được các sự kiện có chủ đề như `/A/B/C` hoặc `/A/D/E`. Những người đăng ký khác có thể lọc theo `/A/B` để nhận một tập hợp các sự kiện hẹp hơn.

Đôi khi chủ đề của bạn cần thêm chi tiết về những gì đã xảy ra. Ví dụ, nhà xuất bản **Tài khoản lưu trữ** cung cấp chủ đề `/blobServices/default/containers/<tên-container>/blobs/<tệp>` khi một tệp được thêm vào một container. Một người đăng ký có thể lọc theo đường dẫn `/blobServices/default/containers/testcontainer` để nhận tất cả các sự kiện cho container đó nhưng không phải các container khác trong tài khoản lưu trữ. Một người đăng ký cũng có thể lọc hoặc định tuyến theo hậu tố `.txt` để chỉ làm việc với các tệp văn bản.

#### Lược đồ sự kiện đám mây

Ngoài lược đồ sự kiện mặc định của mình, Azure Event Grid hỗ trợ nguyên bản các sự kiện trong triển khai JSON của CloudEvents v1.0 và liên kết giao thức HTTP. CloudEvents là một đặc tả mở để mô tả dữ liệu sự kiện.

CloudEvents đơn giản hóa khả năng tương tác bằng cách cung cấp một lược đồ sự kiện chung để xuất bản và tiêu thụ các sự kiện dựa trên đám mây. Lược đồ này cho phép các công cụ thống nhất, các cách tiêu chuẩn để định tuyến & xử lý các sự kiện, và các cách phổ biến để khử tuần tự lược đồ sự kiện bên ngoài. Với một lược đồ chung, bạn có thể dễ dàng tích hợp công việc trên các nền tảng.

Đây là một ví dụ về một sự kiện Azure Blob Storage ở định dạng CloudEvents:

```json
{
  "specversion": "1.0",
  "type": "Microsoft.Storage.BlobCreated",
  "source": "/subscriptions/{subscription-id}/resourceGroups/{resource-group}/providers/Microsoft.Storage/storageAccounts/{storage-account}",
  "id": "9aeb0fdf-c01e-0131-0922-9eb54906e209",
  "time": "2019-11-18T15:13:39.4589254Z",
  "subject": "blobServices/default/containers/{storage-container}/blobs/{new-file}",
  "dataschema": "#",
  "data": {
    "api": "PutBlockList",
    "clientRequestId": "4c5dd7fb-2c48-4a27-bb30-5361b5de920a",
    "requestId": "9aeb0fdf-c01e-0131-0922-9eb549000000",
    "eTag": "0x8D76C39E4407333",
    "contentType": "image/png",
    "contentLength": 30699,
    "blobType": "BlockBlob",
    "url": "https://gridtesting.blob.core.windows.net/testcontainer/{new-file}",
    "sequencer": "000000000000000000000000000099240000000000c41c18",
    "storageDiagnostics": {
      "batchId": "681fe319-3006-00a8-0022-9e7cde000000"
    }
  }
}
```

Mô tả chi tiết các trường có sẵn, loại và định nghĩa của chúng trong CloudEvents v1.0 [có sẵn tại đây](https://github.com/cloudevents/spec/blob/v1.0/spec.md#required-attributes).

Các giá trị tiêu đề cho các sự kiện được phân phối trong lược đồ CloudEvents và lược đồ Event Grid là giống nhau ngoại trừ `content-type`. Đối với lược đồ CloudEvents, giá trị tiêu đề đó là `"content-type":"application/cloudevents+json; charset=utf-8"`. Đối với lược đồ Event Grid, giá trị tiêu đề đó là `"content-type":"application/json; charset=utf-8"`.

Bạn có thể sử dụng Event Grid cho cả đầu vào và đầu ra của các sự kiện trong lược đồ CloudEvents. Bạn có thể sử dụng CloudEvents cho các sự kiện hệ thống, như các sự kiện Blob Storage và các sự kiện IoT Hub, và các sự kiện tùy chỉnh. Nó cũng có thể chuyển đổi các sự kiện đó trên dây qua lại.

### Khám phá độ bền phân phối sự kiện

Event Grid cung cấp khả năng phân phối bền vững. Nó cố gắng phân phối mỗi sự kiện ít nhất một lần cho mỗi đăng ký khớp ngay lập tức. Nếu điểm cuối của người đăng ký không xác nhận đã nhận được sự kiện hoặc nếu có lỗi, Event Grid sẽ thử lại việc phân phối dựa trên một lịch trình thử lại cố định và chính sách thử lại. Theo mặc định, Event Grid phân phối một sự kiện tại một thời điểm cho người đăng ký, và tải trọng là một mảng với một sự kiện duy nhất.

:information_source: Event Grid không đảm bảo thứ tự cho việc phân phối sự kiện, vì vậy người đăng ký có thể nhận chúng không theo thứ tự.

#### Lịch trình thử lại

Khi Event Grid nhận được lỗi cho một lần thử phân phối sự kiện, Event Grid quyết định xem nó có nên: thử lại việc phân phối, đưa sự kiện vào thư mục dead-letter, hoặc bỏ sự kiện dựa trên loại lỗi.

Nếu lỗi được trả về bởi điểm cuối đã đăng ký là một lỗi liên quan đến cấu hình mà không thể khắc phục được bằng cách thử lại, Event Grid sẽ: thực hiện dead-lettering cho sự kiện, hoặc bỏ sự kiện nếu dead-letter không được cấu hình.

Bảng sau mô tả các loại điểm cuối và các lỗi mà việc thử lại không xảy ra:

| Loại điểm cuối   | Mã lỗi                                                              |
| --------------- | ------------------------------------------------------------------------ |
| Tài nguyên Azure | 400 (Yêu cầu xấu), 413 (Thực thể yêu cầu quá lớn)                     |
| Webhook         | 400 (Yêu cầu xấu), 413 (Thực thể yêu cầu quá lớn), 401 (Không được ủy quyền) |

:bangbang: Nếu Dead-Letter không được cấu hình cho một điểm cuối, các sự kiện sẽ bị loại bỏ khi các lỗi trên xảy ra. Cân nhắc cấu hình Dead-Letter nếu bạn không muốn các loại sự kiện này bị loại bỏ.

Nếu lỗi được trả về bởi điểm cuối đã đăng ký không nằm trong danh sách trước đó, Event Grid đợi 30 giây để nhận phản hồi sau khi phân phối một thông điệp. Sau 30 giây, nếu điểm cuối chưa phản hồi, thông điệp sẽ được xếp hàng để thử lại. Event Grid sử dụng chính sách thử lại lũy thừa giảm dần cho việc phân phối sự kiện.

Nếu điểm cuối phản hồi trong vòng 3 phút, Event Grid cố gắng loại bỏ sự kiện khỏi hàng đợi thử lại một cách tốt nhất có thể nhưng các bản sao có thể vẫn được nhận. Event Grid thêm một chút ngẫu nhiên hóa vào tất cả các bước thử lại và có thể bỏ qua một số lần thử lại nếu một điểm cuối không khỏe mạnh một cách nhất quán, không hoạt động trong một thời gian dài hoặc dường như bị quá tải.

#### Chính sách thử lại

Bạn có thể tùy chỉnh chính sách thử lại khi tạo một đăng ký sự kiện bằng cách sử dụng hai cấu hình sau. Một sự kiện bị loại bỏ nếu một trong các giới hạn của chính sách thử lại bị đạt.

- **Số lần thử tối đa** - Giá trị phải là một số nguyên từ 1 đến 30. Giá trị mặc định là 30.
- **Thời gian tồn tại của sự kiện (TTL)** - Giá trị phải là một số nguyên từ 1 đến 1440. Giá trị mặc định là 1440 phút

Ví dụ sau cho thấy cách đặt số lần thử tối đa là 18 bằng Azure CLI.

```sh
az eventgrid event-subscription create \
  -g gridResourceGroup \
  --topic-name <topic_name> \
  --name <event_subscription_name> \
  --endpoint <endpoint_URL> \
  --max-delivery-attempts 18
```

#### Xử lý hàng loạt đầu ra

Bạn có thể cấu hình Event Grid để xử lý hàng loạt các sự kiện để phân phối nhằm cải thiện hiệu suất HTTP trong các kịch bản thông lượng cao. Xử lý hàng loạt bị tắt theo mặc định và có thể được bật cho mỗi đăng ký thông qua cổng thông tin, CLI, PowerShell hoặc SDK.

Phân phối hàng loạt có hai cài đặt:

- **Số sự kiện tối đa mỗi lô** - Số lượng sự kiện tối đa mà Event Grid phân phối mỗi lô. Con số này sẽ không bị vượt quá, tuy nhiên có thể có ít sự kiện hơn được phân phối nếu không có sự kiện nào khác có sẵn tại thời điểm xuất bản. Event Grid không trì hoãn các sự kiện để tạo một lô nếu có ít sự kiện hơn. Phải từ 1 đến 5.000.
- **Kích thước lô ưu tiên tính bằng kilobyte** - Ngưỡng mục tiêu cho kích thước lô tính bằng kilobyte. Tương tự như số sự kiện tối đa, kích thước lô có thể nhỏ hơn nếu không có nhiều sự kiện hơn có sẵn tại thời điểm xuất bản. Có thể một lô lớn hơn kích thước lô ưu tiên nếu một sự kiện duy nhất lớn hơn kích thước ưu tiên. Ví dụ, nếu kích thước ưu tiên là 4 KB và một sự kiện 10 KB được đẩy đến Event Grid, sự kiện 10 KB vẫn sẽ được phân phối trong lô riêng của nó thay vì bị loại bỏ.

#### Phân phối bị trì hoãn

Khi một điểm cuối gặp lỗi phân phối, Event Grid bắt đầu trì hoãn việc phân phối và thử lại các sự kiện đến điểm cuối đó. Ví dụ, nếu 10 sự kiện đầu tiên được xuất bản đến một điểm cuối bị lỗi, Event Grid giả định rằng điểm cuối đang gặp sự cố và sẽ trì hoãn tất cả các lần thử lại tiếp theo và các lần phân phối mới, trong một khoảng thời gian - trong một số trường hợp lên đến vài giờ.

Mục đích chức năng của việc phân phối bị trì hoãn là để bảo vệ các điểm cuối không khỏe mạnh và hệ thống Event Grid. Nếu không có việc lùi lại và trì hoãn việc phân phối đến các điểm cuối không khỏe mạnh, chính sách thử lại và khả năng khối lượng của Event Grid có thể dễ dàng làm quá tải một hệ thống.

#### Sự kiện dead-letter

Khi Event Grid không thể phân phối một sự kiện trong một khoảng thời gian nhất định hoặc sau khi cố gắng phân phối sự kiện một số lần, nó có thể gửi sự kiện không được phân phối đến một tài khoản lưu trữ. Quá trình này được gọi là **dead-lettering**. Event Grid dead-letters một sự kiện khi **một trong các** điều kiện sau đây được đáp ứng.

- Sự kiện không được phân phối trong thời gian **time-to-live**.
- **Số lần thử** phân phối sự kiện vượt quá giới hạn.

Nếu một trong các điều kiện được đáp ứng, sự kiện sẽ bị loại bỏ hoặc dead-lettered. Theo mặc định, Event Grid không bật dead-lettering. Để bật nó, bạn phải chỉ định một tài khoản lưu trữ để giữ các sự kiện không được phân phối khi tạo đăng ký sự kiện. Bạn kéo các sự kiện từ tài khoản lưu trữ này để giải quyết các lần phân phối.

Nếu Event Grid nhận được mã phản hồi 400 (Bad Request) hoặc 413 (Request Entity Too Large), nó sẽ lập tức lên lịch cho sự kiện dead-lettering. Các mã phản hồi này chỉ ra rằng việc phân phối sự kiện đã thất bại.

Có một độ trễ năm phút giữa lần thử cuối cùng để phân phối một sự kiện và việc phân phối đến vị trí dead-letter. Độ trễ này nhằm giảm số lượng hoạt động lưu trữ Blob. Nếu vị trí dead-letter không khả dụng trong bốn giờ, sự kiện sẽ bị loại bỏ.

#### Thuộc tính phân phối tùy chỉnh

Đăng ký sự kiện cho phép bạn thiết lập các tiêu đề HTTP được bao gồm trong các sự kiện được phân phối. Khả năng này cho phép bạn đặt các tiêu đề tùy chỉnh được yêu cầu bởi một đích đến. Bạn có thể thiết lập tối đa 10 tiêu đề khi tạo đăng ký sự kiện. Mỗi giá trị tiêu đề không được lớn hơn 4.096 byte. Bạn có thể đặt các tiêu đề tùy chỉnh trên các sự kiện được phân phối đến các đích sau:

- Webhooks
- Các chủ đề và hàng đợi Azure Service Bus
- Azure Event Hubs
- Relay Hybrid Connections

Trước khi đặt vị trí dead-letter, bạn phải có một tài khoản lưu trữ với một container. Bạn cung cấp điểm cuối cho container này khi tạo đăng ký sự kiện.

### Kiểm soát quyền truy cập vào các sự kiện

Azure Event Grid cho phép bạn kiểm soát mức độ truy cập được cấp cho các người dùng khác nhau để thực hiện các hoạt động quản lý khác nhau như liệt kê các đăng ký sự kiện, tạo các đăng ký mới và tạo khóa. Event Grid sử dụng kiểm soát truy cập dựa trên vai trò của Azure (Azure RBAC).

#### Các vai trò tích hợp sẵn

Event Grid cung cấp các vai trò tích hợp sẵn sau:

| Vai trò                                | Mô tả                                               |
| --------------- | --------------------------------------------------------- |
| Event Grid Subscription Reader      | Cho phép bạn đọc các đăng ký sự kiện Event Grid.             |
| Event Grid Subscription Contributor | Cho phép bạn quản lý các hoạt động đăng ký sự kiện Event Grid. |
| Event Grid Contributor              | Cho phép bạn tạo và quản lý các tài nguyên Event Grid.          |
| Event Grid Data Sender              | Cho phép bạn gửi các sự kiện đến các chủ đề Event Grid.                |

Các vai trò Event Grid Subscription Reader và Event Grid Subscription Contributor dùng để quản lý các đăng ký sự kiện. Chúng quan trọng khi triển khai các miền sự kiện vì chúng cấp cho người dùng các quyền cần thiết để đăng ký các chủ đề trong miền sự kiện của bạn. Các vai trò này tập trung vào các đăng ký sự kiện và không cấp quyền truy cập cho các hành động như tạo chủ đề.

Vai trò Event Grid Contributor cho phép bạn tạo và quản lý các tài nguyên Event Grid.

#### Quyền cho đăng ký sự kiện

Nếu bạn đang sử dụng một trình xử lý sự kiện không phải là WebHook (chẳng hạn như một event hub hoặc queue storage), bạn cần quyền ghi vào tài nguyên đó. Việc kiểm tra quyền này ngăn chặn một người dùng không được ủy quyền gửi các sự kiện đến tài nguyên của bạn.

Bạn phải có quyền **Microsoft.EventGrid/EventSubscriptions/Write** trên tài nguyên là nguồn sự kiện. Bạn cần quyền này vì bạn đang ghi một đăng ký mới ở phạm vi của tài nguyên. Tài nguyên bắt buộc khác nhau tùy thuộc vào việc bạn đang đăng ký một chủ đề hệ thống hay chủ đề tùy chỉnh. Cả hai loại đều được mô tả trong phần này.

| Loại chủ đề    | Mô tả                                                                                                                                                                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Chủ đề hệ thống | Cần quyền ghi một đăng ký sự kiện mới ở phạm vi của tài nguyên xuất bản sự kiện. Định dạng của tài nguyên là: `/subscriptions/{subscription-id}/resourceGroups/{resource-group-name}/providers/{resource-provider}/{resource-type}/{resource-name}` |
| Chủ đề tùy chỉnh | Cần quyền ghi một đăng ký sự kiện mới ở phạm vi của chủ đề event grid. Định dạng của tài nguyên là: `/subscriptions/{subscription-id}/resourceGroups/{resource-group-name}/providers/Microsoft.EventGrid/topics/{topic-name}`                          |

### Nhận sự kiện bằng cách sử dụng webhooks

Webhooks là một trong nhiều cách để nhận các sự kiện từ Azure Event Grid. Khi một sự kiện mới đã sẵn sàng, dịch vụ Event Grid gửi yêu cầu HTTP đến điểm cuối được cấu hình với sự kiện trong phần thân yêu cầu.

Giống như nhiều dịch vụ khác hỗ trợ webhook, Event Grid yêu cầu bạn chứng minh quyền sở hữu điểm cuối Webhook của mình trước khi nó bắt đầu phân phối các sự kiện đến điểm cuối đó. Yêu cầu này ngăn chặn một người dùng độc hại làm ngập điểm cuối của bạn bằng các sự kiện.

Khi bạn sử dụng bất kỳ ba dịch vụ Azure sau đây, cơ sở hạ tầng Azure tự động xử lý xác thực này:

- Azure Logic Apps với Event Grid Connector
- Azure Automation thông qua webhook
- Azure Functions với Event Grid Trigger

#### Xác thực điểm cuối với các sự kiện Event Grid

Nếu bạn đang sử dụng bất kỳ loại điểm cuối nào khác, chẳng hạn như một hàm Azure dựa trên trình kích hoạt HTTP, mã điểm cuối của bạn cần tham gia vào quá trình bắt tay xác thực với Event Grid. Event Grid hỗ trợ hai cách xác thực đăng ký.

- **Bắt tay đồng bộ**: Tại thời điểm tạo đăng ký sự kiện, Event Grid gửi một sự kiện xác thực đăng ký đến điểm cuối của bạn. Lược đồ của sự kiện này tương tự như bất kỳ sự kiện Event Grid nào khác. Phần dữ liệu của sự kiện này bao gồm một thuộc tính `validationCode`. Ứng dụng của bạn xác minh rằng yêu cầu xác thực là dành cho một đăng ký sự kiện dự kiến, và trả về mã xác thực trong phản hồi một cách đồng bộ. Cơ chế bắt tay này được hỗ trợ trong tất cả các phiên bản Event Grid.
- **Bắt tay không đồng bộ**: Trong một số trường hợp, bạn không thể trả về ValidationCode trong phản hồi một cách đồng bộ. Ví dụ, nếu bạn sử dụng một dịch vụ bên thứ ba (như [Zapier](https://zapier.com/) hoặc [IFTTT](https://ifttt.com/)), bạn không thể phản hồi theo chương trình với mã xác thực.

Bắt đầu với phiên bản 2018-05-01-preview, Event Grid hỗ trợ một quá trình bắt tay xác thực thủ công. Nếu bạn đang tạo một đăng ký sự kiện với một SDK hoặc công cụ sử dụng phiên bản API 2018-05-01-preview trở lên, Event Grid gửi một thuộc tính `validationUrl` trong phần dữ liệu của sự kiện xác thực đăng ký. Để hoàn tất quá trình bắt tay, hãy tìm URL đó trong dữ liệu sự kiện và thực hiện yêu cầu GET đến đó. Bạn có thể sử dụng máy khách REST hoặc trình duyệt web của mình.

URL được cung cấp có giá trị trong 5 phút. Trong thời gian đó, trạng thái cấp phép của đăng ký sự kiện là `AwaitingManualAction`. Nếu bạn không hoàn tất xác thực thủ công trong vòng 5 phút, trạng thái cấp phép sẽ được đặt thành `Failed`. Bạn phải tạo lại đăng ký sự kiện trước khi bắt đầu xác thực thủ công.

Cơ chế xác thực này cũng yêu cầu điểm cuối webhook trả về mã trạng thái HTTP 200 để nó biết rằng yêu cầu POST cho sự kiện xác thực đã được chấp nhận trước khi nó có thể được đặt ở chế độ xác thực thủ công. Nói cách khác, nếu điểm cuối trả về 200 nhưng không trả về phản hồi xác thực đồng bộ, chế độ sẽ chuyển sang chế độ xác thực thủ công. Nếu có yêu cầu GET trên URL xác thực trong vòng 5 phút, quá trình bắt tay xác thực được coi là thành công.

:information_source: Việc sử dụng chứng chỉ tự ký để xác thực không được hỗ trợ. Thay vào đó, hãy sử dụng chứng chỉ đã ký từ một cơ quan cấp chứng chỉ thương mại (CA).

### Lọc sự kiện

Khi tạo đăng ký sự kiện, bạn có ba tùy chọn để lọc:

- Loại sự kiện
- Chủ đề bắt đầu bằng hoặc kết thúc bằng
- Các trường và toán tử nâng cao

#### Lọc theo loại sự kiện

Theo mặc định, tất cả các loại sự kiện cho nguồn sự kiện được gửi đến điểm cuối. Bạn có thể quyết định chỉ gửi các loại sự kiện nhất định đến điểm cuối của mình. Ví dụ, bạn có thể nhận thông báo về các bản cập nhật cho tài nguyên của mình, nhưng không nhận thông báo cho các hoạt động khác như xóa. Trong trường hợp đó, hãy lọc theo loại sự kiện `Microsoft.Resources.ResourceWriteFailure` hoặc `Microsoft.Resources.ResourceWriteSuccess`. Cung cấp một mảng với các loại sự kiện, hoặc chỉ định `All` để nhận tất cả các loại sự kiện cho nguồn sự kiện.

Cú pháp JSON để lọc theo loại sự kiện là:

```json
"filter": {
  "includedEventTypes": [
    "Microsoft.Resources.ResourceWriteFailure",
    "Microsoft.Resources.ResourceWriteSuccess"
  ]
}
```

#### Lọc theo chủ đề

Để lọc đơn giản theo chủ đề, hãy chỉ định một giá trị bắt đầu hoặc kết thúc cho chủ đề. Ví dụ, bạn có thể chỉ định chủ đề kết thúc bằng `.txt` để chỉ nhận các sự kiện liên quan đến việc tải lên một tệp văn bản vào tài khoản lưu trữ. Hoặc, bạn có thể lọc chủ đề bắt đầu bằng `/blobServices/default/containers/testcontainer` để nhận tất cả các sự kiện cho container đó nhưng không phải các container khác trong tài khoản lưu trữ.

Cú pháp JSON để lọc theo chủ đề là:

```json
"filter": {
  "subjectBeginsWith": "/blobServices/default/containers/mycontainer/log",
  "subjectEndsWith": ".jpg"
}
```

#### Lọc nâng cao

Để lọc theo các giá trị trong các trường dữ liệu và chỉ định toán tử so sánh, hãy sử dụng tùy chọn lọc nâng cao. Trong lọc nâng cao, bạn chỉ định:

- loại toán tử - Loại so sánh.
- khóa - Trường trong dữ liệu sự kiện mà bạn đang sử dụng để lọc. Nó có thể là một số, boolean hoặc chuỗi.
- giá trị hoặc các giá trị - Giá trị hoặc các giá trị để so sánh với khóa.

Cú pháp JSON để sử dụng các bộ lọc nâng cao là:

```json
"filter": {
  "advancedFilters": [
    {
      "operatorType": "NumberGreaterThanOrEquals",
      "key": "Data.Key1",
      "value": 5
    },
    {
      "operatorType": "StringContains",
      "key": "Subject",
      "values": ["container1", "container2"]
    }
  ]
}
```