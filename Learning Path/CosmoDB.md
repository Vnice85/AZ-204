# Azure Cosmos DB

## Khám phá Azure Cosmos DB

Azure Cosmos DB là một hệ thống cơ sở dữ liệu phân tán toàn cầu cho phép bạn đọc và ghi dữ liệu từ các bản sao cục bộ của cơ sở dữ liệu của bạn và nó sao chép dữ liệu một cách minh bạch đến tất cả các khu vực được liên kết với tài khoản Cosmos của bạn.

### Xác định các lợi ích chính của Azure Cosmos DB

Azure Cosmos DB là một cơ sở dữ liệu NoSQL được quản lý hoàn toàn được thiết kế để cung cấp độ trễ thấp, khả năng mở rộng đàn hồi của thông lượng, ngữ nghĩa được xác định rõ ràng cho tính nhất quán của dữ liệu và tính sẵn sàng cao.

Bạn có thể định cấu hình cơ sở dữ liệu của mình để được phân phối toàn cầu và có sẵn ở bất kỳ khu vực Azure nào. Để giảm độ trễ, hãy đặt dữ liệu gần nơi người dùng của bạn. Việc chọn các khu vực cần thiết phụ thuộc vào phạm vi tiếp cận toàn cầu của ứng dụng của bạn và nơi người dùng của bạn.

Với Azure Cosmos DB, bạn có thể thêm hoặc xóa các khu vực được liên kết với tài khoản của mình bất cứ lúc nào. Ứng dụng của bạn không cần phải tạm dừng hoặc triển khai lại để thêm hoặc xóa một khu vực.

#### Các lợi ích chính của việc phân phối toàn cầu

Với giao thức sao chép đa chủ mới lạ của mình, mọi khu vực đều hỗ trợ cả ghi và đọc. Khả năng đa chủ cũng cho phép:

- Khả năng mở rộng ghi và đọc đàn hồi không giới hạn.
- Tính sẵn sàng đọc và ghi 99,999% trên toàn thế giới.
- Đảm bảo đọc và ghi được phục vụ trong vòng chưa đầy 10 mili giây ở phân vị thứ 99.

Ứng dụng của bạn có thể thực hiện các thao tác đọc và ghi gần như thời gian thực đối với tất cả các khu vực bạn đã chọn cho cơ sở dữ liệu của mình. Azure Cosmos DB xử lý nội bộ việc sao chép dữ liệu giữa các khu vực với các đảm bảo về mức độ nhất quán của cấp độ bạn đã chọn.

Việc chạy một cơ sở dữ liệu ở nhiều khu vực trên toàn thế giới làm tăng tính khả dụng của một cơ sở dữ liệu. Nếu một khu vực không khả dụng, các khu vực khác sẽ tự động xử lý các yêu cầu của ứng dụng. Azure Cosmos DB cung cấp tính khả dụng đọc và ghi 99,999% cho các cơ sở dữ liệu đa khu vực.

### Khám phá hệ thống phân cấp tài nguyên

Tài khoản Azure Cosmos DB là đơn vị cơ bản của phân phối toàn cầu và tính sẵn sàng cao. Tài khoản Azure Cosmos DB của bạn chứa một tên Hệ thống tên miền (DNS) duy nhất và bạn có thể quản lý một tài khoản bằng cách sử dụng cổng thông tin Azure hoặc Azure CLI, hoặc bằng cách sử dụng các SDK dành riêng cho ngôn ngữ khác nhau. Để phân phối dữ liệu và thông lượng của bạn trên nhiều khu vực Azure, bạn có thể thêm và xóa các khu vực Azure khỏi tài khoản của mình bất cứ lúc nào.

#### Các yếu tố trong một tài khoản Azure Cosmos DB

Một container Azure Cosmos DB là đơn vị cơ bản của khả năng mở rộng. Bạn có thể có gần như không giới hạn thông lượng được cung cấp (RU/s) và dung lượng lưu trữ trên một container. Azure Cosmos DB phân vùng container của bạn một cách minh bạch bằng cách sử dụng khóa phân vùng logic mà bạn chỉ định để mở rộng đàn hồi thông lượng và dung lượng lưu trữ được cung cấp của bạn.

Hiện tại, bạn có thể tạo tối đa 50 tài khoản Azure Cosmos DB trong một đăng ký Azure (có thể tăng lên thông qua yêu cầu hỗ trợ). Sau khi bạn tạo một tài khoản trong đăng ký Azure của mình, bạn có thể quản lý dữ liệu trong tài khoản của mình bằng cách tạo cơ sở dữ liệu, container và các mục.

Hình ảnh sau đây cho thấy hệ thống phân cấp của các thực thể khác nhau trong một tài khoản Azure Cosmos DB:

![Image showing the hierarchy of Azure Cosmos DB entities: Database accounts are at the top, databases are grouped under accounts, and containers are grouped under databases.](https://learn.microsoft.com/en-us/training/wwl-azure/explore-azure-cosmos-db/media/cosmos-entities.png)

#### Các cơ sở dữ liệu Azure Cosmos DB

Bạn có thể tạo một hoặc nhiều cơ sở dữ liệu Azure Cosmos DB trong tài khoản của mình. Một cơ sở dữ liệu tương tự như một không gian tên. Một cơ sở dữ liệu là đơn vị quản lý cho một tập hợp các container Azure Cosmos DB.

#### Các container Azure Cosmos DB

Một container Azure Cosmos DB là nơi dữ liệu được lưu trữ. Không giống như hầu hết các cơ sở dữ liệu quan hệ, mở rộng quy mô với các kích thước lớn hơn của các máy ảo, Azure Cosmos DB mở rộng quy mô ra ngoài.

Dữ liệu được lưu trữ trên một hoặc nhiều máy chủ được gọi là _partitions_. Để tăng số lượng phân vùng, bạn tăng thông lượng, hoặc chúng sẽ tự động phát triển khi dung lượng lưu trữ tăng lên. Mối quan hệ này cung cấp một lượng thông lượng và dung lượng lưu trữ gần như không giới hạn cho một container.

Khi bạn tạo một container, bạn cần cung cấp một khóa phân vùng. Khóa phân vùng là một thuộc tính mà bạn chọn từ các mục của mình để giúp Azure Cosmos DB phân phối dữ liệu một cách hiệu quả trên các phân vùng. Azure Cosmos DB sử dụng giá trị của thuộc tính này để định tuyến dữ liệu đến phân vùng thích hợp để được ghi, cập nhật hoặc xóa. Bạn cũng có thể sử dụng khóa phân vùng trong mệnh đề `WHERE` trong các truy vấn để truy xuất dữ liệu hiệu quả.

Cơ chế lưu trữ cơ bản cho dữ liệu trong Azure Cosmos DB được gọi là _physical partition_. Các phân vùng vật lý có thể có một lượng thông lượng lên đến 10.000 Đơn vị yêu cầu mỗi giây, và chúng có thể lưu trữ đến 50 GB dữ liệu. Azure Cosmos DB trừu tượng hóa khái niệm phân vùng này bằng một phân vùng logic, có thể lưu trữ đến 20 GB dữ liệu.

Khi bạn tạo một container, bạn định cấu hình thông lượng ở một trong các chế độ sau:

- **Thông lượng chuyên dụng**: Thông lượng trên một container được dành riêng cho container đó. Có hai loại thông lượng chuyên dụng: tiêu chuẩn và tự động thay đổi quy mô.
- **Thông lượng được chia sẻ**: Thông lượng được chỉ định ở cấp cơ sở dữ liệu và sau đó được chia sẻ với tối đa 25 container trong cơ sở dữ liệu. Việc chia sẻ thông lượng không bao gồm các container được định cấu hình với thông lượng chuyên dụng của riêng chúng.

#### Các mục Azure Cosmos DB

Tùy thuộc vào API bạn sử dụng, các thực thể dữ liệu riêng lẻ có thể được biểu diễn theo nhiều cách khác nhau:

| Thực thể Azure Cosmos DB | API for NoSQL | API for Cassandra | API for MongoDB | API for Gremlin | API for Table |
| ---------------------- | ------------- | ----------------- | --------------- | --------------- | ------------- |
| Mục Azure Cosmos DB   | Mục          | Hàng               | Tài liệu        | Nút hoặc cạnh    | Mục          |

### Khám phá các cấp độ nhất quán

Azure Cosmos DB tiếp cận tính nhất quán của dữ liệu như một phổ các lựa chọn thay vì hai thái cực. Tính nhất quán mạnh và tính nhất quán cuối cùng nằm ở hai đầu của phổ, nhưng có nhiều lựa chọn về tính nhất quán dọc theo phổ. Các nhà phát triển có thể sử dụng các tùy chọn này để đưa ra các lựa chọn chính xác và các đánh đổi chi tiết liên quan đến tính sẵn sàng cao và hiệu suất.

Azure Cosmos DB cung cấp năm cấp độ được xác định rõ. Từ mạnh nhất đến yếu nhất, các cấp độ là:

- Mạnh
- Độ trễ giới hạn
- Phiên
- Tiền tố nhất quán
- Cuối cùng

Mỗi cấp độ cung cấp các đánh đổi về tính khả dụng và hiệu suất. Hình ảnh sau đây cho thấy các cấp độ nhất quán khác nhau dưới dạng một phổ.

![Image showing data consistency as a spectrum.](https://learn.microsoft.com/en-us/training/wwl-azure/explore-azure-cosmos-db/media/five-consistency-levels.png)

Các cấp độ nhất quán không phụ thuộc vào khu vực và được đảm bảo cho tất cả các hoạt động, bất kể:

- Khu vực nơi các thao tác đọc và ghi được phục vụ
- Số lượng các khu vực được liên kết với tài khoản Azure Cosmos DB của bạn
- Tài khoản của bạn được định cấu hình với một hay nhiều khu vực ghi.

Tính nhất quán của việc đọc áp dụng cho một thao tác đọc duy nhất được giới hạn trong một phạm vi khóa phân vùng hoặc một phân vùng logic.

### Chọn mức độ nhất quán phù hợp

Mỗi mô hình nhất quán có thể được sử dụng cho các kịch bản thực tế cụ thể. Mỗi mô hình cung cấp các đánh đổi về tính khả dụng và hiệu suất chính xác được hỗ trợ bởi các SLA toàn diện. Các cân nhắc đơn giản sau đây giúp bạn đưa ra lựa chọn đúng trong nhiều kịch bản phổ biến.

#### Định cấu hình mức độ nhất quán mặc định

Bạn có thể định cấu hình mức độ nhất quán mặc định trên tài khoản Azure Cosmos DB của mình bất cứ lúc nào. Mức độ nhất quán mặc định được định cấu hình trên tài khoản của bạn áp dụng cho tất cả các cơ sở dữ liệu và container Azure Cosmos DB trong tài khoản đó. Tất cả các thao tác đọc và truy vấn được thực hiện đối với một container hoặc một cơ sở dữ liệu đều sử dụng mức độ nhất quán được chỉ định theo mặc định.

Tính nhất quán của việc đọc áp dụng cho một thao tác đọc duy nhất được giới hạn trong một phân vùng logic. Thao tác đọc có thể được thực hiện bởi một máy khách từ xa hoặc một thủ tục được lưu trữ.

#### Các đảm bảo liên quan đến các cấp độ nhất quán

Azure Cosmos DB đảm bảo rằng 100% các yêu cầu đọc đáp ứng đảm bảo về tính nhất quán cho mức độ nhất quán đã chọn. Các định nghĩa chính xác của năm cấp độ nhất quán trong Azure Cosmos DB sử dụng ngôn ngữ đặc tả TLA+ được cung cấp trong kho GitHub [azure-cosmos-tla](https://github.com/Azure/azure-cosmos-tla).

##### Tính nhất quán mạnh

Tính nhất quán mạnh cung cấp một đảm bảo về tính tuyến tính. Tính tuyến tính đề cập đến việc phục vụ các yêu cầu đồng thời. Các thao tác đọc được đảm bảo trả về phiên bản đã cam kết gần đây nhất của một mục. Một máy khách không bao giờ thấy một bản ghi chưa được cam kết hoặc một phần. Người dùng luôn được đảm bảo đọc được bản ghi đã cam kết mới nhất.

##### Tính nhất quán độ trễ giới hạn

Trong tính nhất quán độ trễ giới hạn, độ trễ của dữ liệu giữa hai khu vực bất kỳ luôn nhỏ hơn một lượng được chỉ định. Lượng này có thể là "K" phiên bản (tức là "cập nhật") của một mục hoặc theo "T" khoảng thời gian, tùy thuộc vào điều kiện nào được đạt đến trước. Nói cách khác, khi bạn chọn độ trễ giới hạn, "độ trễ" tối đa của dữ liệu ở bất kỳ khu vực nào cũng có thể được định cấu hình theo hai cách:

- Số lượng phiên bản (_K_) của mục
- Khoảng thời gian (_T_) mà các thao tác đọc có thể bị trễ so với các thao tác ghi

Độ trễ giới hạn có lợi chủ yếu cho các tài khoản ghi một khu vực có hai hoặc nhiều khu vực. Nếu độ trễ dữ liệu trong một khu vực (được xác định cho mỗi phân vùng vật lý) vượt quá giá trị độ trễ được định cấu hình, các thao tác ghi cho phân vùng đó sẽ bị điều tiết cho đến khi độ trễ trở lại trong giới hạn trên được định cấu hình.

Đối với một tài khoản một khu vực, Độ trễ giới hạn cung cấp các đảm bảo về tính nhất quán của việc ghi giống như Tính nhất quán phiên và Tính nhất quán cuối cùng. Với Độ trễ giới hạn, dữ liệu được sao chép đến một đa số cục bộ (ba bản sao trong một bộ bốn bản sao) trong khu vực duy nhất.

##### Tính nhất quán của phiên

Trong tính nhất quán của phiên, trong một phiên máy khách duy nhất, các thao tác đọc được đảm bảo tuân thủ các đảm bảo đọc-ghi-của-bạn và ghi-theo-đọc. Đảm bảo này giả định một phiên "người ghi" duy nhất hoặc chia sẻ mã thông báo phiên cho nhiều người ghi.

Giống như tất cả các cấp độ nhất quán yếu hơn Strong, các thao tác ghi được sao chép đến tối thiểu ba bản sao (trong một bộ bốn bản sao) ở khu vực cục bộ, với việc sao chép không đồng bộ đến tất cả các khu vực khác.

##### Tính nhất quán tiền tố

Trong tiền tố nhất quán, các bản cập nhật được thực hiện dưới dạng các bản ghi tài liệu đơn lẻ sẽ thấy tính nhất quán cuối cùng. Các bản cập nhật được thực hiện dưới dạng một lô trong một giao dịch, được trả về nhất quán với giao dịch mà chúng đã được cam kết. Các hoạt động ghi trong một giao dịch của nhiều tài liệu luôn được hiển thị cùng nhau.

Giả sử hai hoạt động ghi được thực hiện trên các tài liệu Doc1 và Doc2, trong các giao dịch T1 và T2. Khi máy khách thực hiện một thao tác đọc ở bất kỳ bản sao nào, người dùng sẽ thấy "Doc1 v1 và Doc2 v1" hoặc " Doc1 v2 và Doc2 v2", nhưng không bao giờ thấy "Doc1 v1 và Doc2 v2" hoặc "Doc1 v2 và Doc1 v1" cho cùng một thao tác đọc hoặc truy vấn.

##### Tính nhất quán cuối cùng

Trong tính nhất quán cuối cùng, không có đảm bảo về thứ tự cho các thao tác đọc. Trong trường hợp không có các thao tác ghi nào khác, các bản sao cuối cùng sẽ hội tụ.

Tính nhất quán cuối cùng là dạng nhất quán yếu nhất vì một máy khách có thể đọc các giá trị cũ hơn những giá trị mà nó đã đọc trước đó. Tính nhất quán cuối cùng là lý tưởng khi ứng dụng không yêu cầu bất kỳ đảm bảo nào về thứ tự. Các ví dụ bao gồm số lượng Retweet, Lượt thích hoặc các bình luận không theo luồng.

### Khám phá các API được hỗ trợ

Azure Cosmos DB cung cấp nhiều API cơ sở dữ liệu, bao gồm NoSQL, MongoDB, PostgreSQL, Cassandra, Gremlin và Table. Bằng cách sử dụng các API này, bạn có thể mô hình hóa dữ liệu thế giới thực bằng cách sử dụng các mô hình dữ liệu tài liệu, khóa-giá trị, đồ thị và họ cột. Các API này cho phép các ứng dụng của bạn coi Azure Cosmos DB như thể nó là các công nghệ cơ sở dữ liệu khác, mà không có chi phí quản lý và các phương pháp mở rộng quy mô. Azure Cosmos DB giúp bạn sử dụng các hệ sinh thái, công cụ và kỹ năng bạn đã có để mô hình hóa và truy vấn dữ liệu với các API khác nhau của nó.

Tất cả các API đều cung cấp khả năng mở rộng quy mô tự động của dung lượng lưu trữ và thông lượng, tính linh hoạt và các đảm bảo về hiệu suất. Không có API nào là tốt nhất, và bạn có thể chọn bất kỳ API nào để xây dựng ứng dụng của mình

#### Những cân nhắc khi chọn một API

API for NoSQL là API gốc của Azure Cosmos DB.

API for MongoDB, PostgreSQL, Cassandra, Gremlin, và Table triển khai giao thức dây của các công cụ cơ sở dữ liệu mã nguồn mở. Các API này phù hợp nhất nếu các điều kiện sau là đúng:

- Nếu bạn có các ứng dụng MongoDB, PostgreSQL, Cassandra hoặc Gremlin hiện có
- Nếu bạn không muốn viết lại toàn bộ tầng truy cập dữ liệu của mình
- Nếu bạn muốn sử dụng hệ sinh thái nhà phát triển mã nguồn mở, các trình điều khiển máy khách, chuyên môn và tài nguyên cho cơ sở dữ liệu của bạn

#### API for NoSQL

Azure Cosmos DB API for NoSQL lưu trữ dữ liệu ở định dạng tài liệu. Nó cung cấp trải nghiệm từ đầu đến cuối tốt nhất vì chúng tôi có toàn quyền kiểm soát giao diện, dịch vụ và các thư viện SDK máy khách. Bất kỳ tính năng mới nào được tung ra cho Azure Cosmos DB đều có sẵn đầu tiên trên các tài khoản API for NoSQL. Các tài khoản NoSQL cung cấp hỗ trợ truy vấn các mục bằng cú pháp Ngôn ngữ truy vấn có cấu trúc (SQL).

#### API for MongoDB

Azure Cosmos DB API for MongoDB lưu trữ dữ liệu trong một cấu trúc tài liệu, thông qua định dạng BSON. Nó tương thích với giao thức dây của MongoDB; tuy nhiên, nó không sử dụng bất kỳ mã nào liên quan đến MongoDB gốc. API for MongoDB là một lựa chọn tuyệt vời nếu bạn muốn sử dụng hệ sinh thái và các kỹ năng MongoDB rộng lớn hơn, mà không ảnh hưởng đến việc sử dụng các tính năng của Azure Cosmos DB.

#### API for PostgreSQL

Azure Cosmos DB for PostgreSQL là một dịch vụ được quản lý để chạy PostgreSQL ở mọi quy mô, với siêu năng lực [Citus mã nguồn mở](https://github.com/citusdata/citus) của các bảng phân tán. Nó lưu trữ dữ liệu trên một nút duy nhất, hoặc phân tán trong một cấu hình đa nút.

#### API for Apache Cassandra

Azure Cosmos DB API for Cassandra lưu trữ dữ liệu trong lược đồ hướng cột. Apache Cassandra cung cấp một phương pháp tiếp cận có khả năng mở rộng theo chiều ngang, phân tán cao để lưu trữ một lượng lớn dữ liệu trong khi cung cấp một phương pháp tiếp cận linh hoạt cho một lược đồ hướng cột. API for Cassandra trong Azure Cosmos DB phù hợp với triết lý này để tiếp cận các cơ sở dữ liệu NoSQL phân tán. API for Cassandra này tương thích với giao thức dây với Apache Cassandra gốc.

#### API for Apache Gremlin

Azure Cosmos DB API for Gremlin cho phép người dùng thực hiện các truy vấn đồ thị và lưu trữ dữ liệu dưới dạng các cạnh và đỉnh.

Sử dụng API for Gremlin cho các kịch bản:

- Liên quan đến dữ liệu động
- Liên quan đến dữ liệu có các mối quan hệ phức tạp
- Liên quan đến dữ liệu quá phức tạp để có thể mô hình hóa bằng các cơ sở dữ liệu quan hệ
- Nếu bạn muốn sử dụng hệ sinh thái và các kỹ năng Gremlin hiện có

#### API for Table

Azure Cosmos DB API for Table lưu trữ dữ liệu ở định dạng khóa/giá trị. Nếu bạn hiện đang sử dụng Azure Table storage, bạn có thể thấy một số hạn chế về độ trễ, khả năng mở rộng, thông lượng, phân phối toàn cầu, quản lý chỉ mục, hiệu suất truy vấn thấp. API for Table khắc phục những hạn chế này và khuyến nghị là di chuyển ứng dụng của bạn nếu bạn muốn sử dụng các lợi ích của Azure Cosmos DB. API for Table chỉ hỗ trợ các kịch bản OLTP.

### Khám phá các đơn vị yêu cầu

Với Azure Cosmos DB, bạn trả tiền cho thông lượng bạn cung cấp và dung lượng lưu trữ bạn tiêu thụ hàng giờ. Thông lượng phải được cung cấp để đảm bảo rằng có đủ tài nguyên hệ thống cho cơ sở dữ liệu Azure Cosmos của bạn luôn luôn.

Chi phí của tất cả các hoạt động cơ sở dữ liệu được chuẩn hóa trong Azure Cosmos DB và được thể hiện bằng _request units_ (hoặc RU, viết tắt). Một đơn vị yêu cầu đại diện cho các tài nguyên hệ thống như CPU, IOPS và bộ nhớ cần thiết để thực hiện các hoạt động cơ sở dữ liệu được hỗ trợ bởi Azure Cosmos DB.

Chi phí để thực hiện một lần đọc điểm, là tìm nạp một mục duy nhất theo ID và giá trị khóa phân vùng của nó, cho một mục 1 KB là 1RU. Tất cả các hoạt động cơ sở dữ liệu khác đều được gán một chi phí tương tự bằng cách sử dụng RU. Bất kể bạn sử dụng API nào để tương tác với container Azure Cosmos của mình, chi phí đều được đo bằng RU. Cho dù hoạt động cơ sở dữ liệu là ghi, đọc điểm hay truy vấn, chi phí đều được đo bằng RU.

Hình ảnh sau đây cho thấy ý tưởng cấp cao về RU:

![Image showing how database operations consume request units.](https://learn.microsoft.com/en-us/training/wwl-azure/explore-azure-cosmos-db/media/request-units.png)

Loại tài khoản Azure Cosmos DB bạn đang sử dụng sẽ xác định cách tính phí các RU đã tiêu thụ. Có ba chế độ mà bạn có thể tạo một tài khoản:

- **Chế độ thông lượng được cung cấp**: Ở chế độ này, bạn cung cấp số lượng RU cho ứng dụng của mình trên cơ sở mỗi giây theo gia số 100 RU mỗi giây. Để thay đổi quy mô thông lượng được cung cấp cho ứng dụng của bạn, bạn có thể tăng hoặc giảm số lượng RU bất cứ lúc nào theo gia số hoặc giảm dần 100 RU. Bạn có thể thực hiện các thay đổi của mình theo chương trình hoặc bằng cách sử dụng cổng thông tin Azure. Bạn có thể cung cấp thông lượng ở cấp độ chi tiết của container và cơ sở dữ liệu.
- **Chế độ không máy chủ**: Ở chế độ này, bạn không phải cung cấp bất kỳ thông lượng nào khi tạo tài nguyên trong tài khoản Azure Cosmos DB của mình. Vào cuối kỳ thanh toán của bạn, bạn sẽ bị tính phí cho số lượng đơn vị yêu cầu được tiêu thụ bởi các hoạt động cơ sở dữ liệu của bạn.
- **Chế độ tự động thay đổi quy mô**: Ở chế độ này, bạn có thể tự động và ngay lập tức thay đổi quy mô thông lượng (RU/s) của cơ sở dữ liệu hoặc container của mình dựa trên việc sử dụng của nó. Hoạt động thay đổi quy mô này không ảnh hưởng đến tính khả dụng, độ trễ, thông lượng hoặc hiệu suất của khối lượng công việc. Chế độ này rất phù hợp cho các khối lượng công việc quan trọng có các mẫu lưu lượng truy cập thay đổi hoặc không thể đoán trước, và yêu cầu các SLA về hiệu suất và quy mô cao.

## Làm việc với Azure Cosmos DB

### Khám phá Microsoft .NET SDK v3 cho Azure Cosmos DB

**Đơn vị** này tập trung vào Azure Cosmos DB .NET SDK v3 cho API for NoSQL. (Gói NuGet **Microsoft.Azure.Cosmos**.) Nếu bạn quen thuộc với phiên bản trước của .NET SDK, bạn có thể quen thuộc với các thuật ngữ bộ sưu tập và tài liệu.

Kho lưu trữ GitHub [azure-cosmos-dotnet-v3](https://github.com/Azure/azure-cosmos-dotnet-v3/tree/master/Microsoft.Azure.Cosmos.Samples/Usage) bao gồm các giải pháp mẫu .NET mới nhất. Bạn sử dụng các giải pháp này để thực hiện các thao tác CRUD (tạo, đọc, cập nhật và xóa) và các thao tác phổ biến khác trên các tài nguyên Azure Cosmos DB.

Bởi vì Azure Cosmos DB hỗ trợ nhiều mô hình API, phiên bản 3 của .NET SDK sử dụng các thuật ngữ chung là _container_ và _item_. Một _**container**_ có thể là một bộ sưu tập, đồ thị hoặc bảng. Một _**item**_ có thể là một tài liệu, cạnh/đỉnh hoặc hàng, và là nội dung bên trong một container.

Sau đây là các ví dụ cho thấy một số hoạt động chính mà bạn nên quen thuộc. Để biết thêm các ví dụ, vui lòng truy cập liên kết GitHub được hiển thị trước đó. Các ví dụ dưới đây đều sử dụng phiên bản không đồng bộ của các phương thức.

#### CosmosClient

Tạo một `CosmosClient` mới với một chuỗi kết nối. `CosmosClient` là an toàn cho luồng. Khuyến nghị là duy trì một phiên bản duy nhất của `CosmosClient` cho mỗi vòng đời của ứng dụng cho phép quản lý kết nối và hiệu suất hiệu quả.

```csharp
CosmosClient client = new CosmosClient(endpoint, key);
```

#### Các ví dụ về cơ sở dữ liệu

##### Tạo một cơ sở dữ liệu

Phương thức `CosmosClient.CreateDatabaseAsync` sẽ ném ra một ngoại lệ nếu một cơ sở dữ liệu có cùng tên đã tồn tại.

```csharp
// New instance of Database class referencing the server-side database
Database database1 = await client.CreateDatabaseAsync(
    id: "adventureworks-1"
);
```

`CosmosClient.CreateDatabaseIfNotExistsAsync` kiểm tra xem một cơ sở dữ liệu có tồn tại hay không, và nếu không, nó sẽ tạo ra nó. Chỉ có `id` của cơ sở dữ liệu được sử dụng để xác minh xem có một cơ sở dữ liệu hiện có hay không.

```csharp
// New instance of Database class referencing the server-side database
Database database2 = await client.CreateDatabaseIfNotExistsAsync(
    id: "adventureworks-2"
);
```

##### Đọc một cơ sở dữ liệu theo ID

Đọc một cơ sở dữ liệu từ dịch vụ Azure Cosmos DB dưới dạng một hoạt động không đồng bộ.

```csharp
DatabaseResponse readResponse = await database.ReadAsync();
```

##### Xóa một cơ sở dữ liệu

Xóa một Cơ sở dữ liệu dưới dạng một hoạt động không đồng bộ.

```csharp
await database.DeleteAsync();
```

#### Các ví dụ về container

##### Tạo một container

Phương thức `Database.CreateContainerIfNotExistsAsync` kiểm tra xem một container có tồn tại hay không, và nếu không, nó sẽ tạo ra nó. Chỉ có `id` của container được sử dụng để xác minh xem có một container hiện có hay không.

```csharp
// Set throughput to the minimum value of 400 RU/s
ContainerResponse simpleContainer = await database.CreateContainerIfNotExistsAsync(
    id: containerId,
    partitionKeyPath: partitionKey,
    throughput: 400);
```

##### Lấy một container theo ID

```csharp
Container container = database.GetContainer(containerId);
ContainerProperties containerProperties = await container.ReadContainerAsync();
```

##### Xóa một container

Xóa một Container dưới dạng một hoạt động không đồng bộ.

```csharp
await database.GetContainer(containerId).DeleteContainerAsync();
```

#### Các ví dụ về mục

##### Tạo một mục

Sử dụng phương thức `Container.CreateItemAsync` để tạo một mục. Phương thức này yêu cầu một đối tượng có thể tuần tự hóa JSON phải chứa một thuộc tính id và một `partitionKey`.

```csharp
ItemResponse<SalesOrder> response = await container.CreateItemAsync(salesOrder, new PartitionKey(salesOrder.AccountNumber));
```

##### Đọc một mục

Sử dụng phương thức `Container.ReadItemAsync` để đọc một mục. Phương thức này yêu cầu loại để tuần tự hóa mục thành cùng với một thuộc tính `id` và một `partitionKey`.

```csharp
string id = "[id]";
string accountNumber = "[partition-key]";
ItemResponse<SalesOrder> response = await container.ReadItemAsync(id, new PartitionKey(accountNumber));
```

##### Truy vấn một mục

Phương thức `Container.GetItemQueryIterator` tạo một truy vấn cho các mục trong một container trong một cơ sở dữ liệu Azure Cosmos bằng cách sử dụng một câu lệnh SQL với các giá trị được tham số hóa. Nó trả về một `FeedIterator`.

```csharp
QueryDefinition query = new QueryDefinition(
    "select * from sales s where s.AccountNumber = @AccountInput ")
    .WithParameter("@AccountInput", "Account1");

FeedIterator<SalesOrder> resultSet = container.GetItemQueryIterator<SalesOrder>(
    query,
    requestOptions: new QueryRequestOptions()
    {
        PartitionKey = new PartitionKey("Account1"),
        MaxItemCount = 1
    });
```

#### Các tài nguyên khác

- Kho lưu trữ GitHub [azure-cosmos-dotnet-v3](https://github.com/Azure/azure-cosmos-dotnet-v3/tree/master/Microsoft.Azure.Cosmos.Samples/Usage) bao gồm các giải pháp mẫu .NET mới nhất để thực hiện các thao tác CRUD và các thao tác phổ biến khác trên các tài nguyên Azure Cosmos DB.
- Truy cập bài viết này [Ví dụ về SDK Azure Cosmos DB.NET V3 (Microsoft.Azure.Cosmos) cho API SQL](https://learn.microsoft.com/en-us/azure/cosmos-db/sql-api-dotnet-v3sdk-samples) để có các liên kết trực tiếp đến các ví dụ cụ thể trong kho lưu trữ GitHub.

### Tạo các thủ tục được lưu trữ

Azure Cosmos DB cung cấp việc thực thi giao dịch tích hợp ngôn ngữ của JavaScript cho phép bạn viết **các thủ tục được lưu trữ**, các trình kích hoạt và **các hàm do người dùng định nghĩa (UDF)**. Để gọi một thủ tục được lưu trữ, trình kích hoạt hoặc hàm do người dùng định nghĩa, bạn cần phải đăng ký nó. Để biết thêm thông tin, hãy xem [Cách làm việc với các thủ tục được lưu trữ, các trình kích hoạt, các hàm do người dùng định nghĩa trong Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/sql/how-to-use-stored-procedures-triggers-udfs).

:information_source: Đơn vị này tập trung vào các thủ tục được lưu trữ, đơn vị sau sẽ bao gồm các trình kích hoạt và các hàm do người dùng định nghĩa.

#### Viết các thủ tục được lưu trữ

Các thủ tục được lưu trữ có thể tạo, cập nhật, đọc, truy vấn và xóa các mục bên trong một container Azure Cosmos. Các thủ tục được lưu trữ được đăng ký cho mỗi bộ sưu tập, và có thể hoạt động trên bất kỳ tài liệu hoặc một tệp đính kèm nào có trong bộ sưu tập đó.

Đây là một thủ tục được lưu trữ đơn giản trả về một phản hồi "Hello World".

```js
var helloWorldStoredProc = {
  id: "helloWorld",
  serverScript: function () {
    var context = getContext();
    var response = context.getResponse();

    response.setBody("Hello, World");
  },
};
```

Đối tượng ngữ cảnh cung cấp quyền truy cập vào tất cả các hoạt động có thể được thực hiện trong Azure Cosmos DB, và quyền truy cập vào các đối tượng yêu cầu và phản hồi. Trong trường hợp này, bạn sử dụng đối tượng phản hồi để đặt phần thân của phản hồi sẽ được gửi lại cho máy khách.

#### Tạo một mục bằng cách sử dụng thủ tục được lưu trữ

Khi bạn tạo một mục bằng cách sử dụng một thủ tục được lưu trữ, mục đó được chèn vào container Azure Cosmos DB và một ID cho mục mới được tạo sẽ được trả về. Việc tạo một mục là một hoạt động không đồng bộ và phụ thuộc vào các hàm gọi lại JavaScript. Hàm gọi lại có hai tham số: một cho đối tượng lỗi trong trường hợp hoạt động không thành công, và một tham số khác cho một giá trị trả về, trong trường hợp này, là đối tượng đã tạo. Bên trong hàm gọi lại, bạn có thể xử lý ngoại lệ hoặc ném ra một lỗi. Nếu không có hàm gọi lại nào được cung cấp và có lỗi, thời gian chạy Azure Cosmos DB sẽ ném ra một lỗi.

Thủ tục được lưu trữ cũng bao gồm một tham số để đặt mô tả dưới dạng một giá trị boolean. Khi tham số được đặt thành true và mô tả bị thiếu, thủ tục được lưu trữ sẽ ném ra một ngoại lệ. Nếu không, phần còn lại của thủ tục được lưu trữ sẽ tiếp tục chạy.

Thủ tục được lưu trữ này nhận đầu vào là `documentToCreate`, phần thân của một tài liệu sẽ được tạo trong bộ sưu tập hiện tại. Tất cả các hoạt động như vậy đều không đồng bộ và phụ thuộc vào các lệnh gọi lại hàm JavaScript.

```js
var createDocumentStoredProc = {
  id: "createMyDocument",
  body: function createMyDocument(documentToCreate) {
    var context = getContext();
    var collection = context.getCollection();
    var accepted = collection.createDocument(
      collection.getSelfLink(),
      documentToCreate,
      function (err, documentCreated) {
        if (err) throw new Error("Error" + err.message);
        context.getResponse().setBody(documentCreated.id);
      }
    );
    if (!accepted) return;
  },
};
```

#### Các mảng làm tham số đầu vào cho các thủ tục được lưu trữ

Khi định nghĩa một thủ tục được lưu trữ trong cổng thông tin Azure, các tham số đầu vào luôn được gửi dưới dạng một chuỗi đến thủ tục được lưu trữ. Ngay cả khi bạn chuyển một mảng các chuỗi làm đầu vào, mảng đó được chuyển đổi thành chuỗi và được gửi đến thủ tục được lưu trữ. Để giải quyết vấn đề này, bạn có thể định nghĩa một hàm trong thủ tục được lưu trữ của mình để phân tích cú pháp chuỗi dưới dạng một mảng. Đoạn mã sau đây cho thấy cách phân tích cú pháp một tham số đầu vào chuỗi dưới dạng một mảng:

```js
function sample(arr) {
  if (typeof arr === "string") arr = JSON.parse(arr);

  arr.forEach(function (a) {
    // do something here
    console.log(a);
  });
}
```

#### Thực thi có giới hạn

Tất cả các hoạt động của Azure Cosmos DB phải hoàn thành trong một khoảng thời gian giới hạn. Các thủ tục được lưu trữ có một khoảng thời gian giới hạn để chạy trên máy chủ. Tất cả các hàm của bộ sưu tập trả về một giá trị Boolean đại diện cho việc hoạt động đó có hoàn thành hay không.

#### Các giao dịch trong các thủ tục được lưu trữ

Bạn có thể triển khai các giao dịch trên các mục trong một container bằng cách sử dụng một thủ tục được lưu trữ. Các hàm JavaScript có thể triển khai một mô hình dựa trên sự tiếp nối để xử lý hàng loạt hoặc tiếp tục thực thi. Giá trị tiếp nối có thể là bất kỳ giá trị nào bạn chọn và các ứng dụng của bạn sau đó có thể sử dụng giá trị này để tiếp tục một giao dịch từ một điểm bắt đầu mới. Sơ đồ dưới đây mô tả cách mô hình tiếp nối giao dịch có thể được sử dụng để lặp lại một hàm phía máy chủ cho đến khi hàm đó hoàn thành toàn bộ khối lượng công việc xử lý của mình.

![This diagram depicts how the transaction continuation model can be used to repeat a server-side function until the function finishes its entire processing workload.](https://learn.microsoft.com/en-us/training/wwl-azure/work-with-cosmos-db/media/transaction-continuation-model.png)

### Tạo các trình kích hoạt và các hàm do người dùng định nghĩa

Azure Cosmos DB hỗ trợ các trình kích hoạt trước và sau. Các trình kích hoạt trước được thực thi trước khi sửa đổi một mục cơ sở dữ liệu và các trình kích hoạt sau được thực thi sau khi sửa đổi một mục cơ sở dữ liệu. Các trình kích hoạt không được thực thi tự động. Chúng phải được chỉ định cho mỗi hoạt động cơ sở dữ liệu mà bạn muốn chúng thực thi. Sau khi bạn định nghĩa một trình kích hoạt, bạn nên đăng ký nó bằng cách sử dụng các SDK của Azure Cosmos DB.

Để biết các ví dụ về cách đăng ký và gọi một trình kích hoạt, hãy xem [trình kích hoạt trước](https://learn.microsoft.com/en-us/azure/cosmos-db/sql/how-to-use-stored-procedures-triggers-udfs#pre-triggers) và [trình kích hoạt sau](https://learn.microsoft.com/en-us/azure/cosmos-db/sql/how-to-use-stored-procedures-triggers-udfs#post-triggers).

#### Các trình kích hoạt trước

Ví dụ sau đây cho thấy cách một trình kích hoạt trước được sử dụng để xác thực các thuộc tính của một mục Azure Cosmos đang được tạo. Nó thêm một thuộc tính dấu thời gian vào một mục mới được thêm nếu nó không chứa một thuộc tính.

```js
function validateToDoItemTimestamp() {
  var context = getContext();
  var request = context.getRequest();

  // item to be created in the current operation
  var itemToCreate = request.getBody();

  // validate properties
  if (!("timestamp" in itemToCreate)) {
    var ts = new Date();
    itemToCreate["timestamp"] = ts.getTime();
  }

  // update the item that will be created
  request.setBody(itemToCreate);
}
```

Các trình kích hoạt trước không thể có bất kỳ tham số đầu vào nào. Đối tượng yêu cầu trong trình kích hoạt được sử dụng để thao tác thông điệp yêu cầu được liên kết với hoạt động. Trong ví dụ trước, trình kích hoạt trước được chạy khi tạo một mục Azure Cosmos và phần thân thông điệp yêu cầu chứa mục sẽ được tạo ở định dạng JSON.

Khi các trình kích hoạt được đăng ký, bạn có thể chỉ định các hoạt động mà nó có thể chạy. Trình kích hoạt này nên được tạo với một giá trị `TriggerOperation` là `TriggerOperation.Create`, việc sử dụng trình kích hoạt trong một hoạt động thay thế là không được phép.

Để biết các ví dụ về cách đăng ký và gọi một trình kích hoạt trước, hãy truy cập bài viết [trình kích hoạt trước](https://learn.microsoft.com/en-us/azure/cosmos-db/sql/how-to-use-stored-procedures-triggers-udfs#pre-triggers).

#### Các trình kích hoạt sau

Ví dụ sau đây cho thấy một trình kích hoạt sau. Trình kích hoạt này truy vấn mục siêu dữ liệu và cập nhật nó với các chi tiết về mục mới được tạo.

```js
function updateMetadata() {
  var context = getContext();
  var container = context.getCollection();
  var response = context.getResponse();

  // item that was created
  var createdItem = response.getBody();

  // query for metadata document
  var filterQuery = 'SELECT * FROM root r WHERE r.id = "_metadata"';
  var accept = container.queryDocuments(
    container.getSelfLink(),
    filterQuery,
    updateMetadataCallback
  );
  if (!accept) throw "Unable to update metadata, abort";

  function updateMetadataCallback(err, items, responseOptions) {
    if (err) throw new Error("Error" + err.message);
    if (items.length != 1) throw "Unable to find metadata document";

    var metadataItem = items[0];

    // update metadata
    metadataItem.createdItems += 1;
    metadataItem.createdNames += " " + createdItem.id;
    var accept = container.replaceDocument(
      metadataItem._self,
      metadataItem,
      function (err, itemReplaced) {
        if (err) throw "Unable to update metadata, abort";
      }
    );
    if (!accept) throw "Unable to update metadata, abort";
    return;
  }
}
```

Một điều quan trọng cần lưu ý là việc thực thi giao dịch của các trình kích hoạt trong Azure Cosmos DB. Trình kích hoạt sau chạy như một phần của cùng một giao dịch cho chính mục cơ bản. Một ngoại lệ trong quá trình thực thi trình kích hoạt sau sẽ làm hỏng toàn bộ giao dịch. Mọi thứ đã cam kết sẽ được khôi phục và một ngoại lệ sẽ được trả về.

#### Các hàm do người dùng định nghĩa

Mẫu sau đây tạo một UDF để tính thuế thu nhập cho các mức thu nhập khác nhau. Hàm do người dùng định nghĩa này sau đó sẽ được sử dụng bên trong một truy vấn. Vì mục đích của ví dụ này, giả sử có một container có tên là "Incomes" với các thuộc tính như sau:

```js
{
   "name": "User One",
   "country": "USA",
   "income": 70000
}
```

Mẫu mã sau đây là một định nghĩa hàm để tính thuế thu nhập cho các mức thu nhập khác nhau:

```js
function tax(income) {
  if (income == undefined) throw "no input";

  if (income < 1000) return income * 0.1;
  else if (income < 10000) return income * 0.2;
  else return income * 0.4;
}
```

### Khám phá nguồn cấp dữ liệu thay đổi trong Azure Cosmos DB

Nguồn cấp dữ liệu thay đổi trong Azure Cosmos DB là một bản ghi liên tục các thay đổi đối với một container theo thứ tự chúng xảy ra. Hỗ trợ nguồn cấp dữ liệu thay đổi trong Azure Cosmos DB hoạt động bằng cách lắng nghe một container Azure Cosmos DB cho bất kỳ thay đổi nào. Sau đó, nó xuất ra danh sách được sắp xếp của các tài liệu đã được thay đổi theo thứ tự chúng được sửa đổi. Các thay đổi được duy trì có thể được xử lý không đồng bộ và tăng dần, và đầu ra có thể được phân phối trên một hoặc nhiều người tiêu dùng để xử lý song song.

#### Nguồn cấp dữ liệu thay đổi và các hoạt động khác nhau

Hôm nay, bạn thấy tất cả các lần chèn và cập nhật trong nguồn cấp dữ liệu thay đổi. Bạn không thể lọc nguồn cấp dữ liệu thay đổi cho một loại hoạt động cụ thể. Hiện tại, nguồn cấp dữ liệu thay đổi không ghi lại các hoạt động xóa. Để giải quyết vấn đề này, bạn có thể thêm một điểm đánh dấu mềm trên các mục đang bị xóa. Ví dụ, bạn có thể thêm một thuộc tính trong mục có tên là "deleted," đặt giá trị của nó thành "true," và sau đó đặt một giá trị thời gian tồn tại (TTL) trên mục đó. Việc đặt TTL đảm bảo rằng mục đó được tự động xóa.

#### Đọc nguồn cấp dữ liệu thay đổi Azure Cosmos DB

Bạn có thể làm việc với nguồn cấp dữ liệu thay đổi Azure Cosmos DB bằng cách sử dụng mô hình đẩy hoặc mô hình kéo. Với mô hình đẩy, bộ xử lý nguồn cấp dữ liệu thay đổi đẩy công việc đến một máy khách có logic nghiệp vụ để xử lý công việc này. Tuy nhiên, sự phức tạp trong việc kiểm tra công việc và lưu trữ trạng thái cho công việc được xử lý lần cuối được xử lý trong bộ xử lý nguồn cấp dữ liệu thay đổi.

Với mô hình kéo, máy khách phải kéo công việc từ máy chủ. Trong trường hợp này, máy khách có logic nghiệp vụ để xử lý công việc và cũng lưu trữ trạng thái cho công việc được xử lý lần cuối. Máy khách xử lý việc cân bằng tải trên nhiều máy khách xử lý công việc song song và xử lý các lỗi.

:information_source: Nên sử dụng mô hình đẩy vì bạn sẽ không cần phải lo lắng về việc thăm dò nguồn cấp dữ liệu thay đổi cho các thay đổi trong tương lai, lưu trữ trạng thái cho thay đổi được xử lý lần cuối và các lợi ích khác.

Hầu hết các kịch bản sử dụng nguồn cấp dữ liệu thay đổi Azure Cosmos DB đều sử dụng một trong các tùy chọn mô hình đẩy. Tuy nhiên, có một số kịch bản mà bạn có thể muốn có thêm quyền kiểm soát cấp thấp của mô hình kéo. Quyền kiểm soát cấp thấp bổ sung bao gồm:

- Đọc các thay đổi từ một khóa phân vùng cụ thể
- Kiểm soát tốc độ mà máy khách của bạn nhận được các thay đổi để xử lý
- Thực hiện một lần đọc duy nhất dữ liệu hiện có trong nguồn cấp dữ liệu thay đổi (ví dụ, để thực hiện di chuyển dữ liệu)

#### Đọc nguồn cấp dữ liệu thay đổi bằng mô hình đẩy

Có hai cách bạn có thể đọc từ nguồn cấp dữ liệu thay đổi bằng mô hình đẩy: trình kích hoạt Azure Functions Azure Cosmos DB và thư viện bộ xử lý nguồn cấp dữ liệu thay đổi. Azure Functions sử dụng bộ xử lý nguồn cấp dữ liệu thay đổi ở hậu trường, vì vậy đây là hai cách tương tự để đọc nguồn cấp dữ liệu thay đổi. Hãy coi Azure Functions đơn giản là một nền tảng lưu trữ cho bộ xử lý nguồn cấp dữ liệu thay đổi, không phải là một cách hoàn toàn khác để đọc nguồn cấp dữ liệu thay đổi. Azure Functions sử dụng bộ xử lý nguồn cấp dữ liệu thay đổi ở hậu trường. Nó tự động song song hóa việc xử lý thay đổi trên các phân vùng của container của bạn.

##### Azure Functions

Bạn có thể tạo các Azure Functions phản ứng nhỏ được kích hoạt tự động trên mỗi sự kiện mới trong nguồn cấp dữ liệu thay đổi của container Azure Cosmos DB của bạn. Với [trình kích hoạt Azure Functions cho Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-trigger), bạn có thể sử dụng chức năng mở rộng quy mô và phát hiện sự kiện đáng tin cậy của Bộ xử lý nguồn cấp dữ liệu thay đổi mà không cần phải duy trì bất kỳ cơ sở hạ tầng nhân viên nào.

![Diagram showing the change feed triggering Azure Functions for processing.](https://learn.microsoft.com/en-us/training/wwl-azure/work-with-cosmos-db/media/functions-change-feed.png)

##### Bộ xử lý nguồn cấp dữ liệu thay đổi

Bộ xử lý nguồn cấp dữ liệu thay đổi là một phần của Azure Cosmos DB [.NET V3](https://github.com/Azure/azure-cosmos-dotnet-v3) và [Java V4](https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/cosmos/azure-cosmos) SDK. Nó đơn giản hóa quá trình đọc nguồn cấp dữ liệu thay đổi và phân phối việc xử lý sự kiện trên nhiều người tiêu dùng một cách hiệu quả.

Có bốn thành phần chính của việc triển khai bộ xử lý nguồn cấp dữ liệu thay đổi:

1. **Container được giám sát**: Container được giám sát có dữ liệu từ đó nguồn cấp dữ liệu thay đổi được tạo. Mọi lần chèn và cập nhật vào container được giám sát đều được phản ánh trong nguồn cấp dữ liệu thay đổi của container.

1. **Container cho thuê**: Container cho thuê hoạt động như một kho lưu trữ trạng thái và điều phối việc xử lý nguồn cấp dữ liệu thay đổi trên nhiều nhân viên. Container cho thuê có thể được lưu trữ trong cùng một tài khoản với container được giám sát hoặc trong một tài khoản riêng biệt.

1. **Phiên bản tính toán**: Một phiên bản tính toán lưu trữ bộ xử lý nguồn cấp dữ liệu thay đổi để lắng nghe các thay đổi. Tùy thuộc vào nền tảng, nó có thể được đại diện bởi một máy ảo, một pod kubernetes, một phiên bản Azure App Service, một máy vật lý thực tế. Nó có một định danh duy nhất được tham chiếu là tên phiên bản trong suốt bài viết này.

1. **Đại biểu**: Đại biểu là mã xác định những gì bạn, nhà phát triển, muốn làm với mỗi lô thay đổi mà bộ xử lý nguồn cấp dữ liệu thay đổi đọc được.

Khi triển khai bộ xử lý nguồn cấp dữ liệu thay đổi, điểm vào luôn là container được giám sát, từ một phiên bản `Container`, bạn gọi `GetChangeFeedProcessorBuilder`:

```csharp
/// <summary>
/// Start the Change Feed Processor to listen for changes and process them with the HandleChangesAsync implementation.
/// </summary>
private static async Task<ChangeFeedProcessor> StartChangeFeedProcessorAsync(
    CosmosClient cosmosClient,
    IConfiguration configuration)
{
    string databaseName = configuration["SourceDatabaseName"];
    string sourceContainerName = configuration["SourceContainerName"];
    string leaseContainerName = configuration["LeasesContainerName"];

    Container leaseContainer = cosmosClient.GetContainer(databaseName, leaseContainerName);
    ChangeFeedProcessor changeFeedProcessor = cosmosClient.GetContainer(databaseName, sourceContainerName)
        .GetChangeFeedProcessorBuilder<ToDoItem>(processorName: "changeFeedSample", onChangesDelegate: HandleChangesAsync)
            .WithInstanceName("consoleHost")
            .WithLeaseContainer(leaseContainer)
            .Build();

    Console.WriteLine("Starting Change Feed Processor...");
    await changeFeedProcessor.StartAsync();
    Console.WriteLine("Change Feed Processor started.");
    return changeFeedProcessor;
}
```

Trong đó tham số đầu tiên là một tên riêng biệt mô tả mục tiêu của bộ xử lý này và tên thứ hai là việc triển khai đại biểu xử lý các thay đổi. Sau đây là một ví dụ về một đại biểu:

```csharp
/// <summary>
/// The delegate receives batches of changes as they are generated in the change feed and can process them.
/// </summary>
static async Task HandleChangesAsync(
    ChangeFeedProcessorContext context,
    IReadOnlyCollection<ToDoItem> changes,
    CancellationToken cancellationToken)
{
    Console.WriteLine($"Started handling changes for lease {context.LeaseToken}...");
    Console.WriteLine($"Change Feed request consumed {context.Headers.RequestCharge} RU.");
    // SessionToken if needed to enforce Session consistency on another client instance
    Console.WriteLine($"SessionToken ${context.Headers.Session}");

    // We may want to track any operation's Diagnostics that took longer than some threshold
    if (context.Diagnostics.GetClientElapsedTime() > TimeSpan.FromSeconds(1))
    {
        Console.WriteLine($"Change Feed request took longer than expected. Diagnostics:" + context.Diagnostics.ToString());
    }

    foreach (ToDoItem item in changes)
    {
        Console.WriteLine($"Detected operation for item with id {item.id}, created at {item.creationTime}.");
        // Simulate some asynchronous operation
        await Task.Delay(10);
    }

    Console.WriteLine("Finished handling changes.");
}
```

Sau đó, bạn xác định tên phiên bản tính toán hoặc định danh duy nhất bằng `WithInstanceName`, tên này phải là duy nhất và khác nhau trong mỗi phiên bản tính toán bạn đang triển khai, và cuối cùng, là container để duy trì trạng thái thuê bằng `WithLeaseContainer`.

Việc gọi `Build` cung cấp cho bạn phiên bản bộ xử lý mà bạn có thể bắt đầu bằng cách gọi `StartAsync`.

Vòng đời bình thường của một phiên bản máy chủ là:

1. Đọc nguồn cấp dữ liệu thay đổi.
1. Nếu không có thay đổi, hãy ngủ trong một khoảng thời gian được xác định trước (có thể tùy chỉnh bằng `WithPollInterval` trong `Builder`) và chuyển đến bước 1.
1. Nếu có thay đổi, hãy gửi chúng cho đại biểu.
1. Khi đại biểu hoàn tất việc xử lý các thay đổi thành công, hãy cập nhật kho cho thuê với thời điểm được xử lý mới nhất và chuyển đến bước 1.