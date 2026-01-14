# Azure Event Hubs

## Tổng quan

Azure Event Hubs là một nền tảng truyền dữ liệu lớn và dịch vụ tiếp nhận sự kiện. Nó có thể nhận và xử lý hàng triệu sự kiện mỗi giây. Dữ liệu được gửi đến một trung tâm sự kiện có thể được chuyển đổi và lưu trữ bằng cách sử dụng bất kỳ nhà cung cấp phân tích thời gian thực nào hoặc các bộ điều hợp xử lý hàng loạt/lưu trữ.

### Khám phá Azure Event Hubs

Azure Event Hubs là một dịch vụ truyền dữ liệu gốc trên đám mây có thể truyền hàng triệu sự kiện mỗi giây, với độ trễ thấp, từ bất kỳ nguồn nào đến bất kỳ đích nào. Event Hubs tương thích với Apache Kafka. Nó cho phép bạn chạy các khối lượng công việc Kafka hiện có mà không cần thay đổi mã.

Với Event Hubs, bạn có thể nhập, đệm, lưu trữ và xử lý luồng của mình trong thời gian thực để có được thông tin chi tiết có thể hành động. Event Hubs sử dụng mô hình người tiêu dùng phân vùng. Nó cho phép nhiều ứng dụng xử lý luồng đồng thời và cho phép bạn kiểm soát tốc độ xử lý. Event Hubs cũng tích hợp với Azure Functions cho các kiến trúc không máy chủ.

Một hệ sinh thái rộng lớn có sẵn cho giao thức AMQP 1.0 tiêu chuẩn công nghiệp. Các SDK có sẵn trong các ngôn ngữ như .NET, Java, Python và JavaScript, vì vậy bạn có thể bắt đầu xử lý luồng của mình từ Event Hubs. Tất cả các ngôn ngữ máy khách được hỗ trợ đều cung cấp tích hợp cấp thấp.

#### Các khả năng chính

Tìm hiểu về các khả năng chính của Azure Event Hubs trong các phần sau.

##### Apache Kafka trên Azure Event Hubs

Event Hubs là một công cụ truyền sự kiện đa giao thức hỗ trợ nguyên bản các giao thức Advanced Message Queuing Protocol (AMQP), Apache Kafka và HTTPS. Vì nó hỗ trợ Apache Kafka, bạn có thể đưa các khối lượng công việc Kafka đến Event Hubs mà không cần thay đổi mã. Bạn không cần phải thiết lập, cấu hình hoặc quản lý các cụm Kafka của riêng bạn hoặc sử dụng một dịch vụ Kafka dưới dạng dịch vụ không phải gốc của Azure.

##### Đăng ký lược đồ trong Event Hubs

Azure Schema Registry trong Event Hubs cung cấp một kho lưu trữ tập trung để quản lý các lược đồ của các ứng dụng truyền sự kiện. Schema Registry miễn phí với mỗi không gian tên Event Hubs. Nó tích hợp với các ứng dụng Kafka của bạn hoặc các ứng dụng dựa trên SDK của Event Hubs.

##### Xử lý sự kiện truyền trực tuyến trong thời gian thực với Stream Analytics

Event Hubs tích hợp với Azure Stream Analytics để cho phép xử lý luồng thời gian thực. Với trình chỉnh sửa không mã tích hợp sẵn, bạn có thể phát triển một công việc Stream Analytics bằng cách sử dụng chức năng kéo và thả, mà không cần viết bất kỳ mã nào.

Ngoài ra, các nhà phát triển có thể sử dụng ngôn ngữ truy vấn Stream Analytics dựa trên SQL để thực hiện xử lý luồng thời gian thực và tận dụng một loạt các chức năng để phân tích dữ liệu luồng.

#### Các khái niệm chính

Event Hubs chứa các thành phần chính sau:

- **Các ứng dụng sản xuất**: Các ứng dụng này có thể nhập dữ liệu vào một event hub bằng cách sử dụng các SDK của Event Hubs hoặc bất kỳ máy khách Kafka producer nào.
- **Không gian tên**: Vùng chứa quản lý cho một hoặc nhiều event hub hoặc Kafka topic. Các tác vụ quản lý như phân bổ dung lượng luồng, cấu hình bảo mật mạng và bật khôi phục địa lý-thảm họa được xử lý ở cấp độ không gian tên.
- **Event Hubs/Kafka topic**: Trong Event Hubs, bạn có thể tổ chức các sự kiện thành một event hub hoặc một Kafka topic. Nó là một nhật ký phân tán chỉ thêm vào, có thể bao gồm một hoặc nhiều phân vùng.
- **Các phân vùng**: Chúng được sử dụng để mở rộng quy mô một event hub. Chúng giống như các làn đường trên một đường cao tốc. Nếu bạn cần thông lượng truyền dữ liệu nhiều hơn, bạn có thể thêm nhiều phân vùng hơn.
- **Các ứng dụng tiêu dùng**: Các ứng dụng này có thể tiêu thụ dữ liệu bằng cách tìm kiếm trong nhật ký sự kiện và duy trì offset của người tiêu dùng. Các người tiêu dùng có thể là máy khách Kafka consumer hoặc máy khách SDK của Event Hubs.
- **Nhóm người tiêu dùng**: Nhóm logic của các phiên bản người tiêu dùng này đọc dữ liệu từ một event hub hoặc Kafka topic. Nó cho phép nhiều người tiêu dùng đọc cùng một dữ liệu truyền trực tuyến trong một event hub một cách độc lập theo tốc độ của riêng họ và với các offset của riêng họ.

### Khám phá Event Hubs Capture

Azure Event Hubs cho phép bạn tự động thu thập dữ liệu luồng trong Event Hubs vào một tài khoản Azure Blob storage hoặc Azure Data Lake Storage mà bạn chọn, với sự linh hoạt bổ sung trong việc chỉ định một khoảng thời gian hoặc kích thước. Thiết lập Capture rất nhanh, không có chi phí quản trị để chạy nó, và nó tự động thay đổi quy mô với các đơn vị thông lượng của Event Hubs ở bậc tiêu chuẩn hoặc các đơn vị xử lý ở bậc cao cấp.

![Image showing capturing of Event Hubs data into Azure Storage or Azure Data Lake Storage](https://learn.microsoft.com/en-us/training/wwl-azure/azure-event-hubs/media/event-hubs-capture.png)

Event Hubs Capture cho phép bạn xử lý các đường ống thời gian thực và dựa trên hàng loạt trên cùng một luồng. Điều này có nghĩa là bạn có thể xây dựng các giải pháp phát triển theo nhu cầu của bạn theo thời gian.

#### Cách thức hoạt động của Event Hubs Capture

Event Hubs là một bộ đệm bền vững theo thời gian cho việc nhập dữ liệu đo lường từ xa, tương tự như một nhật ký phân tán. Chìa khóa để mở rộng quy mô trong Event Hubs là mô hình người tiêu dùng phân vùng. Mỗi phân vùng là một phân đoạn dữ liệu độc lập và được tiêu thụ độc lập. Theo thời gian, dữ liệu này cũ đi, dựa trên thời gian lưu giữ có thể cấu hình. Kết quả là, một event hub nhất định không bao giờ "quá đầy".

Event Hubs Capture cho phép bạn chỉ định tài khoản Azure Blob storage và container của riêng bạn, hoặc tài khoản Azure Data Lake Store, được sử dụng để lưu trữ dữ liệu đã thu thập. Các tài khoản này có thể ở cùng khu vực với event hub của bạn hoặc ở một khu vực khác, tăng thêm tính linh hoạt của tính năng Event Hubs Capture.

Dữ liệu đã thu thập được ghi ở định dạng Apache Avro: một định dạng nhị phân nhỏ gọn, nhanh chóng, cung cấp các cấu trúc dữ liệu phong phú với lược đồ nội tuyến. Định dạng này được sử dụng rộng rãi trong hệ sinh thái Hadoop, Stream Analytics và Azure Data Factory. Thông tin thêm về cách làm việc với Avro có sẵn sau trong bài viết này.

#### Cửa sổ thu thập

Event Hubs Capture cho phép bạn thiết lập một cửa sổ để kiểm soát việc thu thập. Cửa sổ này là một cấu hình kích thước và thời gian tối thiểu với một "chính sách ưu tiên cái đầu tiên", nghĩa là trình kích hoạt đầu tiên gặp phải sẽ gây ra một hoạt động thu thập. Mỗi phân vùng thu thập độc lập và ghi một block blob hoàn chỉnh tại thời điểm thu thập, được đặt tên theo thời gian mà khoảng thời gian thu thập được gặp phải. Quy ước đặt tên lưu trữ như sau:

```txt
{Namespace}/{EventHub}/{PartitionId}/{Year}/{Month}/{Day}/{Hour}/{Minute}/{Second}
```

Lưu ý các giá trị ngày được đệm bằng số không; một ví dụ tên tệp có thể là:

```txt
https://mystorageaccount.blob.core.windows.net/mycontainer/mynamespace/myeventhub/0/2017/12/08/03/03/17.avro
```

#### Mở rộng quy mô sang các đơn vị thông lượng

Lưu lượng Event Hubs được kiểm soát bởi các đơn vị thông lượng. Một đơn vị thông lượng duy nhất cho phép 1 MB mỗi giây hoặc 1000 sự kiện mỗi giây đầu vào và gấp đôi lượng đó đầu ra. Event Hubs tiêu chuẩn có thể được cấu hình với 1-20 đơn vị thông lượng, và bạn có thể mua thêm với yêu cầu hỗ trợ tăng hạn ngạch. Việc sử dụng vượt quá các đơn vị thông lượng đã mua của bạn sẽ bị điều tiết. Event Hubs Capture sao chép dữ liệu trực tiếp từ bộ nhớ Event Hubs nội bộ, bỏ qua hạn ngạch đầu ra của đơn vị thông lượng và tiết kiệm đầu ra của bạn cho các trình đọc xử lý khác, chẳng hạn như Stream Analytics hoặc Spark.

Sau khi được cấu hình, Event Hubs Capture chạy tự động khi bạn gửi sự kiện đầu tiên của mình và tiếp tục chạy. Để giúp cho việc xử lý hạ nguồn của bạn dễ dàng biết rằng quá trình đang hoạt động, Event Hubs ghi các tệp trống khi không có dữ liệu. Quá trình này cung cấp một nhịp điệu và điểm đánh dấu có thể dự đoán được có thể cung cấp cho các bộ xử lý hàng loạt của bạn.

### Mở rộng quy mô ứng dụng xử lý của bạn

Để mở rộng quy mô ứng dụng xử lý sự kiện của bạn, bạn có thể chạy nhiều phiên bản của ứng dụng và để chúng tự cân bằng tải. Trong các phiên bản cũ hơn, **EventProcessorHost** cho phép bạn cân bằng tải giữa nhiều phiên bản chương trình của mình và điểm kiểm tra các sự kiện khi nhận. Trong các phiên bản mới hơn (từ 5.0 trở đi), **EventProcessorClient** (.NET và Java), hoặc **EventHubConsumerClient** (Python và JavaScript) cho phép bạn làm điều tương tự.

:information_source: Chìa khóa để mở rộng quy mô cho Event Hubs là ý tưởng về người tiêu dùng phân vùng. Ngược lại với mẫu người tiêu dùng cạnh tranh, mẫu người tiêu dùng phân vùng cho phép quy mô lớn bằng cách loại bỏ nút cổ chai tranh chấp và tạo điều kiện cho sự song song hóa từ đầu đến cuối.

#### Kịch bản ví dụ

Là một kịch bản ví dụ, hãy xem xét một công ty bảo mật nhà theo dõi 100.000 ngôi nhà. Mỗi phút, nó nhận dữ liệu từ các cảm biến khác nhau như máy dò chuyển động, cảm biến mở cửa/cửa sổ, máy dò vỡ kính, v.v., được cài đặt trong mỗi ngôi nhà. Công ty cung cấp một trang web cho cư dân để theo dõi hoạt động của nhà họ trong thời gian gần thực.

Mỗi cảm biến đẩy dữ liệu đến một event hub. Event hub được cấu hình với 16 phân vùng. Ở phía người tiêu dùng, bạn cần một cơ chế có thể đọc các sự kiện này, hợp nhất chúng và đổ tổng hợp vào một blob lưu trữ, sau đó được chiếu lên một trang web thân thiện với người dùng.

Khi thiết kế người tiêu dùng trong một môi trường phân tán, kịch bản phải xử lý các yêu cầu sau:

- **Khả năng mở rộng**: Tạo nhiều người tiêu dùng, với mỗi người tiêu dùng chịu trách nhiệm đọc từ một vài phân vùng Event Hubs.
- **Cân bằng tải**: Tăng hoặc giảm người tiêu dùng một cách linh hoạt. Ví dụ, khi một loại cảm biến mới (ví dụ, máy dò carbon monoxide) được thêm vào mỗi nhà, số lượng sự kiện tăng lên. Trong trường hợp đó, người vận hành (con người) tăng số lượng phiên bản người tiêu dùng. Sau đó, nhóm người tiêu dùng có thể cân bằng lại số lượng phân vùng họ sở hữu, để chia sẻ tải với những người tiêu dùng mới được thêm vào.
- **Tiếp tục liền mạch khi thất bại**: Nếu một người tiêu dùng (**người tiêu dùng A**) bị lỗi (ví dụ, máy ảo lưu trữ người tiêu dùng đột ngột gặp sự cố), thì những người tiêu dùng khác có thể tiếp nhận các phân vùng thuộc sở hữu của **người tiêu dùng A** và tiếp tục. Ngoài ra, điểm tiếp tục, được gọi là _checkpoint_ hoặc _offset_, phải ở đúng điểm mà **người tiêu dùng A** bị lỗi, hoặc hơi trước đó.
- **Tiêu thụ sự kiện**: Trong khi ba điểm trước đó đề cập đến việc quản lý người tiêu dùng, phải có mã để tiêu thụ các sự kiện và làm điều gì đó hữu ích với nó. Ví dụ, tổng hợp nó và tải nó lên bộ nhớ blob.

#### Bộ xử lý sự kiện hoặc máy khách người tiêu dùng

Bạn không cần phải xây dựng giải pháp của riêng mình để đáp ứng các yêu cầu này. Các SDK của Azure Event Hubs cung cấp chức năng này. Trong các SDK .NET hoặc Java, bạn sử dụng một máy khách bộ xử lý sự kiện (`EventProcessorClient`), và trong các SDK Python và JavaScript, bạn sử dụng `EventHubConsumerClient`.

Đối với hầu hết các kịch bản sản xuất, chúng tôi khuyên bạn nên sử dụng máy khách bộ xử lý sự kiện để đọc và xử lý các sự kiện. Các máy khách bộ xử lý sự kiện có thể hợp tác trong ngữ cảnh của một nhóm người tiêu dùng cho một event hub nhất định. Các máy khách sẽ tự động quản lý việc phân phối và cân bằng công việc khi các phiên bản trở nên có sẵn hoặc không có sẵn cho nhóm.

#### Theo dõi quyền sở hữu phân vùng

Một phiên bản bộ xử lý sự kiện thường sở hữu và xử lý các sự kiện từ một hoặc nhiều phân vùng. Quyền sở hữu các phân vùng được phân phối đều giữa tất cả các phiên bản bộ xử lý sự kiện đang hoạt động được liên kết với một event hub và sự kết hợp nhóm người tiêu dùng.

Mỗi bộ xử lý sự kiện được cấp một định danh duy nhất và tuyên bố quyền sở hữu các phân vùng bằng cách thêm hoặc cập nhật một mục trong một kho điểm kiểm tra. Tất cả các phiên bản bộ xử lý sự kiện giao tiếp với kho này định kỳ để cập nhật trạng thái xử lý của riêng nó và để tìm hiểu về các phiên bản đang hoạt động khác. Dữ liệu này sau đó được sử dụng để cân bằng tải giữa các bộ xử lý đang hoạt động.

#### Nhận tin nhắn

Khi bạn tạo một bộ xử lý sự kiện, bạn chỉ định các hàm xử lý sự kiện và lỗi. Mỗi lần gọi đến hàm xử lý sự kiện cung cấp một sự kiện duy nhất từ một phân vùng cụ thể. Bạn có trách nhiệm xử lý sự kiện này. Nếu bạn muốn đảm bảo người tiêu dùng xử lý mọi thông điệp ít nhất một lần, bạn cần viết mã của riêng bạn với logic thử lại. Nhưng hãy cẩn thận với các thông điệp bị nhiễm độc.

Chúng tôi khuyên bạn nên làm mọi thứ tương đối nhanh. Tức là, làm càng ít xử lý càng tốt. Nếu bạn cần ghi vào bộ nhớ và thực hiện một số định tuyến, tốt hơn là sử dụng hai nhóm người tiêu dùng và có hai bộ xử lý sự kiện.

#### Kiểm tra điểm

_Kiểm tra điểm_ là một quá trình mà một bộ xử lý sự kiện đánh dấu hoặc cam kết vị trí của sự kiện được xử lý thành công cuối cùng trong một phân vùng. Việc đánh dấu một điểm kiểm tra thường được thực hiện trong hàm xử lý các sự kiện và xảy ra trên cơ sở từng phân vùng trong một nhóm người tiêu dùng.

Nếu một bộ xử lý sự kiện ngắt kết nối khỏi một phân vùng, một phiên bản khác có thể tiếp tục xử lý phân vùng tại điểm kiểm tra đã được cam kết trước đó bởi bộ xử lý cuối cùng của phân vùng đó trong nhóm người tiêu dùng đó. Khi bộ xử lý kết nối, nó chuyển offset đến event hub để chỉ định vị trí bắt đầu đọc. Bằng cách này, bạn có thể sử dụng điểm kiểm tra để cả hai đều đánh dấu các sự kiện là "hoàn thành" bởi các ứng dụng hạ nguồn và để cung cấp khả năng phục hồi khi một bộ xử lý sự kiện bị lỗi. Có thể quay lại dữ liệu cũ hơn bằng cách chỉ định một offset thấp hơn từ quá trình kiểm tra điểm này.

#### An toàn luồng và các phiên bản bộ xử lý

Theo mặc định, hàm xử lý các sự kiện được gọi tuần tự cho một phân vùng nhất định. Các sự kiện tiếp theo và các lệnh gọi đến hàm này từ cùng một phân vùng được xếp hàng chờ xử lý ở hậu trường khi luồng sự kiện tiếp tục chạy trong nền trên các luồng khác. Các sự kiện từ các phân vùng khác nhau có thể được xử lý đồng thời và bất kỳ trạng thái chia sẻ nào được truy cập trên các phân vùng phải được đồng bộ hóa.

### Kiểm soát quyền truy cập vào các sự kiện

Azure Event Hubs hỗ trợ cả Microsoft Entra ID và shared access signatures (SAS) để xử lý cả xác thực và ủy quyền. Azure cung cấp các vai trò tích hợp sẵn của Azure sau đây để ủy quyền truy cập vào dữ liệu Event Hubs bằng Microsoft Entra ID và OAuth:

- [Chủ sở hữu dữ liệu Azure Event Hubs](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#azure-event-hubs-data-owner): Sử dụng vai trò này để cấp _toàn quyền truy cập_ vào các tài nguyên Event Hubs.
- [Người gửi dữ liệu Azure Event Hubs](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#azure-event-hubs-data-sender): Sử dụng vai trò này để cấp _quyền gửi_ vào các tài nguyên Event Hubs.
- [Người nhận dữ liệu Azure Event Hubs](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#azure-event-hubs-data-receiver): Sử dụng vai trò này để cấp _quyền nhận_ vào các tài nguyên Event Hubs.

#### Ủy quyền truy cập bằng danh tính được quản lý

Để ủy quyền một yêu cầu đến dịch vụ Event Hubs từ một danh tính được quản lý trong ứng dụng của bạn, bạn cần cấu hình cài đặt kiểm soát truy cập dựa trên vai trò của Azure cho danh tính được quản lý đó. Azure Event Hubs định nghĩa các vai trò Azure bao gồm các quyền để gửi và đọc từ Event Hubs. Khi vai trò Azure được gán cho một danh tính được quản lý, danh tính được quản lý được cấp quyền truy cập vào dữ liệu Event Hubs ở phạm vi thích hợp.

#### Ủy quyền truy cập bằng Nền tảng Định danh của Microsoft

Một lợi thế chính của việc sử dụng Microsoft Entra ID với Event Hubs là thông tin xác thực của bạn không còn cần phải được lưu trữ trong mã của bạn. Thay vào đó, bạn có thể yêu cầu một mã thông báo truy cập OAuth 2.0 từ nền tảng định danh của Microsoft. Microsoft Entra xác thực hiệu trưởng bảo mật (một người dùng, một nhóm hoặc hiệu trưởng dịch vụ) đang chạy ứng dụng. Nếu xác thực thành công, Microsoft Entra ID trả về mã thông báo truy cập cho ứng dụng, và ứng dụng sau đó có thể sử dụng mã thông báo truy cập để ủy quyền các yêu cầu đến Azure Event Hubs.

#### Ủy quyền truy cập cho các nhà xuất bản Event Hubs bằng shared access signatures

Một nhà xuất bản sự kiện định nghĩa một điểm cuối ảo cho một Event Hubs. Nhà xuất bản chỉ có thể được sử dụng để gửi thông điệp đến một event hub chứ không phải nhận thông điệp. Thông thường, một event hub sử dụng một nhà xuất bản cho mỗi máy khách. Tất cả các thông điệp được gửi đến bất kỳ nhà xuất bản nào của một event hub đều được xếp hàng trong event hub đó. Các nhà xuất bản cho phép kiểm soát truy cập chi tiết.

Mỗi máy khách Event Hubs được gán một mã thông báo duy nhất được tải lên máy khách. Một máy khách giữ một mã thông báo chỉ có thể gửi đến một nhà xuất bản, và không nhà xuất bản nào khác. Nếu nhiều máy khách chia sẻ cùng một mã thông báo, thì mỗi máy khách sẽ chia sẻ nhà xuất bản.

Tất cả các mã thông báo đều được gán bằng các khóa shared access signature. Thông thường, tất cả các mã thông báo đều được ký bằng cùng một khóa. Các máy khách không biết về khóa, điều này ngăn chặn các máy khách tạo ra mã thông báo. Các máy khách hoạt động trên cùng các mã thông báo cho đến khi chúng hết hạn.

#### Ủy quyền truy cập cho người tiêu dùng Event Hubs bằng shared access signatures

Để xác thực các ứng dụng back-end tiêu thụ dữ liệu được tạo bởi các nhà sản xuất Event Hubs, xác thực mã thông báo Event Hubs yêu cầu các máy khách của nó phải có quyền **quản lý** hoặc quyền **nghe** được gán cho không gian tên Event Hubs của nó hoặc phiên bản event hub hoặc chủ đề. Dữ liệu được tiêu thụ từ Event Hubs bằng cách sử dụng các nhóm người tiêu dùng. Trong khi chính sách SAS cung cấp cho bạn phạm vi chi tiết, phạm vi này chỉ được định nghĩa ở cấp độ thực thể chứ không phải ở cấp độ người tiêu dùng. Điều đó có nghĩa là các đặc quyền được định nghĩa ở cấp độ không gian tên hoặc cấp độ phiên bản event hub hoặc chủ đề là dành cho các nhóm người tiêu dùng của thực thể đó.

### Thực hiện các hoạt động phổ biến với thư viện máy khách Event Hubs

Đơn vị này chứa các ví dụ về các hoạt động phổ biến bạn có thể thực hiện với thư viện máy khách Event Hubs (`Azure.Messaging.EventHubs`) để tương tác với một Event Hubs.

#### Kiểm tra Event Hubs

Nhiều hoạt động của Event Hubs diễn ra trong phạm vi một phân vùng cụ thể. Vì Event Hubs sở hữu các phân vùng, tên của chúng được gán tại thời điểm tạo. Để hiểu các phân vùng nào có sẵn, bạn truy vấn Event Hubs bằng một trong các máy khách Event Hubs. Để minh họa, `EventHubProducerClient` được trình bày trong các ví dụ này, nhưng khái niệm và hình thức là phổ biến trên các máy khách.

```csharp
var connectionString = "<< CONNECTION STRING FOR THE EVENT HUBS NAMESPACE >>";
var eventHubName = "<< NAME OF THE EVENT HUB >>";

await using (var producer = new EventHubProducerClient(connectionString, eventHubName))
{
    string[] partitionIds = await producer.GetPartitionIdsAsync();
}
```

#### Xuất bản các sự kiện lên Event Hubs

Để xuất bản các sự kiện, bạn cần tạo một `EventHubProducerClient`. Các nhà sản xuất xuất bản các sự kiện theo lô và có thể yêu cầu một phân vùng cụ thể, hoặc cho phép dịch vụ Event Hubs quyết định phân vùng nào các sự kiện nên được xuất bản. Chúng tôi khuyến nghị sử dụng định tuyến tự động khi việc xuất bản các sự kiện cần có tính sẵn sàng cao hoặc khi dữ liệu sự kiện nên được phân phối đều giữa các phân vùng. Ví dụ của chúng tôi tận dụng định tuyến tự động.

```csharp
var connectionString = "<< CONNECTION STRING FOR THE EVENT HUBS NAMESPACE >>";
var eventHubName = "<< NAME OF THE EVENT HUB >>";

await using (var producer = new EventHubProducerClient(connectionString, eventHubName))
{
    using EventDataBatch eventBatch = await producer.CreateBatchAsync();
    eventBatch.TryAdd(new EventData(new BinaryData("First")));
    eventBatch.TryAdd(new EventData(new BinaryData("Second")));

    await producer.SendAsync(eventBatch);
}
```

#### Đọc sự kiện từ một Event Hubs

Để đọc các sự kiện từ một Event Hubs, bạn cần tạo một `EventHubConsumerClient` cho một nhóm người tiêu dùng nhất định. Khi một Event Hubs được tạo, nó cung cấp một nhóm người tiêu dùng mặc định có thể được sử dụng để bắt đầu khám phá Event Hubs. Trong ví dụ của chúng tôi, chúng tôi tập trung vào việc đọc tất cả các sự kiện được xuất bản đến Event Hubs bằng cách sử dụng một bộ lặp.

:information_source: Điều quan trọng cần lưu ý là cách tiếp cận tiêu thụ này nhằm mục đích cải thiện trải nghiệm khám phá thư viện máy khách Event Hubs và tạo mẫu. Khuyến nghị không nên sử dụng nó trong các kịch bản sản xuất. Để sử dụng trong sản xuất, chúng tôi khuyên bạn nên sử dụng **[Event Processor Client](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/eventhub/Azure.Messaging.EventHubs.Processor)**, vì nó cung cấp trải nghiệm mạnh mẽ và hiệu suất hơn.

```csharp
var connectionString = "<< CONNECTION STRING FOR THE EVENT HUBS NAMESPACE >>";
var eventHubName = "<< NAME OF THE EVENT HUB >>";

string consumerGroup = EventHubConsumerClient.DefaultConsumerGroupName;

await using (var consumer = new EventHubConsumerClient(consumerGroup, connectionString, eventHubName))
{
    using var cancellationSource = new CancellationTokenSource();
    cancellationSource.CancelAfter(TimeSpan.FromSeconds(45));

    await foreach (PartitionEvent receivedEvent in consumer.ReadEventsAsync(cancellationSource.Token))
    {
        // At this point, the loop will wait for events to be available in the Event Hub. When an event
        // is available, the loop will iterate with the event that was received. Because we did not
        // specify a maximum wait time, the loop will wait forever unless cancellation is requested using
        // the cancellation token.
    }
}
```

#### Đọc sự kiện từ một phân vùng Event Hubs

Để đọc từ một phân vùng cụ thể, người tiêu dùng cần chỉ định nơi trong luồng sự kiện để bắt đầu nhận sự kiện. Trong ví dụ của chúng tôi, chúng tôi tập trung vào việc đọc tất cả các sự kiện được xuất bản cho phân vùng đầu tiên của Event Hubs.

```csharp
var connectionString = "<< CONNECTION STRING FOR THE EVENT HUBS NAMESPACE >>";
var eventHubName = "<< NAME OF THE EVENT HUB >>";

string consumerGroup = EventHubConsumerClient.DefaultConsumerGroupName;

await using (var consumer = new EventHubConsumerClient(consumerGroup, connectionString, eventHubName))
{
    EventPosition startingPosition = EventPosition.Earliest;
    string partitionId = (await consumer.GetPartitionIdsAsync()).First();

    using var cancellationSource = new CancellationTokenSource();
    cancellationSource.CancelAfter(TimeSpan.FromSeconds(45));

    await foreach (PartitionEvent receivedEvent in consumer.ReadEventsFromPartitionAsync(partitionId, startingPosition, cancellationSource.Token))
    {
        // At this point, the loop will wait for events to be available in the partition. When an event
        // is available, the loop will iterate with the event that was received. Because we did not
        // specify a maximum wait time, the loop will wait forever unless cancellation is requested using
        // the cancellation token.
    }
}
```

#### Xử lý sự kiện bằng cách sử dụng máy khách Event Processor

Đối với hầu hết các kịch bản sản xuất, khuyến nghị là sử dụng `EventProcessorClient` để đọc và xử lý các sự kiện. Vì `EventProcessorClient` có sự phụ thuộc vào các blob Azure Storage để duy trì trạng thái của nó, bạn cần cung cấp một `BlobContainerClient` cho bộ xử lý, đã được cấu hình cho tài khoản lưu trữ và container sẽ được sử dụng.

```csharp
var cancellationSource = new CancellationTokenSource();
cancellationSource.CancelAfter(TimeSpan.FromSeconds(45));

var storageConnectionString = "<< CONNECTION STRING FOR THE STORAGE ACCOUNT >>";
var blobContainerName = "<< NAME OF THE BLOB CONTAINER >>";

var eventHubsConnectionString = "<< CONNECTION STRING FOR THE EVENT HUBS NAMESPACE >>";
var eventHubName = "<< NAME OF THE EVENT HUB >>";
var consumerGroup = "<< NAME OF THE EVENT HUB CONSUMER GROUP >>";

Task processEventHandler(ProcessEventArgs eventArgs) => Task.CompletedTask;
Task processErrorHandler(ProcessErrorEventArgs eventArgs) => Task.CompletedTask;

var storageClient = new BlobContainerClient(storageConnectionString, blobContainerName);
var processor = new EventProcessorClient(storageClient, consumerGroup, eventHubsConnectionString, eventHubName);

processor.ProcessEventAsync += processEventHandler;
processor.ProcessErrorAsync += processErrorHandler;

await processor.StartProcessingAsync();

try
{
    // The processor performs its work in the background; block until cancellation
    // to allow processing to take place.

    await Task.Delay(Timeout.Infinite, cancellationSource.Token);
}
catch (TaskCanceledException)
{
    // This is expected when the delay is canceled.
}

try
{
    await processor.StopProcessingAsync();
}
finally
{
    // To prevent leaks, the handlers should be removed when processing is complete.

    processor.ProcessEventAsync -= processEventHandler;
    processor.ProcessErrorAsync -= processErrorHandler;
}
```