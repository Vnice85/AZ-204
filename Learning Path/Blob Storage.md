# Phát triển các giải pháp sử dụng Blob storage

## Khám phá Azure Blob storage

Azure Blob storage là giải pháp lưu trữ đối tượng của Microsoft cho đám mây. Blob storage được tối ưu hóa để lưu trữ một lượng lớn dữ liệu phi cấu trúc.

### Khám phá Blob storage

Azure Blob storage là giải pháp lưu trữ đối tượng của Microsoft cho đám mây. Blob storage được tối ưu hóa để lưu trữ một lượng lớn dữ liệu phi cấu trúc. Dữ liệu phi cấu trúc là dữ liệu không tuân theo một mô hình hoặc định nghĩa dữ liệu cụ thể, chẳng hạn như dữ liệu văn bản hoặc nhị phân.

Blob storage được thiết kế cho:

- Phục vụ hình ảnh hoặc tài liệu trực tiếp cho trình duyệt.
- Lưu trữ tệp để truy cập phân tán.
- Truyền phát video và âm thanh.
- Ghi vào tệp nhật ký.
- Lưu trữ dữ liệu để sao lưu và phục hồi, khắc phục thảm họa và lưu trữ.
- Lưu trữ dữ liệu để phân tích bởi một dịch vụ tại chỗ hoặc được lưu trữ trên Azure.

Người dùng hoặc các ứng dụng khách có thể truy cập các đối tượng trong Blob storage thông qua HTTP/HTTPS, từ bất cứ đâu trên thế giới. Các đối tượng trong Blob storage có thể truy cập được thông qua Azure Storage REST API, Azure PowerShell, Azure CLI, hoặc một thư viện máy khách Azure Storage.

Một tài khoản Azure Storage là vùng chứa cấp cao nhất cho tất cả Azure Blob storage của bạn. Tài khoản lưu trữ cung cấp một không gian tên duy nhất cho dữ liệu Azure Storage của bạn có thể truy cập từ bất cứ đâu trên thế giới qua HTTP hoặc HTTPS.

#### Các loại tài khoản lưu trữ

Azure Storage cung cấp hai cấp hiệu suất của tài khoản lưu trữ, standard và premium. Mỗi cấp hiệu suất hỗ trợ các tính năng khác nhau và có mô hình định giá riêng.

- **Standard**: Đây là tài khoản v2 đa năng tiêu chuẩn và được khuyến nghị cho hầu hết các kịch bản sử dụng Azure Storage.
- **Premium**: Các tài khoản Premium cung cấp hiệu suất cao hơn bằng cách sử dụng các ổ đĩa thể rắn. Nếu bạn tạo một tài khoản premium, bạn có thể chọn giữa ba loại tài khoản, block blobs, page blobs, hoặc file shares.

Bảng sau đây mô tả các loại tài khoản lưu trữ được Microsoft khuyến nghị cho hầu hết các kịch bản sử dụng Blob storage.

| Loại tài khoản lưu trữ      | Các dịch vụ lưu trữ được hỗ trợ                                                        | Các tùy chọn dự phòng                     | Cách sử dụng                                                                                                                                                                                                                             |
| --------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Standard general-purpose v2 | Blob Storage (bao gồm Data Lake Storage), Queue Storage, Table Storage, và Azure Files | LRS / GRS / RA-GRS / ZRS / GZRS / RA-GZRS | Loại tài khoản lưu trữ tiêu chuẩn cho blobs, file shares, queues, và tables. Được khuyến nghị cho hầu hết các kịch bản sử dụng Azure Storage. Nếu bạn muốn hỗ trợ NFS trong Azure Files, hãy sử dụng loại tài khoản premium file shares. |
| Premium block blobs         | Blob Storage (bao gồm Data Lake Storage)                                               | LRS và ZRS                                | Loại tài khoản lưu trữ cao cấp cho các block blob và append blob. Được khuyến nghị cho các kịch bản có tốc độ giao dịch cao hoặc các đối tượng nhỏ hơn, hoặc yêu cầu độ trễ lưu trữ thấp nhất quán.                                      |
| Premium file shares         | Azure Files                                                                            | LRS và ZRS                                | Loại tài khoản lưu trữ cao cấp chỉ dành cho chia sẻ tệp. Được khuyến nghị cho các ứng dụng doanh nghiệp hoặc quy mô hiệu suất cao.                                                                                                       |
| Premium page blobs          | Chỉ các page blob                                                                      | LRS và ZRS                                | Loại tài khoản lưu trữ cao cấp chỉ dành cho các page blob.                                                                                                                                                                               |

#### Các cấp truy cập cho dữ liệu block blob

Azure Storage cung cấp các tùy chọn khác nhau để truy cập dữ liệu block blob dựa trên các mẫu sử dụng. Mỗi cấp truy cập trong Azure Storage được tối ưu hóa cho một mẫu sử dụng dữ liệu cụ thể. Bằng cách chọn đúng cấp truy cập cho nhu cầu của mình, bạn có thể lưu trữ dữ liệu block blob của mình một cách hiệu quả nhất về chi phí.

Các cấp truy cập có sẵn là:

- Cấp truy cập **Hot**, được tối ưu hóa để truy cập thường xuyên các đối tượng trong tài khoản lưu trữ. Cấp Hot có chi phí lưu trữ cao nhất, nhưng chi phí truy cập thấp nhất. Các tài khoản lưu trữ mới được tạo trong cấp hot theo mặc định.

- Cấp truy cập **Cool**, được tối ưu hóa để lưu trữ một lượng lớn dữ liệu được truy cập không thường xuyên và được lưu trữ tối thiểu 30 ngày. Cấp Cool có chi phí lưu trữ thấp hơn và chi phí truy cập cao hơn so với cấp Hot.

- Cấp truy cập **Cold**, được tối ưu hóa để lưu trữ dữ liệu được truy cập không thường xuyên và được lưu trữ tối thiểu 90 ngày. Tầng cold có chi phí lưu trữ thấp hơn và chi phí truy cập cao hơn so với cấp cool.

- Cấp **Archive**, chỉ có sẵn cho các block blob riêng lẻ. Cấp archive được tối ưu hóa cho dữ liệu có thể chịu được độ trễ truy xuất vài giờ và vẫn ở trong cấp Archive tối thiểu 180 ngày. Cấp archive là tùy chọn hiệu quả nhất về chi phí để lưu trữ dữ liệu, nhưng việc truy cập dữ liệu đó đắt hơn so với việc truy cập dữ liệu ở các cấp hot hoặc cool.

Nếu có sự thay đổi trong mẫu sử dụng dữ liệu của bạn, bạn có thể chuyển đổi giữa các cấp truy cập này bất cứ lúc nào.

### Khám phá các loại tài nguyên Azure Blob storage

Blob storage cung cấp ba loại tài nguyên:

- **tài khoản lưu trữ**.
- một **container** trong tài khoản lưu trữ
- một **blob** trong một container

#### Các tài khoản lưu trữ

Một tài khoản lưu trữ cung cấp một không gian tên duy nhất trong Azure cho dữ liệu của bạn. Mọi đối tượng bạn lưu trữ trong Azure Storage đều có một địa chỉ bao gồm tên tài khoản duy nhất của bạn. Sự kết hợp giữa tên tài khoản và điểm cuối blob của Azure Storage tạo thành địa chỉ cơ sở cho các đối tượng trong tài khoản lưu trữ của bạn.

Ví dụ, nếu tài khoản lưu trữ của bạn có tên là _mystorageaccount_, thì điểm cuối mặc định cho Blob storage là:

```txt
http://mystorageaccount.blob.core.windows.net
```

#### Containers

Một container tổ chức một tập hợp các blob, tương tự như một thư mục trong một hệ thống tệp. Một tài khoản lưu trữ có thể bao gồm một số lượng container không giới hạn, và một container có thể lưu trữ một số lượng blob không giới hạn.

Tên container phải là một tên DNS hợp lệ, vì nó là một phần của URI (Uniform resource identifier) duy nhất được sử dụng để định địa chỉ container hoặc các blob của nó. Tuân theo các quy tắc sau khi đặt tên cho một container:

- Tên container có thể dài từ 3 đến 63 ký tự.
- Tên container phải bắt đầu bằng một chữ cái hoặc số, và chỉ có thể chứa các chữ cái viết thường, số, và ký tự gạch nối (-).
- Không được phép có hai hoặc nhiều ký tự gạch nối liên tiếp trong tên container.

URI cho một container tương tự như:

```txt
https://myaccount.blob.core.windows.net/mycontainer
```

#### Blobs

Azure Storage hỗ trợ ba loại blob:

- **Block blobs** lưu trữ dữ liệu văn bản và nhị phân. Block blobs được tạo thành từ các khối dữ liệu có thể được quản lý riêng lẻ. Block blobs có thể lưu trữ lên đến khoảng 190,7 TiB.
- **Append blobs** được tạo thành từ các khối giống như block blobs, nhưng được tối ưu hóa cho các hoạt động nối thêm. Append blobs lý tưởng cho các kịch bản như ghi nhật ký dữ liệu từ các máy ảo.
- **Page blobs** lưu trữ các tệp truy cập ngẫu nhiên có kích thước lên đến 8 TB. Page blobs lưu trữ các tệp đĩa cứng ảo (VHD) và đóng vai trò là đĩa cho các máy ảo Azure.

URI cho một blob tương tự như:

```txt
https://myaccount.blob.core.windows.net/mycontainer/myblob
```

hoặc

```txt
https://myaccount.blob.core.windows.net/mycontainer/myvirtualdirectory/myblob
```

### Khám phá các tính năng bảo mật của Azure Storage

Azure Storage sử dụng mã hóa phía dịch vụ (SSE) để tự động mã hóa dữ liệu của bạn khi nó được lưu trữ trên đám mây. Mã hóa Azure Storage bảo vệ dữ liệu của bạn và giúp bạn đáp ứng các cam kết về bảo mật và tuân thủ của tổ chức.

Microsoft khuyến nghị sử dụng mã hóa phía dịch vụ để bảo vệ dữ liệu của bạn trong hầu hết các kịch bản. Tuy nhiên, các thư viện máy khách Azure Storage cho Blob Storage và Queue Storage cũng cung cấp mã hóa phía máy khách cho những khách hàng cần mã hóa dữ liệu trên máy khách.

#### Mã hóa Azure Storage cho dữ liệu ở trạng thái nghỉ

Azure Storage tự động mã hóa dữ liệu của bạn khi lưu trữ nó lên đám mây. Mã hóa bảo vệ dữ liệu của bạn và giúp bạn đáp ứng các cam kết về bảo mật và tuân thủ của tổ chức. Dữ liệu trong Azure Storage được mã hóa và giải mã một cách minh bạch bằng cách sử dụng mã hóa Tiêu chuẩn mã hóa nâng cao (AES) 256-bit, một trong những mật mã khối mạnh nhất hiện có và tuân thủ Tiêu chuẩn xử lý thông tin liên bang (FIPS) 140-2. Mã hóa Azure Storage tương tự như mã hóa BitLocker trên Windows.

Mã hóa Azure Storage được bật cho tất cả các tài khoản lưu trữ và không thể bị tắt. Vì dữ liệu của bạn được bảo mật theo mặc định, bạn không cần phải sửa đổi mã hoặc ứng dụng của mình để tận dụng mã hóa Azure Storage.

Dữ liệu trong một tài khoản lưu trữ được mã hóa bất kể cấp hiệu suất, cấp truy cập hoặc mô hình triển khai. Tất cả các block blob, append blob và page blob mới và hiện có đều được mã hóa, bao gồm cả các blob trong cấp archive. Tất cả các tùy chọn dự phòng của Azure Storage đều hỗ trợ mã hóa, và tất cả dữ liệu ở cả khu vực chính và khu vực phụ đều được mã hóa khi bật sao chép địa lý. Tất cả các tài nguyên Azure Storage đều được mã hóa, bao gồm các blob, đĩa, tệp, hàng đợi và bảng. Tất cả siêu dữ liệu đối tượng cũng được mã hóa.

Không có chi phí bổ sung cho mã hóa Azure Storage.

##### Quản lý khóa mã hóa

Dữ liệu trong một tài khoản lưu trữ mới được mã hóa bằng các khóa do Microsoft quản lý theo mặc định. Bạn có thể tiếp tục dựa vào các khóa do Microsoft quản lý để mã hóa dữ liệu của mình, hoặc bạn có thể quản lý mã hóa bằng các khóa của riêng mình. Nếu bạn chọn quản lý mã hóa bằng các khóa của riêng mình, bạn có hai tùy chọn. Bạn có thể sử dụng một trong hai loại quản lý khóa, hoặc cả hai:

- Bạn có thể chỉ định một _khóa do khách hàng quản lý_ để sử dụng để mã hóa và giải mã dữ liệu trong Blob Storage và trong Azure Files. Các khóa do khách hàng quản lý phải được lưu trữ trong Azure Key Vault hoặc Mô hình bảo mật phần cứng được quản lý Azure Key Vault (HSM).
- Bạn có thể chỉ định một _khóa do khách hàng cung cấp_ trên các hoạt động Blob Storage. Một máy khách có thể bao gồm một khóa mã hóa trên một yêu cầu đọc/ghi để kiểm soát chi tiết cách dữ liệu blob được mã hóa và giải mã.

Bảng sau đây so sánh các tùy chọn quản lý khóa cho mã hóa Azure Storage.

| Tham số quản lý khóa                  | Khóa do Microsoft quản lý                  | Khóa do khách hàng quản lý                 | Khóa do khách hàng cung cấp   |
| ------------------------------------- | ------------------------------------------ | ------------------------------------------ | ----------------------------- |
| Các hoạt động mã hóa/giải mã          | Azure                                      | Azure                                      | Azure                         |
| Các dịch vụ Azure Storage được hỗ trợ | Tất cả                                     | Blob Storage, Azure Files                  | Blob Storage                  |
| Lưu trữ khóa                          | Kho khóa của Microsoft                     | Azure Key Vault hoặc Key Vault HSM         | Kho khóa của riêng khách hàng |
| Trách nhiệm xoay vòng khóa            | Microsoft                                  | Khách hàng                                 | Khách hàng                    |
| Kiểm soát khóa                        | Microsoft                                  | Khách hàng                                 | Khách hàng                    |
| Phạm vi khóa                          | Tài khoản (mặc định), container, hoặc blob | Tài khoản (mặc định), container, hoặc blob | N/A                           |

#### Mã hóa phía máy khách

Các thư viện máy khách Azure Blob Storage cho .NET, Java và Python hỗ trợ mã hóa dữ liệu trong các ứng dụng máy khách trước khi tải lên Azure Storage và giải mã dữ liệu khi tải xuống máy khách. Các thư viện máy khách Queue Storage cho .NET và Python cũng hỗ trợ mã hóa phía máy khách.

Các thư viện máy khách Blob Storage và Queue Storage sử dụng AES để mã hóa dữ liệu người dùng. Có hai phiên bản mã hóa phía máy khách có sẵn trong các thư viện máy khách:

- Phiên bản 2 sử dụng chế độ Galois/Counter Mode (GCM) với AES. Các SDK Blob Storage và Queue Storage hỗ trợ mã hóa phía máy khách với v2.
- Phiên bản 1 sử dụng chế độ Cipher Block Chaining (CBC) với AES. Các SDK Blob Storage, Queue Storage và Table Storage hỗ trợ mã hóa phía máy khách với v1.

## Quản lý vòng đời Azure Blob storage

### Khám phá vòng đời Azure Blob storage

Các tập dữ liệu có vòng đời độc nhất. Ban đầu, mọi người truy cập một số dữ liệu thường xuyên. Nhưng nhu cầu truy cập giảm đáng kể khi dữ liệu cũ đi. Một số dữ liệu nằm im trong đám mây và hiếm khi được truy cập sau khi được lưu trữ. Một số dữ liệu hết hạn sau vài ngày hoặc vài tháng sau khi tạo, trong khi các tập dữ liệu khác được đọc và sửa đổi tích cực trong suốt vòng đời của chúng.

#### Các cấp truy cập

Azure storage cung cấp các cấp truy cập khác nhau, cho phép bạn lưu trữ dữ liệu đối tượng blob một cách hiệu quả nhất về chi phí. Các cấp truy cập có sẵn bao gồm:

- **Hot** - Một tầng trực tuyến được tối ưu hóa để lưu trữ dữ liệu được truy cập thường xuyên.
- **Cool** - Một tầng trực tuyến được tối ưu hóa để lưu trữ dữ liệu được truy cập không thường xuyên và được lưu trữ tối thiểu 30 ngày.
- **Cold tier** - Một tầng trực tuyến được tối ưu hóa để lưu trữ dữ liệu được truy cập không thường xuyên và được lưu trữ tối thiểu 90 ngày. Tầng cold có chi phí lưu trữ thấp hơn và chi phí truy cập cao hơn so với tầng cool.
- **Archive** - Một tầng ngoại tuyến được tối ưu hóa để lưu trữ dữ liệu hiếm khi được truy cập và được lưu trữ ít nhất 180 ngày với các yêu cầu độ trễ linh hoạt, theo thứ tự giờ.

Giới hạn lưu trữ dữ liệu được đặt ở cấp tài khoản chứ không phải cho mỗi cấp truy cập. Bạn có thể chọn sử dụng tất cả giới hạn của mình trong một tầng hoặc trên cả ba tầng.

#### Quản lý vòng đời dữ liệu

Quản lý vòng đời Azure Blob Storage cung cấp một chính sách dựa trên quy tắc mà bạn có thể sử dụng để chuyển dữ liệu blob sang các cấp truy cập phù hợp hoặc để hết hạn dữ liệu vào cuối vòng đời dữ liệu.

Với chính sách quản lý vòng đời, bạn có thể:

- Chuyển các blob từ cool sang hot ngay lập tức khi được truy cập, để tối ưu hóa hiệu suất.
- Chuyển các phiên bản hiện tại của một blob, các phiên bản trước của một blob, hoặc các ảnh chụp nhanh của blob sang một tầng lưu trữ mát hơn nếu các đối tượng này không được truy cập hoặc sửa đổi trong một khoảng thời gian, để tối ưu hóa chi phí.
- Xóa các phiên bản hiện tại của một blob, các phiên bản trước của một blob, hoặc các ảnh chụp nhanh của blob vào cuối vòng đời của chúng.
- Áp dụng các quy tắc cho toàn bộ tài khoản lưu trữ, để chọn các container, hoặc cho một tập hợp con các blob sử dụng các tiền tố tên hoặc các thẻ chỉ mục blob làm bộ lọc.

Hãy xem xét một kịch bản trong đó dữ liệu được truy cập thường xuyên trong giai đoạn đầu của vòng đời, nhưng chỉ thỉnh thoảng sau hai tuần. Sau tháng đầu tiên, tập dữ liệu hiếm khi được truy cập. Trong kịch bản này, lưu trữ nóng là tốt nhất trong giai đoạn đầu. Lưu trữ mát phù hợp nhất cho việc truy cập không thường xuyên. Lưu trữ lưu trữ là tùy chọn tầng tốt nhất sau khi dữ liệu đã cũ hơn một tháng. Bằng cách di chuyển dữ liệu đến tầng lưu trữ phù hợp dựa trên tuổi của nó với các quy tắc chính sách quản lý vòng đời, bạn có thể thiết kế giải pháp ít tốn kém nhất cho nhu cầu của mình.

### Khám phá các chính sách vòng đời của Blob storage

Một chính sách quản lý vòng đời là một tập hợp các quy tắc trong một tài liệu JSON. Mỗi định nghĩa quy tắc trong một chính sách bao gồm một bộ lọc và một bộ hành động. Bộ lọc giới hạn các hành động của quy tắc đối với một tập hợp các đối tượng nhất định trong một container hoặc tên đối tượng. Bộ hành động áp dụng các hành động phân tầng hoặc xóa cho tập hợp các đối tượng được lọc:

```jsonc
{
	"rules": [
		{
			"name": "rule1",
			"enabled": true,
			"type": "Lifecycle",
			"definition": {
				/*...*/
			}
		},
		{
			"name": "rule2",
			"type": "Lifecycle",
			"definition": {
				/*...*/
			}
		}
	]
}
```

Một chính sách là một tập hợp các quy tắc:

| Tên tham số | Loại tham số                   | Ghi chú                                                                                                              |
| ----------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `rules`     | Một mảng các đối tượng quy tắc | Ít nhất một quy tắc là bắt buộc trong một chính sách. Bạn có thể định nghĩa tối đa 100 quy tắc trong một chính sách. |

Mỗi quy tắc trong chính sách có một số tham số:

| Tên tham số  | Loại tham số | Ghi chú                                                                                                                                        | Bắt buộc |
| ------------ | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `name`       | Chuỗi        | Một tên quy tắc có thể bao gồm tối đa 256 ký tự chữ và số. Tên quy tắc phân biệt chữ hoa chữ thường. Nó phải là duy nhất trong một chính sách. | True     |
| `enabled`    | Boolean      | Một boolean tùy chọn để cho phép một quy tắc được tạm thời vô hiệu hóa. Giá trị mặc định là true.                                              | False    |
| `type`       | Giá trị Enum | Loại hợp lệ hiện tại là Lifecycle.                                                                                                             | True     |
| `definition` | Đối tượng    | Một đối tượng định nghĩa quy tắc vòng đời. Mỗi định nghĩa bao gồm một bộ lọc và một bộ hành động.                                              | True     |

#### Quy tắc

Mỗi định nghĩa quy tắc bao gồm một bộ lọc và một bộ hành động. Bộ lọc giới hạn các hành động của quy tắc đối với một tập hợp các đối tượng nhất định trong một container hoặc tên đối tượng. Bộ hành động áp dụng các hành động phân tầng hoặc xóa cho tập hợp các đối tượng được lọc.

Quy tắc mẫu sau đây lọc tài khoản để chạy các hành động trên các đối tượng tồn tại bên trong `sample-container` và bắt đầu bằng `blob1`.

- Phân tầng blob sang tầng mát sau 30 ngày kể từ lần sửa đổi cuối cùng
- Phân tầng blob sang tầng lưu trữ sau 90 ngày kể từ lần sửa đổi cuối cùng
- Xóa blob sau 2.555 ngày (bảy năm) kể từ lần sửa đổi cuối cùng
- Xóa ảnh chụp nhanh blob sau 90 ngày kể từ ngày tạo ảnh chụp nhanh

```json
{
	"rules": [
		{
			"enabled": true,
			"name": "sample-rule",
			"type": "Lifecycle",
			"definition": {
				"actions": {
					"version": {
						"delete": {
							"daysAfterCreationGreaterThan": 90
						}
					},
					"baseBlob": {
						"tierToCool": {
							"daysAfterModificationGreaterThan": 30
						},
						"tierToArchive": {
							"daysAfterModificationGreaterThan": 90,
							"daysAfterLastTierChangeGreaterThan": 7
						},
						"delete": {
							"daysAfterModificationGreaterThan": 2555
						}
					}
				},
				"filters": {
					"blobTypes": ["blockBlob"],
					"prefixMatch": ["sample-container/blob1"]
				}
			}
		}
	]
}
```

#### Bộ lọc quy tắc

Các bộ lọc giới hạn các hành động của quy tắc đối với một tập hợp con các blob trong tài khoản lưu trữ. Nếu có nhiều hơn một bộ lọc được định nghĩa, một phép toán AND logic sẽ được chạy trên tất cả các bộ lọc. Các bộ lọc bao gồm:

| Tên bộ lọc     | Loại bộ lọc                                                                                                                                                       | Có bắt buộc không |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| blobTypes      | Một mảng các giá trị enum được xác định trước                                                                                                                     | Có                |
| prefixMatch    | Một mảng các chuỗi cho các tiền tố cần khớp. Mỗi quy tắc có thể định nghĩa tối đa 10 tiền tố. Một chuỗi tiền tố phải bắt đầu bằng tên container.                  | Không             |
| blobIndexMatch | Một mảng các giá trị từ điển bao gồm khóa thẻ chỉ mục blob và các điều kiện giá trị cần khớp. Mỗi quy tắc có thể định nghĩa tối đa 10 điều kiện thẻ chỉ mục blob. | Không             |

#### Hành động theo quy tắc

Các hành động được áp dụng cho các blob đã lọc khi điều kiện chạy được đáp ứng.

Quản lý vòng đời hỗ trợ phân tầng và xóa các blob và xóa các ảnh chụp nhanh của blob. Định nghĩa ít nhất một hành động cho mỗi quy tắc trên các blob hoặc ảnh chụp nhanh của blob.

| Hành động                   | Phiên bản hiện tại                      | Ảnh chụp nhanh    | Các phiên bản trước |
| --------------------------- | --------------------------------------- | ----------------- | ------------------- |
| tierToCool                  | Được hỗ trợ cho blockBlob               | Được hỗ trợ       | Được hỗ trợ         |
| tierToCold                  | Được hỗ trợ cho blockBlob               | Được hỗ trợ       | Được hỗ trợ         |
| enableAutoTierToHotFromCool | Được hỗ trợ cho blockBlob               | Không được hỗ trợ | Không được hỗ trợ   |
| tierToArchive               | Được hỗ trợ cho blockBlob               | Được hỗ trợ       | Được hỗ trợ         |
| delete                      | Được hỗ trợ cho blockBlob và appendBlob | Được hỗ trợ       | Được hỗ trợ         |

:information_source: Nếu bạn định nghĩa nhiều hơn một hành động trên cùng một blob, quản lý vòng đời sẽ áp dụng hành động ít tốn kém nhất cho blob đó. Ví dụ, hành động `delete` rẻ hơn hành động `tierToArchive`. Hành động `tierToArchive` rẻ hơn hành động `tierToCool`.

Các điều kiện chạy dựa trên tuổi. Các blob cơ sở sử dụng thời gian sửa đổi cuối cùng để theo dõi tuổi, và các ảnh chụp nhanh của blob sử dụng thời gian tạo ảnh chụp nhanh để theo dõi tuổi.

| Điều kiện chạy hành động           | Giá trị điều kiện                              | Mô tả                                                                                                                                                                                                 |
| ---------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| daysAfterModificationGreaterThan   | Giá trị số nguyên cho biết tuổi tính bằng ngày | Điều kiện cho các hành động blob cơ sở.                                                                                                                                                               |
| daysAfterCreationGreaterThan       | Giá trị số nguyên cho biết tuổi tính bằng ngày | Điều kiện cho các hành động chụp nhanh blob.                                                                                                                                                          |
| daysAfterLastAccessTimeGreaterThan | Giá trị số nguyên cho biết tuổi tính bằng ngày | Điều kiện cho một phiên bản hiện tại của một blob khi theo dõi truy cập được bật.                                                                                                                     |
| daysAfterLastTierChangeGreaterThan | Giá trị số nguyên cho biết tuổi tính bằng ngày | Thời gian tối thiểu tính bằng ngày mà một blob được phục hồi được giữ ở các tầng nóng, mát hoặc lạnh trước khi được trả về tầng lưu trữ. Điều kiện này chỉ áp dụng cho các hành động `tierToArchive`. |

### Triển khai các chính sách vòng đời của Blob storage

Bạn có thể thêm, chỉnh sửa hoặc xóa một chính sách bằng cách sử dụng bất kỳ phương pháp nào sau đây:

- Azure portal
- Azure PowerShell
- Azure CLI
- REST APIs

Sau đây là các bước và một số ví dụ cho Portal và Azure CLI.

#### Azure Portal

Có hai cách để thêm một chính sách thông qua cổng thông tin Azure: Chế độ xem danh sách cổng thông tin Azure và Chế độ xem mã cổng thông tin Azure. Sau đây là một ví dụ về cách thêm một chính sách trong Chế độ xem mã cổng thông tin Azure.

##### Azure Portal Code View

1. Trong Azure Portal, điều hướng đến tài khoản lưu trữ của bạn.

1. Trong **Data management**, chọn **Lifecycle Management** để xem hoặc thay đổi các chính sách quản lý vòng đời.

1. Chọn tab **Code View**. Trên tab này, bạn có thể định nghĩa một chính sách quản lý vòng đời bằng JSON.

   JSON sau đây là một ví dụ về một chính sách di chuyển một block blob có tên bắt đầu bằng _log_ sang cool tier nếu đã hơn 30 ngày kể từ khi blob được sửa đổi.

   ```json
   {
   	"rules": [
   		{
   			"enabled": true,
   			"name": "move-to-cool",
   			"type": "Lifecycle",
   			"definition": {
   				"actions": {
   					"baseBlob": {
   						"tierToCool": {
   							"daysAfterModificationGreaterThan": 30
   						}
   					}
   				},
   				"filters": {
   					"blobTypes": ["blockBlob"],
   					"prefixMatch": ["sample-container/log"]
   				}
   			}
   		}
   	]
   }
   ```

#### Azure CLI

Để thêm một chính sách quản lý vòng đời bằng Azure CLI, hãy viết chính sách vào một tệp JSON, sau đó gọi lệnh `az storage account management-policy create` để tạo chính sách.

```sh
az storage account management-policy create \
    --account-name <storage-account> \
    --policy @policy.json \
    --resource-group <resource-group>
```

Một chính sách quản lý vòng đời phải được đọc hoặc viết đầy đủ. Các bản cập nhật một phần không được hỗ trợ.

### Phục hồi dữ liệu blob từ tầng lưu trữ

Khi một blob ở trong tầng archive, nó được coi là ngoại tuyến và không thể đọc hoặc sửa đổi. Để đọc hoặc sửa đổi dữ liệu trong một blob đã lưu trữ, trước tiên bạn phải phục hồi blob đó sang một tầng trực tuyến, hoặc hot hoặc cool tier. Có hai tùy chọn để phục hồi một blob được lưu trữ trong archive tier:

- **Sao chép một blob đã lưu trữ sang một tầng trực tuyến**: Bạn có thể phục hồi một blob đã lưu trữ bằng cách sao chép nó vào một blob mới trong tầng nóng hoặc tầng mát bằng thao tác [Copy Blob](https://learn.microsoft.com/en-us/rest/api/storageservices/copy-blob) hoặc [Copy Blob from URL](https://learn.microsoft.com/en-us/rest/api/storageservices/copy-blob-from-url). Microsoft khuyến nghị tùy chọn này cho hầu hết các kịch bản.
- **Thay đổi tầng truy cập của một blob thành một tầng trực tuyến**: Bạn có thể phục hồi một blob đã lưu trữ sang tầng nóng hoặc mát bằng cách thay đổi tầng của nó bằng thao tác [Set Blob Tier](https://learn.microsoft.com/en-us/rest/api/storageservices/set-blob-tier).

Việc phục hồi một blob từ tầng lưu trữ có thể mất vài giờ để hoàn thành. Microsoft khuyến nghị phục hồi các blob lớn hơn để có hiệu suất tối ưu. Việc phục hồi đồng thời một số blob nhỏ có thể yêu cầu thêm thời gian.

#### Ưu tiên phục hồi

Khi bạn phục hồi một blob, bạn có thể đặt mức độ ưu tiên cho hoạt động phục hồi thông qua tiêu đề `x-ms-rehydrate-priority` tùy chọn trên một thao tác [Set Blob Tier](https://learn.microsoft.com/en-us/rest/api/storageservices/set-blob-tier) hoặc **Copy Blob/Copy Blob From URL**. Các tùy chọn ưu tiên phục hồi bao gồm:

- **Ưu tiên tiêu chuẩn**: Yêu cầu phục hồi được xử lý theo thứ tự nhận được và có thể mất đến 15 giờ.
- **Ưu tiên cao**: Yêu cầu phục hồi được ưu tiên hơn các yêu cầu ưu tiên tiêu chuẩn và có thể hoàn thành trong vòng chưa đầy một giờ đối với các đối tượng dưới 10 GB.

Để kiểm tra mức độ ưu tiên phục hồi trong khi hoạt động phục hồi đang diễn ra, hãy gọi [Get Blob Properties](https://learn.microsoft.com/en-us/rest/api/storageservices/get-blob-properties) để trả về giá trị của tiêu đề `x-ms-rehydrate-priority`. Thuộc tính ưu tiên phục hồi trả về `Standard` hoặc `High`.

#### Sao chép một blob đã lưu trữ sang một tầng trực tuyến

Tùy chọn đầu tiên để di chuyển một blob từ tầng lưu trữ sang một tầng trực tuyến là sao chép blob đã lưu trữ sang một blob mới ở tầng nóng hoặc tầng mát. Bạn có thể sử dụng thao tác [Copy Blob](https://learn.microsoft.com/en-us/rest/api/storageservices/copy-blob) để sao chép blob. Khi bạn sao chép một blob đã lưu trữ sang một blob mới ở một tầng trực tuyến, blob nguồn vẫn không thay đổi trong tầng lưu trữ. Bạn phải sao chép blob đã lưu trữ vào một blob mới có tên khác hoặc vào một container khác. Bạn không thể ghi đè lên blob nguồn bằng cách sao chép vào cùng một blob.

Việc phục hồi một blob đã lưu trữ bằng cách sao chép nó vào một tầng đích trực tuyến chỉ được hỗ trợ trong cùng một tài khoản lưu trữ đối với các phiên bản dịch vụ cũ hơn 2021-02-12. Bắt đầu với phiên bản dịch vụ 2021-02-12, bạn có thể phục hồi một blob đã lưu trữ bằng cách sao chép nó vào một tài khoản lưu trữ khác, miễn là tài khoản đích ở cùng một khu vực với tài khoản nguồn.

#### Thay đổi tầng truy cập của một blob thành một tầng trực tuyến

Tùy chọn thứ hai để phục hồi một blob từ tầng lưu trữ sang một tầng trực tuyến là thay đổi tầng của blob bằng cách gọi **Set Blob Tier**. Với thao tác này, bạn có thể thay đổi tầng của blob đã lưu trữ thành tầng nóng hoặc tầng mát.

Khi một yêu cầu **Set Blob Tier** được bắt đầu, nó không thể bị hủy. Trong quá trình phục hồi, cài đặt tầng truy cập của blob tiếp tục hiển thị là đã lưu trữ cho đến khi quá trình phục hồi hoàn tất.

Để tìm hiểu cách phục hồi một blob bằng cách thay đổi tầng của nó thành một tầng trực tuyến, hãy xem [Phục hồi một blob bằng cách thay đổi tầng của nó](https://learn.microsoft.com/en-us/azure/storage/blobs/archive-rehydrate-to-online-tier#rehydrate-a-blob-by-changing-its-tier).

:stop_sign: Việc thay đổi tầng của một blob không ảnh hưởng đến thời gian sửa đổi cuối cùng của nó. Nếu có một chính sách quản lý vòng đời có hiệu lực cho tài khoản lưu trữ, thì việc phục hồi một blob bằng **Set Blob Tier** có thể dẫn đến một kịch bản trong đó chính sách vòng đời di chuyển blob trở lại tầng lưu trữ sau khi phục hồi vì thời gian sửa đổi cuối cùng đã vượt quá ngưỡng được đặt cho chính sách.

## Làm việc với Azure Blob storage

Các thư viện máy khách Azure Storage cho .NET cung cấp một giao diện thuận tiện để thực hiện các cuộc gọi đến Azure Storage.

### Khám phá thư viện máy khách Azure Blob storage

Các thư viện máy khách Azure Storage cho .NET cung cấp một giao diện thuận tiện để thực hiện các cuộc gọi đến Azure Storage. Phiên bản mới nhất của thư viện máy khách Azure Storage là phiên bản 12.x. Microsoft khuyến nghị sử dụng phiên bản 12.x cho các ứng dụng mới.

Bảng sau đây liệt kê các lớp cơ bản, cùng với một mô tả ngắn gọn:

| Lớp                 | Mô tả                                                                                                                                                                                |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| BlobClient          | BlobClient cho phép bạn thao tác các blob Azure Storage.                                                                                                                             |
| BlobClientOptions   | Cung cấp các tùy chọn cấu hình máy khách để kết nối với Azure Blob Storage.                                                                                                          |
| BlobContainerClient | BlobContainerClient cho phép bạn thao tác các container Azure Storage và các blob của chúng.                                                                                         |
| BlobServiceClient   | BlobServiceClient cho phép bạn thao tác các tài nguyên dịch vụ Azure Storage và các container blob. Tài khoản lưu trữ cung cấp không gian tên cấp cao nhất cho dịch vụ Blob.         |
| BlobUriBuilder      | Lớp BlobUriBuilder cung cấp một cách thuận tiện để sửa đổi nội dung của một phiên bản Uri để trỏ đến các tài nguyên Azure Storage khác nhau như một tài khoản, container, hoặc blob. |

Các gói sau đây chứa các lớp được sử dụng để làm việc với các tài nguyên dữ liệu Blob Storage:

- [Azure.Storage.Blobs](https://learn.microsoft.com/en-us/dotnet/api/azure.storage.blobs): Chứa các lớp chính (các đối tượng máy khách) mà bạn có thể sử dụng để hoạt động trên dịch vụ, các container và các blob.
- [Azure.Storage.Blobs.Specialized](https://learn.microsoft.com/en-us/dotnet/api/azure.storage.blobs.specialized): Chứa các lớp mà bạn có thể sử dụng để thực hiện các hoạt động cụ thể cho một loại blob, chẳng hạn như các block blob.
- [Azure.Storage.Blobs.Models](https://learn.microsoft.com/en-us/dotnet/api/azure.storage.blobs.models): Tất cả các lớp tiện ích, cấu trúc và kiểu liệt kê khác.

### Tạo một đối tượng máy khách

Làm việc với bất kỳ tài nguyên Azure nào bằng SDK đều bắt đầu bằng việc tạo một đối tượng máy khách. Trong phần này, bạn sẽ học cách tạo các đối tượng máy khách để tương tác với ba loại tài nguyên trong dịch vụ lưu trữ: tài khoản lưu trữ, container và blob.

Khi ứng dụng của bạn tạo một đối tượng máy khách, bạn chuyển một URI tham chiếu đến điểm cuối cho hàm tạo máy khách. Bạn có thể xây dựng chuỗi điểm cuối theo cách thủ công, như được hiển thị trong các ví dụ trong bài viết này, hoặc bạn có thể truy vấn điểm cuối tại thời gian chạy bằng cách sử dụng thư viện quản lý Azure Storage.

Các mẫu mã trong đơn vị này sử dụng [DefaultAzureCredential](https://learn.microsoft.com/en-us/dotnet/api/azure.identity.defaultazurecredential) để xác thực với Azure thông qua một hiệu trưởng bảo mật Microsoft Entra. Quá trình xác thực bao gồm việc lấy một mã thông báo truy cập để ủy quyền. Mã thông báo truy cập này được chuyển dưới dạng thông tin xác thực khi máy khách được khởi tạo và thông tin xác thực tồn tại trong suốt vòng đời của máy khách. Hiệu trưởng bảo mật Microsoft Entra yêu cầu mã thông báo phải được gán một vai trò Azure RBAC phù hợp cấp quyền truy cập vào dữ liệu blob.

#### Tạo một đối tượng BlobServiceClient

Một đối tượng `BlobServiceClient` được ủy quyền cho phép ứng dụng của bạn tương tác với các tài nguyên ở cấp tài khoản lưu trữ. `BlobServiceClient` cung cấp các phương thức để truy xuất và định cấu hình các thuộc tính tài khoản, cũng như liệt kê, tạo và xóa các container trong tài khoản lưu trữ. Đối tượng máy khách này là điểm khởi đầu để tương tác với các tài nguyên trong tài khoản lưu trữ.

Ví dụ sau đây cho thấy cách tạo một đối tượng `BlobServiceClient`:

```csharp
using Azure.Identity;
using Azure.Storage.Blobs;

public BlobServiceClient GetBlobServiceClient(string accountName)
{
    BlobServiceClient client = new(
        new Uri($"https://{accountName}.blob.core.windows.net"),
        new DefaultAzureCredential());

    return client;
}
```

#### Tạo một đối tượng BlobContainerClient

Bạn có thể sử dụng một đối tượng `BlobServiceClient` để tạo một đối tượng `BlobContainerClient` mới. Một đối tượng `BlobContainerClient` cho phép bạn tương tác với một tài nguyên container cụ thể. `BlobContainerClient` cung cấp các phương thức để tạo, xóa hoặc định cấu hình một container, và bao gồm các phương thức để liệt kê, tải lên và xóa các blob trong đó.

Ví dụ sau đây cho thấy cách tạo một máy khách container từ một đối tượng `BlobServiceClient` để tương tác với một tài nguyên container cụ thể:

```csharp
public BlobContainerClient GetBlobContainerClient(
    BlobServiceClient blobServiceClient,
    string containerName)
{
    // Create the container client using the service client object
    BlobContainerClient client = blobServiceClient.GetBlobContainerClient(containerName);
    return client;
}
```

Nếu công việc của bạn chỉ giới hạn trong một container duy nhất, bạn có thể chọn tạo một đối tượng `BlobContainerClient` trực tiếp mà không cần sử dụng `BlobServiceClient`.

```csharp
public BlobContainerClient GetBlobContainerClient(
    string accountName,
    string containerName,
    BlobClientOptions clientOptions)
{
    // Append the container name to the end of the URI
    BlobContainerClient client = new(
        new Uri($"https://{accountName}.blob.core.windows.net/{containerName}"),
        new DefaultAzureCredential(),
        clientOptions);

    return client;
}
```

#### Tạo một đối tượng BlobClient

Để tương tác với một tài nguyên blob cụ thể, hãy tạo một đối tượng `BlobClient` từ một máy khách dịch vụ hoặc máy khách container. Một đối tượng `BlobClient` cho phép bạn tương tác với một tài nguyên blob cụ thể.

Ví dụ sau đây cho thấy cách tạo một máy khách blob để tương tác với một tài nguyên blob cụ thể:

```csharp
public BlobClient GetBlobClient(
    BlobServiceClient blobServiceClient,
    string containerName,
    string blobName)
{
    BlobClient client =
        blobServiceClient.GetBlobContainerClient(containerName).GetBlobClient(blobName);
    return client;
}
```

### Quản lý các thuộc tính và siêu dữ liệu của container bằng .NET

Các container blob hỗ trợ các thuộc tính hệ thống và siêu dữ liệu do người dùng định nghĩa, ngoài dữ liệu chúng chứa.

- **Thuộc tính hệ thống**: Thuộc tính hệ thống tồn tại trên mỗi tài nguyên lưu trữ Blob. Một số trong số chúng có thể được đọc hoặc đặt, trong khi những thuộc tính khác chỉ đọc. Dưới vỏ bọc, một số thuộc tính hệ thống tương ứng với một số tiêu đề HTTP tiêu chuẩn nhất định. Thư viện máy khách Azure Storage cho .NET duy trì các thuộc tính này cho bạn.
- **Siêu dữ liệu do người dùng định nghĩa**: Siêu dữ liệu do người dùng định nghĩa bao gồm một hoặc nhiều cặp tên-giá trị mà bạn chỉ định cho một tài nguyên lưu trữ Blob. Bạn có thể sử dụng siêu dữ liệu để lưu trữ các giá trị khác với tài nguyên. Các giá trị siêu dữ liệu chỉ dành cho mục đích của riêng bạn và không ảnh hưởng đến cách tài nguyên hoạt động.

  Các cặp tên/giá trị siêu dữ liệu là các tiêu đề HTTP hợp lệ, và do đó phải tuân thủ tất cả các hạn chế chi phối các tiêu đề HTTP. Tên siêu dữ liệu phải là tên tiêu đề HTTP hợp lệ và các định danh C# hợp lệ, chỉ có thể chứa các ký tự ASCII và phải được coi là không phân biệt chữ hoa chữ thường. Các giá trị siêu dữ liệu chứa các ký tự không phải ASCII phải được mã hóa Base64 hoặc URL.

#### Truy xuất các thuộc tính của container

Để truy xuất các thuộc tính của container, hãy gọi một trong các phương thức sau của lớp BlobContainerClient:

- `GetProperties`
- `GetPropertiesAsync`

Ví dụ mã sau đây tìm nạp các thuộc tính hệ thống của một container và ghi một số giá trị thuộc tính vào một cửa sổ giao diện điều khiển:

```csharp
private static async Task ReadContainerPropertiesAsync(BlobContainerClient container)
{
    try
    {
        // Fetch some container properties and write out their values.
        var properties = await container.GetPropertiesAsync();
        Console.WriteLine($"Properties for container {container.Uri}");
        Console.WriteLine($"Public access level: {properties.Value.PublicAccess}");
        Console.WriteLine($"Last modified time in UTC: {properties.Value.LastModified}");
    }
    catch (RequestFailedException e)
    {
        Console.WriteLine($"HTTP error code {e.Status}: {e.ErrorCode}");
        Console.WriteLine(e.Message);
        Console.ReadLine();
    }
}
```

#### Đặt và truy xuất siêu dữ liệu

Bạn có thể chỉ định siêu dữ liệu dưới dạng một hoặc nhiều cặp tên-giá trị trên một tài nguyên blob hoặc container. Để đặt siêu dữ liệu, hãy thêm các cặp tên-giá trị vào một đối tượng `IDictionary`, và sau đó gọi một trong các phương thức sau của lớp `BlobContainerClient` để ghi các giá trị:

- `SetMetadata`
- `SetMetadataAsync`

Tên siêu dữ liệu của bạn phải tuân thủ các quy ước đặt tên cho các định danh C#. Tên siêu dữ liệu bảo tồn trường hợp chúng được tạo, nhưng không phân biệt chữ hoa chữ thường khi được đặt hoặc đọc. Nếu hai hoặc nhiều tiêu đề siêu dữ liệu có cùng tên được gửi cho một tài nguyên, Blob storage sẽ phân tách bằng dấu phẩy và nối hai giá trị và trả về mã phản hồi HTTP `200 (OK)`.

Ví dụ mã sau đây đặt siêu dữ liệu trên một container.

```csharp
public static async Task AddContainerMetadataAsync(BlobContainerClient container)
{
    try
    {
        IDictionary<string, string> metadata =
           new Dictionary<string, string>();

        // Add some metadata to the container.
        metadata.Add("docType", "textDocuments");
        metadata.Add("category", "guidance");

        // Set the container's metadata.
        await container.SetMetadataAsync(metadata);
    }
    catch (RequestFailedException e)
    {
        Console.WriteLine($"HTTP error code {e.Status}: {e.ErrorCode}");
        Console.WriteLine(e.Message);
        Console.ReadLine();
    }
}
```

Các phương thức `GetProperties` và `GetPropertiesAsync` được sử dụng để truy xuất siêu dữ liệu ngoài các thuộc tính như đã trình bày trước đó.

Ví dụ mã sau đây truy xuất siêu dữ liệu từ một container.

```csharp
public static async Task ReadContainerMetadataAsync(BlobContainerClient container)
{
    try
    {
        var properties = await container.GetPropertiesAsync();

        // Enumerate the container's metadata.
        Console.WriteLine("Container metadata:");
        foreach (var metadataItem in properties.Value.Metadata)
        {
            Console.WriteLine($"\tKey: {metadataItem.Key}");
            Console.WriteLine($"\tValue: {metadataItem.Value}");
        }
    }
    catch (RequestFailedException e)
    {
        Console.WriteLine($"HTTP error code {e.Status}: {e.ErrorCode}");
        Console.WriteLine(e.Message);
        Console.ReadLine();
    }
}
```

### Đặt và truy xuất các thuộc tính và siêu dữ liệu cho các tài nguyên blob bằng cách sử dụng REST

Các container và blob hỗ trợ siêu dữ liệu tùy chỉnh, được biểu diễn dưới dạng các tiêu đề HTTP. Các tiêu đề siêu dữ liệu có thể được đặt trên một yêu cầu tạo một tài nguyên container hoặc blob mới, hoặc trên một yêu cầu tạo một thuộc tính một cách rõ ràng trên một tài nguyên hiện có.

#### Định dạng tiêu đề siêu dữ liệu

Các tiêu đề siêu dữ liệu là các cặp tên/giá trị. Định dạng cho tiêu đề là:

```txt
x-ms-meta-name:string-value
```

Bắt đầu với phiên bản 2009-09-19, tên siêu dữ liệu phải tuân thủ các quy tắc đặt tên cho các định danh C#.

Tên không phân biệt chữ hoa chữ thường. Tên siêu dữ liệu bảo tồn trường hợp chúng được tạo, nhưng không phân biệt chữ hoa chữ thường khi được đặt hoặc đọc. Nếu hai hoặc nhiều tiêu đề siêu dữ liệu có cùng tên được gửi cho một tài nguyên, dịch vụ Blob sẽ trả về mã trạng thái `400 (Bad Request)`.

Siêu dữ liệu bao gồm các cặp tên/giá trị. Tổng kích thước của tất cả các cặp siêu dữ liệu có thể lên đến 8 KB.

Các cặp tên/giá trị siêu dữ liệu là các tiêu đề HTTP hợp lệ, và do đó chúng tuân thủ tất cả các hạn chế chi phối các tiêu đề HTTP.

#### Các hoạt động trên siêu dữ liệu

Siêu dữ liệu trên một tài nguyên blob hoặc container có thể được truy xuất hoặc đặt trực tiếp, mà không cần trả về hoặc thay đổi nội dung của tài nguyên.

Các giá trị siêu dữ liệu chỉ có thể được đọc hoặc viết đầy đủ; các bản cập nhật một phần không được hỗ trợ. Việc đặt siêu dữ liệu trên một tài nguyên sẽ ghi đè lên bất kỳ giá trị siêu dữ liệu hiện có nào cho tài nguyên đó.

##### Truy xuất các thuộc tính và siêu dữ liệu

Các hoạt động GET và HEAD đều truy xuất các tiêu đề siêu dữ liệu cho container hoặc blob được chỉ định. Các hoạt động này chỉ trả về các tiêu đề; chúng không trả về một phần thân phản hồi. Cú pháp URI để truy xuất các tiêu đề siêu dữ liệu trên một container như sau:

```txt
GET/HEAD https://myaccount.blob.core.windows.net/mycontainer?restype=container
```

Cú pháp URI để truy xuất các tiêu đề siêu dữ liệu trên một blob như sau:

```txt
GET/HEAD https://myaccount.blob.core.windows.net/mycontainer/myblob?comp=metadata
```

##### Đặt tiêu đề siêu dữ liệu

Thao tác PUT đặt các tiêu đề siêu dữ liệu trên container hoặc blob được chỉ định, ghi đè lên bất kỳ siêu dữ liệu hiện có nào trên tài nguyên. Việc gọi PUT mà không có bất kỳ tiêu đề nào trên yêu cầu sẽ xóa tất cả siêu dữ liệu hiện có trên tài nguyên.

Cú pháp URI để đặt các tiêu đề siêu dữ liệu trên một container như sau:

```txt
PUT https://myaccount.blob.core.windows.net/mycontainer?comp=metadata&restype=container
```

Cú pháp URI để đặt các tiêu đề siêu dữ liệu trên một blob như sau:

```txt
PUT https://myaccount.blob.core.windows.net/mycontainer/myblob?comp=metadata
```

#### Các thuộc tính HTTP tiêu chuẩn cho các container và blob

Các container và blob cũng hỗ trợ một số thuộc tính HTTP tiêu chuẩn nhất định. Các thuộc tính và siêu dữ liệu đều được biểu diễn dưới dạng các tiêu đề HTTP tiêu chuẩn; sự khác biệt giữa chúng là ở việc đặt tên các tiêu đề. Các tiêu đề siêu dữ liệu được đặt tên với tiền tố tiêu đề `x-ms-meta-` và một tên tùy chỉnh. Các tiêu đề thuộc tính sử dụng các tên tiêu đề HTTP tiêu chuẩn, như được chỉ định trong phần Định nghĩa trường tiêu đề 14 của đặc tả giao thức HTTP/1.1.

Các tiêu đề HTTP tiêu chuẩn được hỗ trợ trên các container bao gồm:

- ETag
- Last-Modified

Các tiêu đề HTTP tiêu chuẩn được hỗ trợ trên các blob bao gồm:

- ETag
- Last-Modified
- Content-Length
- Content-Type
- Content-MD5
- Content-Encoding
- Content-Language
- Cache-Control
- Origin
- Range
