# Azure Key Vault

## Triển khai Azure Key Vault

Azure Key Vault là một dịch vụ đám mây để lưu trữ và truy cập các bí mật một cách an toàn. Một bí mật là bất cứ điều gì bạn muốn kiểm soát chặt chẽ quyền truy cập, chẳng hạn như khóa API, mật khẩu, chứng chỉ hoặc khóa mã hóa.

### Khám phá Azure Key Vault

Dịch vụ Azure Key Vault hỗ trợ hai loại vùng chứa: vaults và managed hardware security module (HSM) pools. Vaults hỗ trợ lưu trữ các khóa, bí mật và chứng chỉ được hỗ trợ bằng phần mềm và HSM. Managed HSM pools chỉ hỗ trợ các khóa được hỗ trợ bằng HSM.

Azure Key Vault giúp giải quyết các vấn đề sau:

- **Quản lý bí mật**: Azure Key Vault có thể được sử dụng để lưu trữ an toàn và kiểm soát chặt chẽ quyền truy cập vào các mã thông báo, mật khẩu, chứng chỉ, khóa API và các bí mật khác

- **Quản lý khóa**: Azure Key Vault cũng có thể được sử dụng như một giải pháp Quản lý khóa. Azure Key Vault giúp dễ dàng tạo và kiểm soát các khóa mã hóa được sử dụng để mã hóa dữ liệu của bạn.

- **Quản lý chứng chỉ**: Azure Key Vault cũng là một dịch vụ cho phép bạn dễ dàng cung cấp, quản lý và triển khai các chứng chỉ SSL/TLS (Secure Sockets Layer/Transport Layer Security) công khai và riêng tư để sử dụng với Azure và các tài nguyên được kết nối nội bộ của bạn.

Azure Key Vault có hai bậc dịch vụ: Standard, mã hóa bằng khóa phần mềm và bậc Premium, bao gồm các khóa được bảo vệ bằng mô-đun bảo mật phần cứng (HSM). Để xem so sánh giữa các bậc Standard và Premium, hãy xem [trang định giá Azure Key Vault](https://azure.microsoft.com/pricing/details/key-vault/).

#### Lợi ích chính của việc sử dụng Azure Key Vault

- **Các bí mật ứng dụng tập trung**: Tập trung lưu trữ các bí mật ứng dụng trong Azure Key Vault cho phép bạn kiểm soát việc phân phối chúng. Ví dụ, thay vì lưu trữ chuỗi kết nối trong mã của ứng dụng, bạn có thể lưu trữ nó một cách an toàn trong Key Vault. Các ứng dụng của bạn có thể truy cập thông tin cần thiết một cách an toàn bằng cách sử dụng các URI. Các URI này cho phép các ứng dụng truy xuất các phiên bản cụ thể của một bí mật.
- **Lưu trữ bí mật và khóa an toàn**: Quyền truy cập vào một key vault yêu cầu xác thực và ủy quyền thích hợp trước khi người gọi (người dùng hoặc ứng dụng) có thể có quyền truy cập. Xác thực được thực hiện thông qua Microsoft Entra ID. Ủy quyền có thể được thực hiện thông qua kiểm soát truy cập dựa trên vai trò của Azure (Azure RBAC) hoặc chính sách truy cập Key Vault. Azure RBAC có thể được sử dụng cho cả quản lý các vault và để truy cập dữ liệu được lưu trữ trong một vault, trong khi chính sách truy cập key vault chỉ có thể được sử dụng khi cố gắng truy cập dữ liệu được lưu trữ trong một vault. Azure Key Vaults có thể được bảo vệ bằng phần mềm hoặc, với bậc Azure Key Vault Premium, được bảo vệ bằng phần cứng bởi các mô-đun bảo mật phần cứng (HSM).
- **Giám sát quyền truy cập và sử dụng**: Bạn có thể giám sát hoạt động bằng cách bật ghi nhật ký cho các vault của mình. Bạn có quyền kiểm soát nhật ký của mình và bạn có thể bảo mật chúng bằng cách hạn chế quyền truy cập và bạn cũng có thể xóa nhật ký mà bạn không còn cần. Azure Key Vault có thể được cấu hình để:

  - Lưu trữ vào một tài khoản lưu trữ.
  - Truyền trực tuyến đến một event hub.
  - Gửi nhật ký đến nhật ký Azure Monitor.

- **Đơn giản hóa quản trị bí mật ứng dụng**: Thông tin bảo mật phải được bảo mật, nó phải tuân theo một vòng đời và nó phải có tính sẵn sàng cao. Azure Key Vault đơn giản hóa quá trình đáp ứng các yêu cầu này bằng cách:

  - Loại bỏ nhu cầu về kiến thức nội bộ về các mô-đun bảo mật phần cứng
  - Mở rộng quy mô kịp thời để đáp ứng các mức sử dụng cao điểm của tổ chức bạn.
  - Sao chép nội dung của Key Vault của bạn trong một khu vực và đến một khu vực thứ cấp. Sao chép dữ liệu đảm bảo tính sẵn sàng cao và loại bỏ nhu cầu về bất kỳ hành động nào từ quản trị viên để kích hoạt chuyển đổi dự phòng.
  - Cung cấp các tùy chọn quản trị Azure tiêu chuẩn thông qua cổng thông tin, Azure CLI và PowerShell.
  - Tự động hóa một số tác vụ trên các chứng chỉ mà bạn mua từ các CA công khai, chẳng hạn như đăng ký và gia hạn.

### Khám phá các phương pháp hay nhất của Azure Key Vault

Azure Key Vault là một công cụ để lưu trữ và truy cập các bí mật một cách an toàn. Một bí mật là bất cứ điều gì bạn muốn kiểm soát chặt chẽ quyền truy cập, chẳng hạn như khóa API, mật khẩu hoặc chứng chỉ. Một vault là một nhóm bí mật logic.

#### Xác thực

Để thực hiện bất kỳ hoạt động nào với Key Vault, trước tiên bạn cần xác thực với nó. Có ba cách để xác thực với Key Vault:

- **Danh tính được quản lý cho tài nguyên Azure**: Khi bạn triển khai một ứng dụng trên một máy ảo trong Azure, bạn có thể gán một danh tính cho máy ảo của mình có quyền truy cập vào Key Vault. Bạn cũng có thể gán danh tính cho các tài nguyên Azure khác. Lợi ích của cách tiếp cận này là ứng dụng hoặc dịch vụ không quản lý việc xoay vòng bí mật đầu tiên. Azure tự động xoay vòng bí mật máy khách của hiệu trưởng dịch vụ được liên kết với danh tính. Chúng tôi khuyến nghị cách tiếp cận này là một phương pháp hay nhất.
- **Hiệu trưởng dịch vụ và chứng chỉ**: Bạn có thể sử dụng một hiệu trưởng dịch vụ và một chứng chỉ liên quan có quyền truy cập vào Key Vault. Chúng tôi không khuyến nghị cách tiếp cận này vì chủ sở hữu hoặc nhà phát triển ứng dụng phải xoay vòng chứng chỉ.
- **Hiệu trưởng dịch vụ và bí mật**: Mặc dù bạn có thể sử dụng một hiệu trưởng dịch vụ và một bí mật để xác thực với Key Vault, chúng tôi không khuyến nghị. Khó để tự động xoay vòng bí mật khởi động được sử dụng để xác thực với Key Vault.

#### Mã hóa dữ liệu đang truyền

Azure Key Vault thực thi giao thức Transport Layer Security (TLS) để bảo vệ dữ liệu khi nó di chuyển giữa Azure Key Vault và các máy khách. Các máy khách thương lượng kết nối TLS với Azure Key Vault. TLS cung cấp xác thực mạnh mẽ, quyền riêng tư và tính toàn vẹn của thông điệp (cho phép phát hiện giả mạo, chặn và giả mạo thông điệp), khả năng tương tác, tính linh hoạt của thuật toán và dễ dàng triển khai và sử dụng.

Perfect Forward Secrecy (PFS) bảo vệ các kết nối giữa hệ thống máy khách của khách hàng và các dịch vụ đám mây của Microsoft bằng các khóa duy nhất. Các kết nối cũng sử dụng độ dài khóa mã hóa 2.048 bit dựa trên RSA. Sự kết hợp này làm cho việc ai đó chặn và truy cập dữ liệu đang truyền trở nên khó khăn.

#### Các phương pháp hay nhất của Azure Key Vault

- **Sử dụng các key vault riêng biệt**: Nên sử dụng một vault cho mỗi ứng dụng cho mỗi môi trường (Phát triển, Tiền sản xuất và Sản xuất). Mô hình này giúp bạn không chia sẻ bí mật giữa các môi trường và cũng giảm mối đe dọa nếu có một vi phạm.
- **Kiểm soát quyền truy cập vào vault của bạn**: Dữ liệu Key Vault nhạy cảm và quan trọng đối với doanh nghiệp, bạn cần bảo mật quyền truy cập vào các key vault của mình bằng cách chỉ cho phép các ứng dụng và người dùng được ủy quyền.
- **Sao lưu**: Tạo các bản sao lưu thường xuyên của vault của bạn khi cập nhật/xóa/tạo các đối tượng trong một Vault.
- **Ghi nhật ký**: Đảm bảo bật ghi nhật ký và cảnh báo.
- **Các tùy chọn phục hồi**: Bật [soft-delete](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview) và purge protection nếu bạn muốn bảo vệ chống lại việc xóa bí mật một cách bắt buộc.

### Xác thực với Azure Key Vault

Xác thực với Key Vault hoạt động với Microsoft Entra ID, chịu trách nhiệm xác thực danh tính của bất kỳ hiệu trưởng bảo mật nào.

Đối với các ứng dụng, có hai cách để lấy một hiệu trưởng dịch vụ:

- Bật một **danh tính được quản lý** do hệ thống gán cho ứng dụng. Với danh tính được quản lý, Azure nội bộ quản lý hiệu trưởng dịch vụ của ứng dụng và tự động xác thực ứng dụng với các dịch vụ Azure khác. Danh tính được quản lý có sẵn cho các ứng dụng được triển khai cho các dịch vụ khác nhau.
- Nếu bạn không thể sử dụng danh tính được quản lý, bạn thay vào đó đăng ký ứng dụng với đối tượng thuê Microsoft Entra của bạn. Đăng ký cũng tạo ra một đối tượng ứng dụng thứ hai xác định ứng dụng trên tất cả các đối tượng thuê.

:information_source: Nên sử dụng danh tính được quản lý do hệ thống gán.

Sau đây là thông tin về xác thực với Key Vault mà không sử dụng danh tính được quản lý.

#### Xác thực với Key Vault trong mã ứng dụng

SDK Key Vault đang sử dụng thư viện máy khách Azure Identity, cho phép xác thực liền mạch với Key Vault trên các môi trường với cùng một mã. Bảng dưới đây cung cấp thông tin về các thư viện máy khách Azure Identity:

| .NET                                                                                                   | Python                                                                                                   | Java                                                                                                 | JavaScript                                                                                                       |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| [Azure Identity SDK .NET](https://learn.microsoft.com/en-us/dotnet/api/overview/azure/identity-readme) | [Azure Identity SDK Python](https://learn.microsoft.com/en-us/python/api/overview/azure/identity-readme) | [Azure Identity SDK Java](https://learn.microsoft.com/en-us/java/api/overview/azure/identity-readme) | [Azure Identity SDK JavaScript](https://learn.microsoft.com/en-us/javascript/api/overview/azure/identity-readme) |

#### Xác thực với Key Vault bằng REST

Các mã thông báo truy cập phải được gửi đến dịch vụ bằng cách sử dụng tiêu đề HTTP Authorization:

```http
PUT /keys/MYKEY?api-version=<api_version>  HTTP/1.1
Authorization: Bearer <access_token>
```

Khi một mã thông báo truy cập không được cung cấp, hoặc khi một mã thông báo không được dịch vụ chấp nhận, một lỗi `HTTP 401` được trả về cho máy khách và sẽ bao gồm tiêu đề `WWW-Authenticate`, ví dụ:

```http
401 Not Authorized
WWW-Authenticate: Bearer authorization="…", resource="…"
```

Các tham số trên tiêu đề `WWW-Authenticate` là:

- authorization: Địa chỉ của dịch vụ ủy quyền OAuth2 có thể được sử dụng để lấy mã thông báo truy cập cho yêu cầu.
- resource: Tên của tài nguyên (`https://vault.azure.net`) để sử dụng trong yêu cầu ủy quyền.

Các tài nguyên khác

- [Hướng dẫn dành cho nhà phát triển Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/developers-guide)
- [Tính sẵn sàng và dự phòng của Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/disaster-recovery-guidance)