# Triển khai shared access signatures

Shared access signature (SAS) là một URI cấp quyền truy cập bị hạn chế vào các tài nguyên Azure Storage. Bạn có thể cung cấp shared access signature cho các máy khách mà bạn muốn cấp quyền truy cập ủy quyền vào một số tài nguyên tài khoản lưu trữ nhất định.

## Khám phá shared access signatures

Shared access signature (SAS) là một URI đã ký trỏ đến một hoặc nhiều tài nguyên lưu trữ và bao gồm một mã thông báo chứa một tập hợp các tham số truy vấn đặc biệt. Mã thông báo cho biết cách tài nguyên có thể được truy cập bởi máy khách. Một trong các tham số truy vấn, chữ ký, được xây dựng từ các tham số SAS và được ký bằng khóa được sử dụng để tạo SAS. Chữ ký này được Azure Storage sử dụng để ủy quyền truy cập vào tài nguyên lưu trữ.

### Các loại shared access signatures

Azure Storage hỗ trợ ba loại shared access signatures:

- **User delegation SAS**: User delegation SAS được bảo mật bằng thông tin xác thực Microsoft Entra và cả bằng các quyền được chỉ định cho SAS. User delegation SAS chỉ áp dụng cho Blob storage.
- **Service SAS**: Service SAS được bảo mật bằng khóa tài khoản lưu trữ. Service SAS ủy quyền truy cập vào một tài nguyên trong các dịch vụ Azure Storage sau: Blob storage, Queue storage, Table storage hoặc Azure Files.
- **Account SAS**: Account SAS được bảo mật bằng khóa tài khoản lưu trữ. Account SAS ủy quyền truy cập vào các tài nguyên trong một hoặc nhiều dịch vụ lưu trữ. Tất cả các hoạt động có sẵn thông qua service hoặc user delegation SAS cũng có sẵn thông qua account SAS.

:information_source: Microsoft khuyến nghị bạn sử dụng thông tin xác thực Microsoft Entra khi có thể như một thực tiễn bảo mật tốt nhất, thay vì sử dụng khóa tài khoản, có thể dễ bị xâm phạm hơn. Khi thiết kế ứng dụng của bạn yêu cầu shared access signatures để truy cập Blob storage, hãy sử dụng thông tin xác thực Microsoft Entra để tạo user delegation SAS khi có thể để có bảo mật vượt trội.

### Cách thức hoạt động của shared access signatures

Khi bạn sử dụng SAS để truy cập dữ liệu được lưu trữ trong Azure Storage, bạn cần hai thành phần. Đầu tiên là một URI đến tài nguyên bạn muốn truy cập. Phần thứ hai là một mã thông báo SAS mà bạn đã tạo để ủy quyền truy cập vào tài nguyên đó.

Trong một URI duy nhất, chẳng hạn như `https://medicalrecords.blob.core.windows.net/patient-images/patient-116139-nq8z7f.jpg?sp=r&st=2020-01-20T11:42:32Z&se=2020-01-20T19:42:32Z&spr=https&sv=2019-02-02&sr=b&sig=SrW1HZ5Nb6MbRzTbXCaPm%2BJiSEn15tC91Y4umMPwVZs%3D`, bạn có thể tách URI khỏi mã thông báo SAS như sau:

- **URI**: `https://medicalrecords.blob.core.windows.net/patient-images/patient-116139-nq8z7f.jpg?`
- **Mã thông báo SAS**: `sp=r&st=2020-01-20T11:42:32Z&se=2020-01-20T19:42:32Z&spr=https&sv=2019-02-02&sr=b&sig=SrW1HZ5Nb6MbRzTbXCaPm%2BJiSEn15tC91Y4umMPwVZs%3D`

Mã thông báo SAS tự nó được tạo thành từ nhiều thành phần.

| Thành phần                                            | Mô tả                                                                                                                                                                                                    |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| sp=r                                                 | Kiểm soát quyền truy cập. Các giá trị có thể là a để thêm, c để tạo, d để xóa, l để liệt kê, r để đọc, hoặc w để ghi. Ví dụ này là chỉ đọc. Ví dụ sp=acdlrw cấp tất cả các quyền có sẵn. |
| st=2020-01-20T11:42:32Z                              | Ngày và giờ khi quyền truy cập bắt đầu.                                                                                                                                                                          |
| se=2020-01-20T19:42:32Z                              | Ngày và giờ khi quyền truy cập kết thúc. Ví dụ này cấp tám giờ truy cập.                                                                                                                                 |
| sv=2019-02-02                                        | Phiên bản của API lưu trữ để sử dụng.                                                                                                                                                                         |
| sr=b                                                 | Loại lưu trữ đang được truy cập. Trong ví dụ này, b là cho blob.                                                                                                                                            |
| sig=SrW1HZ5Nb6MbRzTbXCaPm%2BJiSEn15tC91Y4umMPwVZs%3D | Chữ ký mã hóa.                                                                                                                                                                                   |

### Các phương pháp hay nhất

Để giảm thiểu các rủi ro tiềm ẩn khi sử dụng SAS, Microsoft cung cấp một số hướng dẫn:

- Để phân phối SAS một cách an toàn và ngăn chặn các cuộc tấn công trung gian (man-in-the-middle attacks), hãy luôn sử dụng HTTPS.
- SAS an toàn nhất là user delegation SAS. Hãy sử dụng nó bất cứ khi nào có thể vì nó loại bỏ nhu cầu lưu trữ khóa tài khoản lưu trữ của bạn trong mã. Bạn phải sử dụng Microsoft Entra ID để quản lý thông tin xác thực. Tùy chọn này có thể không khả thi cho giải pháp của bạn.
- Cố gắng đặt thời gian hết hạn của bạn thành giá trị hữu ích nhỏ nhất. Nếu khóa SAS bị xâm phạm, nó chỉ có thể bị khai thác trong một thời gian ngắn.
- Áp dụng quy tắc về các đặc quyền tối thiểu cần thiết. Chỉ cấp quyền truy cập cần thiết. Ví dụ, trong ứng dụng của bạn, quyền truy cập chỉ đọc là đủ.
- Có một số tình huống mà SAS không phải là giải pháp đúng. Khi có một rủi ro không thể chấp nhận được khi sử dụng SAS, hãy tạo một dịch vụ tầng giữa để quản lý người dùng và quyền truy cập của họ vào bộ nhớ.

## Chọn thời điểm sử dụng shared access signatures

Sử dụng SAS khi bạn muốn cung cấp quyền truy cập an toàn vào các tài nguyên trong tài khoản lưu trữ của mình cho bất kỳ máy khách nào không có quyền đối với các tài nguyên đó.

Một kịch bản phổ biến mà SAS hữu ích là một dịch vụ nơi người dùng đọc và ghi dữ liệu của riêng họ vào tài khoản lưu trữ của bạn. Trong một kịch bản mà tài khoản lưu trữ lưu trữ dữ liệu người dùng, có hai mẫu thiết kế điển hình:

- Máy khách tải lên và tải xuống dữ liệu thông qua một dịch vụ proxy front-end, dịch vụ này thực hiện xác thực. Dịch vụ proxy front-end này có lợi thế là cho phép xác thực các quy tắc nghiệp vụ, nhưng đối với lượng lớn dữ liệu hoặc giao dịch khối lượng cao, việc tạo một dịch vụ có thể mở rộng quy mô để đáp ứng nhu cầu có thể tốn kém hoặc khó khăn.

  ![Scenario diagram: Front-end proxy service](https://learn.microsoft.com/en-us/training/wwl-azure/implement-shared-access-signatures/media/storage-proxy-service.png)

- Một dịch vụ nhẹ xác thực máy khách khi cần thiết và sau đó tạo một SAS. Khi ứng dụng máy khách nhận được SAS, họ có thể truy cập trực tiếp các tài nguyên tài khoản lưu trữ với các quyền được định nghĩa bởi SAS và trong khoảng thời gian được SAS cho phép. SAS giảm thiểu nhu cầu định tuyến tất cả dữ liệu thông qua dịch vụ proxy front-end.

  ![Scenario diagram: SAS provider service](https://learn.microsoft.com/en-us/training/wwl-azure/implement-shared-access-signatures/media/storage-provider-service.png)

Nhiều dịch vụ trong thế giới thực có thể sử dụng một sự kết hợp giữa hai cách tiếp cận này. Ví dụ, một số dữ liệu có thể được xử lý và xác thực thông qua proxy front-end, trong khi dữ liệu khác được lưu và/hoặc đọc trực tiếp bằng SAS.

Ngoài ra, SAS là bắt buộc để ủy quyền truy cập vào đối tượng nguồn trong một hoạt động sao chép trong một số kịch bản:

- Khi bạn sao chép một blob sang một blob khác nằm trong một tài khoản lưu trữ khác, bạn phải sử dụng SAS để ủy quyền truy cập vào blob nguồn. Bạn có thể tùy chọn sử dụng SAS để ủy quyền truy cập vào blob đích.

- Khi bạn sao chép một tệp sang một tệp khác nằm trong một tài khoản lưu trữ khác, bạn phải sử dụng SAS để ủy quyền truy cập vào tệp nguồn. Bạn có thể tùy chọn sử dụng SAS để ủy quyền truy cập vào tệp đích.

- Khi bạn sao chép một blob sang một tệp, hoặc một tệp sang một blob, bạn phải sử dụng SAS để ủy quyền truy cập vào đối tượng nguồn, ngay cả khi đối tượng nguồn và đích nằm trong cùng một tài khoản lưu trữ.

## Khám phá các chính sách truy cập được lưu trữ

Chính sách truy cập được lưu trữ cung cấp thêm một cấp độ kiểm soát đối với các shared access signatures (SAS) cấp dịch vụ ở phía máy chủ. Việc thiết lập một chính sách truy cập được lưu trữ nhóm các SAS lại và cung cấp nhiều hạn chế hơn cho các chữ ký bị ràng buộc bởi chính sách. Bạn có thể sử dụng chính sách truy cập được lưu trữ để thay đổi thời gian bắt đầu, thời gian hết hạn hoặc quyền cho một chữ ký, hoặc để thu hồi nó sau khi nó đã được cấp.

Các tài nguyên lưu trữ sau đây hỗ trợ các chính sách truy cập được lưu trữ:

- Vùng chứa blob
- Chia sẻ tệp
- Hàng đợi
- Bảng

### Tạo một chính sách truy cập được lưu trữ

Chính sách truy cập cho một SAS bao gồm thời gian bắt đầu, thời gian hết hạn và quyền cho chữ ký. Bạn có thể chỉ định tất cả các tham số này trên URI chữ ký và không có tham số nào trong chính sách truy cập được lưu trữ; tất cả trên chính sách truy cập được lưu trữ và không có tham số nào trên URI; hoặc một số kết hợp của hai. Tuy nhiên, bạn không thể chỉ định một tham số đã cho trên cả mã thông báo SAS và chính sách truy cập được lưu trữ.

Để tạo hoặc sửa đổi một chính sách truy cập được lưu trữ, hãy gọi hoạt động `Set ACL` cho tài nguyên (xem [Set Container ACL](https://learn.microsoft.com/en-us/rest/api/storageservices/set-container-acl), [Set Queue ACL](https://learn.microsoft.com/en-us/rest/api/storageservices/set-queue-acl), [Set Table ACL](https://learn.microsoft.com/en-us/rest/api/storageservices/set-table-acl), hoặc [Set Share ACL](https://learn.microsoft.com/en-us/rest/api/storageservices/set-share-acl)) với một phần thân yêu cầu chỉ định các điều khoản của chính sách truy cập. Phần thân của yêu cầu bao gồm một định danh đã ký duy nhất do bạn chọn, có độ dài tối đa 64 ký tự và các tham số tùy chọn của chính sách truy cập, như sau:

:information_source: Khi bạn thiết lập chính sách truy cập được lưu trữ trên một vùng chứa, bảng, hàng đợi hoặc chia sẻ, có thể mất tới 30 giây để có hiệu lực. Trong thời gian này, các yêu cầu chống lại một SAS được liên kết với chính sách truy cập được lưu trữ có thể thất bại với mã trạng thái 403 (Forbidden), cho đến khi chính sách truy cập trở nên hoạt động. Các hạn chế phạm vi thực thể bảng (`startpk`, `startrk`, `endpk`, và `endrk`) không thể được chỉ định trong một chính sách truy cập được lưu trữ.

Sau đây là các ví dụ về việc tạo một chính sách truy cập được lưu trữ bằng cách sử dụng C# .NET và Azure CLI.

```csharp
BlobSignedIdentifier identifier = new BlobSignedIdentifier
{
    Id = "stored access policy identifier",
    AccessPolicy = new BlobAccessPolicy
    {
        ExpiresOn = DateTimeOffset.UtcNow.AddHours(1),
        Permissions = "rw"
    }
};

blobContainer.SetAccessPolicy(permissions: new BlobSignedIdentifier[] { identifier });
```

```sh
az storage container policy create \
    --name <stored access policy identifier> \
    --container-name <container name> \
    --start <start time UTC datetime> \
    --expiry <expiry time UTC datetime> \
    --permissions <(a)dd, (c)reate, (d)elete, (l)ist, (r)ead, or (w)write> \
    --account-key <storage account key> \
    --account-name <storage account name> \
```

### Sửa đổi hoặc thu hồi chính sách truy cập được lưu trữ

Để sửa đổi các tham số của chính sách truy cập được lưu trữ, bạn có thể gọi hoạt động danh sách kiểm soát truy cập cho loại tài nguyên để thay thế chính sách hiện có. Ví dụ, nếu chính sách hiện có của bạn cấp quyền đọc và ghi vào một tài nguyên, bạn có thể sửa đổi nó để chỉ cấp quyền đọc cho tất cả các yêu cầu trong tương lai.

Để thu hồi một chính sách truy cập được lưu trữ, bạn có thể xóa nó, đổi tên nó bằng cách thay đổi định danh đã ký, hoặc thay đổi thời gian hết hạn thành một giá trị trong quá khứ. Việc thay đổi định danh đã ký làm phá vỡ các liên kết giữa bất kỳ chữ ký hiện có nào và chính sách truy cập được lưu trữ. Việc thay đổi thời gian hết hạn thành một giá trị trong quá khứ khiến bất kỳ chữ ký liên quan nào hết hạn. Việc xóa hoặc sửa đổi chính sách truy cập được lưu trữ ngay lập tức ảnh hưởng đến tất cả các SAS liên quan đến nó.

Để xóa một chính sách truy cập duy nhất, hãy gọi hoạt động `Set ACL` của tài nguyên, truyền vào tập hợp các định danh đã ký mà bạn muốn duy trì trên container. Để xóa tất cả các chính sách truy cập khỏi tài nguyên, hãy gọi hoạt động `Set ACL` với một phần thân yêu cầu trống.

```